---
type: project-documentation
project: eye-project
document: high-level-design
status: ongoing
tags:
  - project
  - engineering
  - documentation
  - hld
  - architecture
  - computer-vision
  - multimodal
last-reviewed: 2026-12-28
---

# EYE — High-Level Design (HLD)

Companion doc: `eye-project - LLD.md`. Local-first multimodal image platform: upload → 3-model AI enrichment (YOLO + VLM + CLIP) → semantic "Constellation" 3D graph exploration.

## 1. What it is

**EYE (Intelligent Visual Asset Management)** — a single-process FastAPI backend + React SPA that ingests images, enriches them with object tags (YOLOv11n), captions + keywords (Moondream2 VLM), and 512-dim embeddings (OpenCLIP ViT-B-32), then projects embeddings into 2D via UMAP and renders them as an interactive 3D force-directed "Constellation" graph where semantically similar images cluster together.

## 2. Design goals

| Goal | Design response |
|---|---|
| Local-first AI | All 3 models run in-process (PyTorch); no inference APIs |
| Dedup + integrity | SHA256 content-addressed storage; self-healing on missing files |
| Progressive UX | Upload returns immediately; background worker fills tags/caption/embedding; frontend polls `processing_progress` |
| Demo without GPU/models | `DEMO_MODE=True` skips model loading; seeded demo DB |
| Semantic exploration | UMAP 512D→2D + tag-overlap links → 3D force graph |

## 3. System context

```mermaid
flowchart LR
    Browser["Browser<br/>React 19 SPA (Vite build)"]

    subgraph EYE["Single service (Render / local)"]
        API["FastAPI :8000<br/>6 REST endpoints + static SPA"]
        Upload["document_services.py<br/>hash → dedup → content-addressed save"]
        Worker["ai_service.py<br/>background AI pipeline (ThreadPool ×3)"]
        Graph["graph_service.py<br/>UMAP projection"]
    end

    subgraph Models["In-process models (loaded at import)"]
        YOLO["YOLOv11n (ultralytics)"]
        Moon["Moondream2 VLM (HF transformers)"]
        CLIP["OpenCLIP ViT-B-32"]
        UMAPm["UMAP-learn"]
    end

    subgraph Storage["Persistent state"]
        DB[("SQLite eye.db<br/>documents table")]
        Disk["data/inbound/&lt;hash16&gt;.&lt;ext&gt;"]
    end

    Browser -->|REST| API
    API --> Upload --> DB & Disk
    API -->|BackgroundTasks| Worker
    Worker --> YOLO & Moon & CLIP
    Worker -->|writes tags/caption/embedding/progress| DB
    Browser -->|GET /documents/graph| API --> Graph --> UMAPm
    API -.serves.-> Browser
```

## 4. Major components

| Component | Path | Role |
|---|---|---|
| FastAPI app | `backend/main.py` | App init, CORS, mounts `/data` + SPA static; calls `init_db` |
| Documents router | `app/api/routers/documents.py` | 6 endpoints: upload, list, search, graph, update tags, delete |
| ORM model | `app/models/document.py` | `Document`: UUID pk, filename, relative_path, content_hash (unique+indexed), tags JSON, caption, embedding JSON, processing_progress |
| DB layer | `app/db/database.py` | **Dual engines**: async (`aiosqlite`) for endpoints, sync for worker thread |
| Config | `app/core/config.py` | `Settings`: DATABASE_URL, DATA_BASE_DIR, DEMO_MODE, PUBLIC_BASE_URL |
| Upload service | `app/services/document_services.py` | SHA256 → dedup check → `inbound/<hash16>.<ext>` → self-healing resave |
| AI service | `app/services/ai_service.py` | Sequential pipeline: preprocess → YOLO → Moondream → CLIP → merge; progress commits 10→20→40→80→100 |
| Graph service | `app/services/graph_service.py` | `calculate_2d_projection`: UMAP(n=2, min_dist=1, adaptive neighbors) → normalize [0,1000] |
| React app | `frontend/src/App.jsx` | Grid/constellation views, debounced search, 1s progress polling, tag editor |
| Constellation | `frontend/src/components/Constellation.jsx` | `react-force-graph-3d` + three.js; image-sprite nodes, particle links, custom forces |
| API client | `frontend/src/api.js` | Axios wrappers |

## 5. End-to-end flows

### Upload → enrich → browse

```mermaid
sequenceDiagram
    participant U as React SPA
    participant API as documents.py
    participant DS as document_services
    participant DB as SQLite
    participant AI as ai_service (worker thread)
    participant M as YOLO/Moondream/CLIP

    U->>API: POST /documents/upload (file)
    API->>DS: upload_document(file)
    DS->>DS: sha256(content) → dedup check
    alt duplicate
        DS-->>API: existing Document (self-heal path if file missing)
    else new
        DS->>DB: INSERT Document(progress=0)
        DS->>Disk: write inbound/<hash16>.<ext>
    end
    API->>AI: BackgroundTasks → process_document_ai_async(doc.id)
    API-->>U: {id, "AI processing started"}

    loop progress polling (1s)
        U->>API: GET /documents
        API-->>U: docs w/ processing_progress
    end

    AI->>M: preprocess(1024px) → YOLO tags → Moondream caption+keywords → CLIP 512D embed
    AI->>DB: UPDATE tags(≤15), caption, embedding, progress=100
```

### Graph visualization

```mermaid
flowchart LR
    FE["Constellation.jsx"] -->|GET /documents/graph| API
    API --> Q["SELECT docs WHERE embedding IS NOT NULL"]
    Q --> UMAP["graph_service.calculate_2d_projection<br/>UMAP 512D→2D → [0,1000]²"]
    Q --> Links["O(n²) tag-intersection<br/>link if |shared tags| ≥ 3"]
    UMAP & Links --> JSON["{nodes:[{id,x,y,img,caption,tags}], links:[...]}"]
    JSON --> FE
    FE --> FG["ForceGraph3D<br/>sprite textures + charge(-300) + link dist + center"]
```

## 6. Storage

| Store | Detail |
|---|---|
| SQLite `eye.db` | one `documents` table; embedding stored as JSON array inline (no vector DB) |
| `backend/data/inbound/` | content-addressed files `<sha256[:16]>.<ext>` |
| `backend/yolo11n.pt` | YOLO weights (yolo11m.pt present but unused) |
| HF cache | Moondream2 pinned revision `2025-01-09`, `trust_remote_code=True`, fp16 |
| Alembic | 4 migrations exist but runtime uses `init_db`/metadata create |

## 7. Modes & deployment

- **Full mode** (default local): loads all 3 models at import; heavy but real AI.
- **DEMO_MODE=True** (Render default): skips model loading entirely; upload/search/graph still work on seeded/demo data.
- **Deployment**: `render.yaml` single web service; FastAPI serves built `frontend/dist/` + `/data` images; region Oregon, free plan. GitHub-free SQLite (ephemeral disk caveat).

## 8. Design trade-offs

- **JSON-column embeddings vs vector DB**: fine at demo scale (hundreds of images); graph does brute-force O(n²) tag linking and UMAP over all embeddings per request — acceptable locally, would need ANN index at scale.
- **ThreadPoolExecutor(3) for AI**: models are not thread-safe but pipeline is sequential per doc; 3 workers = bounded parallelism without async complexity.
- **Polling vs SSE/WebSocket**: simple 1s polling for progress — good enough for a demo UI.
- **Dual DB engines**: async for FastAPI endpoints, sync for worker — pragmatic SQLAlchemy pattern, slight complexity cost.
