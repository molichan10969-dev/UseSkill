# Stickman AI Video Generator (Phase 1 & Phase 2)

A lightweight, free, and open-source stickman video generator and AI scene planning engine built in Python. Converts natural language prompts (e.g., *"Create a funny stickman video explaining why students procrastinate"*) into structured `SceneSpec` JSON definitions and renders them into 720p MP4 animations.

---

## 🏗️ Architecture

```
User Prompt Idea ("Why students procrastinate")
       │
       ▼
AI Scene Planner (Ollama Provider / Local LLM)
       │
       ▼
Structured SceneSpec JSON (Pydantic validated)
       │
       ▼
Stickman Procedural Joint Animation Engine
       │
       ▼
OpenCV 720p MP4 Video Encoder
       │
       ▼
Output Video File (`output/demo_stickman.mp4`)
```

---

## 🚀 Key Features

### Phase 1: Procedural Animation Engine
- **Procedural Skeletal Rigging**: 10 2D joint coordinates calculated using trigonometric math.
- **Parametric Actions**: `idle`, `walk`, `run`, `wave`, `point`, `talk`, `jump`, `sit`.
- **Facial Expressions**: `neutral`, `happy`, `sad`, `surprised`, `angry`.
- **Vector Backgrounds**: `plain`, `classroom`, `office`, `home`, `outdoor`.
- **MP4 Video Renderer**: 720p 24 FPS video rendering with Pillow & OpenCV.

### Phase 2: AI Scene Planner
- **AI Provider Abstraction**: Modular `BaseAIProvider` interface.
- **Local Ollama Integration**: `OllamaProvider` connecting to local Ollama (`http://localhost:11434`, model `llama3.2`).
- **Strict JSON Prompting**: System prompt enforcing `SceneSpec` schema, actions, expressions, and percentage position bounds.
- **Graceful Error Handling**: Returns clear HTTP 503 error if Ollama service is offline without generating fake outputs.

---

## 🛠️ Project Structure

```
stickman-ai-video/
├── backend/
│   ├── app/
│   │   ├── main.py                 # FastAPI application & static server
│   │   ├── ai/                     # Phase 2: AI Scene Planner
│   │   │   ├── base.py             # BaseAIProvider abstract interface
│   │   │   ├── ollama_provider.py  # Local Ollama HTTP API provider
│   │   │   └── scene_planner.py    # AIScenePlanner service & JSON parser
│   │   ├── models/
│   │   │   └── scene.py            # Pydantic data models for scenes & stickmen
│   │   ├── animation/
│   │   │   ├── stickman.py         # Rig geometry & joint calculation engine
│   │   │   ├── background.py       # Programmatic 2D vector backgrounds
│   │   │   ├── scene_renderer.py   # Frame renderer with position interpolation
│   │   │   └── video_renderer.py   # OpenCV MP4 video encoder
│   │   └── api/
│   │       └── routes.py           # API endpoints (/api/video/plan, /api/video/generate-ai, etc.)
│   ├── tests/                      # Pytest test suite (16 tests)
│   └── requirements.txt
├── frontend/                       # Web UI (HTML, CSS, JS)
│   ├── index.html
│   ├── style.css
│   └── app.js
├── output/                         # Generated MP4 video files stored here
└── README.md
```

---

## ⚙️ Installation & Running

### Installation
```bash
python -m pip install -r backend/requirements.txt
```

### Running Backend API & Web UI
```bash
python -m uvicorn backend.app.main:app --reload --port 8000
```
Navigate to:
- **Web UI**: [http://localhost:8000/ui/](http://localhost:8000/ui/)
- **Swagger API Docs**: [http://localhost:8000/docs](http://localhost:8000/docs)

---

## 🤖 Using Local Ollama (Phase 2)

To enable live AI scene planning with Ollama:
1. Start Ollama locally:
   ```bash
   ollama run llama3.2
   ```
2. On [http://localhost:8000/ui/](http://localhost:8000/ui/), the top badge will turn green (**Ollama Online**).
3. Type any topic prompt and click **"Plan Scene with AI (JSON)"** or **"Generate Full AI Video (Ollama)"**.

---

## 🧪 Running Unit Tests

Run the full pytest suite (16 tests):
```bash
python -m pytest backend/tests -v
```
