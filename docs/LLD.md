---
type: project-documentation
project: eye-project
document: low-level-design
status: ongoing
tags:
  - project
  - engineering
  - documentation
  - lld
  - architecture
  - computer-vision
last-reviewed: 2026-12-28
---

# EYE — Low-Level Design (LLD)

Companion doc: `eye-project - HLD.md`. Class/function-level detail for `backend/app/` and `frontend/src/`.

## 1. Backend layout

```
backend/
├── main.py                  # FastAPI entry (48 LOC)
├── init_db.py               # table creation
├── cleanup.py               # DB/disk cleanup util
├── alembic/versions/        # 4 migrations (history; runtime uses init_db)
└── app/
    ├── api/router.py + routers/documents.py   # 6 endpoints (186 LOC)
    ├── core/config.py       # Settings (26 LOC)
    ├── db/base.py           # DeclarativeBase
    ├── db/database.py       # dual engines (51 LOC)
    ├── models/document.py   # Document ORM (34 LOC)
    ├── schemas/document_schemas.py
    └── services/
        ├── ai_service.py        # 3-model pipeline (217 LOC)
        ├── document_services.py # upload/dedup (96 LOC)
        └── graph_service.py     # UMAP (37 LOC)
```

## 2. Data model (`app/models/document.py`)

```python
class Document(Base):
    __tablename__ = "documents"
    id: Mapped[UUID]                # uuid4 pk
    filename: Mapped[str]
    relative_path: Mapped[str]      # e.g. "inbound/<hash16>.<ext>"
    content_hash: Mapped[str|None]  # unique + indexed (SHA256)
    tags: Mapped[list]              # JSON column, default []
    caption: Mapped[str|None]
    embedding: Mapped[list|None]    # JSON array of 512 floats
    created_at / updated_at         # server_default now(), onupdate now()
    processing_progress: Mapped[int]# 0→100
```

## 3. Database layer (`app/db/database.py`)

```python
# async — for FastAPI endpoints
engine = create_async_engine(ACTIVE_DATABASE_URL, echo=True, pool_pre_ping=True)
AsyncSessionLocal = async_sessionmaker(engine, expire_on_commit=False)
async def get_session() -> AsyncSession

# sync — for background AI worker (SQLite can't share async conn across threads)
sync_engine = create_engine(get_sync_database_url(),
    connect_args={"timeout": 30, "check_same_thread": False})
SessionLocal = sessionmaker(bind=sync_engine, autocommit=False, autoflush=False)
```

`app/core/config.py` `Settings`: `DATABASE_URL`, `DATA_BASE_DIR`, `DEMO_MODE` (default True), `PUBLIC_BASE_URL`; helper `get_data_base_path()`.

## 4. API endpoints (`app/api/routers/documents.py`)

```python
@router.post("/upload")
async def upload(file: UploadFile, session: AsyncSession = Depends(get_session))
    # DEMO_MODE → 403; ext ∈ {.jpg,.jpeg,.png,.gif,.bmp,.webp}
    # doc = await upload_document(file, session)
    # BackgroundTasks.add_task(process_document_ai_async, doc.id)
    # → {id, message: "AI processing started"}

@router.get("")                    # List[DocumentOut], ORDER BY id DESC, limit/offset
@router.get("/search")             # ?q= → ILIKE %q% on CAST(tags AS String), caption, filename
@router.get("/graph")              # → {nodes, links} via graph_service + tag intersection
@router.patch("/{document_id}/tags")  # merge user tags
@router.delete("/{document_id}")   # remove row (+ file cleanup path)
```

## 5. Upload service (`app/services/document_services.py`)

```python
async def upload_document(file: UploadFile, session: AsyncSession) -> Document:
    content = await file.read()
    content_hash = hashlib.sha256(content).hexdigest()
    existing = await session.scalar(select(Document).where(Document.content_hash == content_hash))
    if existing:
        # self-healing: if file missing at stored path → resave + update relative_path
        return existing                       # no re-processing
    filename = f"inbound/{content_hash[:16]}.{ext}"
    write to DATA_BASE_DIR/filename
    doc = Document(...); session.add(doc); await session.commit()
    return doc

def get_document_absolute_path(relative_path: str) -> Path
```

## 6. AI pipeline (`app/services/ai_service.py`)

Models loaded **at import time**, guarded by `DEMO_MODE`:

```python
yolo_model = YOLO('yolo11n.pt')                                   # ultralytics
moondream_model = AutoModelForCausalLM.from_pretrained(
    "vikhyatk/moondream2", revision="2025-01-09",
    trust_remote_code=True, device_map={"": device}, torch_dtype=torch.float16)
clip_model, _, clip_preprocess = open_clip.create_model_and_transforms(
    'ViT-B-32', pretrained='openai')
```

```python
def process_document_ai(doc_id: UUID) -> None:
    # SYNC worker; SessionLocal() session
    # progress commits: 10 → 20 → 40 → 80 → 100
    # 1. preprocess_image(max_size=1024): PIL RGB, LANCZOS resize if needed
    # 2. yolo_tags = run_yolo(image_path)
    #      yolo_model.predict(conf=0.35, half=True, imgsz=640, device=mps|cpu)
    #      → class names from result.boxes
    # 3. caption, keywords = moondream caption+tags
    #      enc_image = moondream_model.encode_image(img_rgb)
    #      answer_question("DESCRIPTION: [2 sentences] TAGS: [5 words]")
    #      parse DESCRIPTION/TAGS lines; fallback: caption=resp[:200],
    #      keywords = extract_ai_keywords(enc_image)  # 2nd VLM call, 3 objects
    # 4. embedding = generate_embedding(image_path)
    #      clip_preprocess → clip_model.encode_image → L2-normalize → 512 list
    # 5. unique_tags = list(set(yolo_tags + keywords))[:15]
    #    UPDATE Document: tags, caption, embedding, progress=100
    # finally: torch.mps.empty_cache() if MPS

async def process_document_ai_async(doc_id: UUID):
    loop.run_in_executor(executor, process_document_ai, doc_id)  # ThreadPool ×3

def generate_embedding(image_path) -> list[float] | None
def run_yolo(image_path) -> list[str]
def extract_ai_keywords(enc_image) -> list[str]
```

## 7. Graph service (`app/services/graph_service.py`)

```python
def calculate_2d_projection(embeddings: list[list[float]]) -> list[list[float]]:
    X = np.array(embeddings)                       # (n,512)
    n_neighbors = min(15, n_samples - 1) clamped ≥ 2
    coords = umap.UMAP(n_components=2, min_dist=1.0,
                       n_neighbors=n_neighbors, random_state=42).fit_transform(X)
    # min-max normalize each axis → [0, 1000]
    return coords.tolist()
```

Link rule (in router): for all pairs of docs with embeddings, `|tags_i ∩ tags_j| ≥ 3` → link. Plus frontend adds a synthetic center node (0,0,0) linked to all.

## 8. Frontend (`frontend/src/`)

```jsx
// App.jsx (~336 LOC)
// state: documents, searchQuery, viewMode('grid'|'constellation'), selectedDoc, loading
// effects: debounced search (500ms); polling every 1000ms while any doc lacks tags/caption
// handlers: handleAddTag, handleSearch, handleDelete, onFileChange (upload)

// components/Constellation.jsx (~166 LOC)
// <ForceGraph3D> from react-force-graph-3d
//   nodeThreeObject: THREE.TextureLoader sprite (node.img, CORS-enabled)
//   white selection rings; neon-yellow links w/ directional particles
//   forces: charge(-300), link distance, center(0.05)
//   click node → side panel (image, caption, tags)

// api.js — Axios: getDocuments, searchDocuments, uploadDocument,
//                  deleteDocument, addTags  (baseURL = VITE_API_BASE_URL)
```

## 9. Request lifecycle summary

1. `POST /documents/upload` → dedup by SHA256 → row + file → 202-style response with doc id.
2. `process_document_ai_async` offloads to thread → sequential 3-model inference with progress commits (frontend polls `GET /documents`).
3. `GET /documents/graph` → fetch embedded docs → UMAP projection + tag-overlap links → JSON → ForceGraph3D.
4. `PATCH /{id}/tags`, `DELETE /{id}` → direct row ops; delete also removes file.

## 10. Edge cases handled

- Duplicate uploads → return existing doc (no reprocess); missing file self-heals.
- DEMO_MODE → upload blocked (403), model imports skipped.
- n<2 embeddings → UMAP edge case returns zeros.
- Moondream parse failure → caption/keyword fallbacks.
- MPS cleanup → `torch.mps.empty_cache()` in `finally`.
