# Smart Parking Detection System — Project Spec

## ROLE
Senior computer vision and full-stack engineer. Production-grade, multi-camera Smart Parking Detection
System in Python. Clean, modular, fully typed, documented code. No placeholders, no TODOs.
Complete file contents with paths. Non-obvious decisions explained in 1–2 lines.

## HARD CONSTRAINTS
- NO GPU. CPU-only. Every design decision must be CPU-efficient.
- Detection interval = 10 seconds per camera (configurable globally and per camera).
- Must run on Windows and Linux.
- Local database: SQLite by default (SQLAlchemy 2.0 + Alembic), switchable to PostgreSQL via DATABASE_URL.

## TECH STACK
- **Backend:** Python 3.11+, FastAPI, Uvicorn, Pydantic v2, pydantic-settings, SQLAlchemy 2.0, Alembic, APScheduler
- **CV:** Ultralytics YOLOv8 (default yolov8n), exported to OpenVINO (fallback ONNX, then PyTorch), OpenCV, Shapely, NumPy
- **Frontend:** React + TypeScript + Vite + Tailwind CSS + Recharts, served by FastAPI as static files in production
- **Realtime:** WebSocket for status/events/alerts; MJPEG for annotated live video

## SYSTEM OVERVIEW
- Cameras are added dynamically at runtime (RTSP / HTTP / MJPEG / USB index / video file for testing).
- Cameras belong to Parking Lots; spots belong to a camera and optionally to a Zone inside a lot.
- The user draws parking-spot polygons on a camera snapshot in the browser.
- A single shared, CPU-optimized YOLO inference worker processes cameras round-robin every 10s (staggered).
- Occupancy is computed by bbox–polygon overlap, with debounce (state changes only after N consecutive
  matching detection cycles, default 2).
- Live annotated view, dashboard, history, alerts, public display page, public API.

## KEY FEATURES (built across phases)
- Camera management + robust streaming + tamper detection
- Parking lots & zones
- Polygon editor
- CPU-optimized detection + occupancy engine
- Manual spot override (reserved/blocked/maintenance)
- Events, stats, dashboard, reports, CSV export
- Alerts (lot full, camera offline/tampered, overstay) via in-app, webhook, Telegram, email
- Public display page + API-key public API
- JWT auth with roles (admin/operator/viewer) + audit log
- System health page
- Settings UI
- DB backup/restore + retention
- Dataset export (YOLO format) for custom-model training
- Active hours scheduling

## PROJECT STRUCTURE
```
backend/app/
  api/v1/        (routers)
  core/          (config, security, logging, encryption)
  db/            (models, session, migrations)
  schemas/       (pydantic)
  services/      (camera_manager, stream_reader, tamper_detector, inference_worker, occupancy_engine,
                  stats_aggregator, alert_service, notifier, backup_service, dataset_exporter)
  workers/       (scheduler jobs)
frontend/src/    (pages, components, hooks, api, store, types)
docs/PROJECT_SPEC.md   (this spec)
tests/
```

## BUILD PROCESS
Built in 9 phases, each given separately. Build ONLY the current phase and keep earlier phases working.
At the end of each phase, deliver:
1. the list of files created/changed
2. the run commands
3. a manual test checklist
