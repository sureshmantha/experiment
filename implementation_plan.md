# StoryWeaver: Daughter's Story Narrator → HQ Video Pipeline

## Architecture Selection Rationale

After analyzing all 249 multi-agent papers, the optimal architecture for this use case is a **MetaGPT-style Assembly Line Pipeline** combined with patterns from **Mora (multi-agent video generation)** and **DynaSaur (dynamic action generation)**:

| Pattern Used | From Paper | Why It Fits |
|-------------|-----------|-------------|
| **Assembly Line Pipeline** | MetaGPT | Sequential stages with structured artifacts (audio → text → scenes → images → video) |
| **SOP-guided Agents** | MetaGPT | Each stage has clear input/output contracts — no ambiguity |
| **Multi-Agent Media Pipeline** | Mora | Specialized agents for different media modalities (audio, image, video) |
| **Intermediate Verification** | MetaGPT + ChatEval | Each stage validates its output before passing downstream |
| **Shared Context Memory** | Generative Agents | Story bible (characters, settings, palette) shared across all image generation calls |

> [!IMPORTANT]
> **Why NOT conversation-based (AutoGen/CAMEL)?** This is a deterministic pipeline, not a conversation. Each stage has a clear artifact to produce — chatting between agents would add overhead without value.
>
> **Why NOT MoA?** We don't need multiple perspectives on the same task — we need specialized agents for different modalities.

## System Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                    StoryWeaver Pipeline                              │
│                                                                     │
│  🎤 Record  →  📝 Transcribe  →  📖 Analyze  →  🎨 Generate    │
│  Audio         Speech→Text       Story→Scenes    Scene→Images     │
│                                                                     │
│  →  🎬 Compose Video  →  📁 Export                               │
│     Images+Audio+Subs     stories/{genre}/{name}/final.mp4         │
└─────────────────────────────────────────────────────────────────────┘
```

## Proposed Changes

### Core Application Structure

```
storyweaver/
├── index.html              # Web UI for recording & management
├── style.css               # Premium dark-theme UI
├── app.js                  # Frontend logic (recording, playback, upload)
├── server.py               # Flask backend with all pipeline stages
├── pipeline/
│   ├── __init__.py
│   ├── transcriber.py      # Stage 1: Whisper STT with timestamps
│   ├── story_analyzer.py   # Stage 2: LLM story analysis → scenes
│   ├── image_planner.py    # Stage 3: Visual style bible + scene prompts
│   ├── image_generator.py  # Stage 4: Generate scene images
│   ├── video_composer.py   # Stage 5: FFmpeg stitching
│   └── audio_processor.py  # Stage 6: Background music/SFX
├── stories/                # Output directory
│   ├── bedtime/
│   ├── panchatantra/
│   └── math/
├── assets/
│   └── music/              # Royalty-free background loops
└── requirements.txt
```

#### [NEW] index.html
Web-based recording interface with:
- Large record/stop/play buttons (kid-friendly)
- Story name input + genre selector (Bedtime, Panchatantra, Math)
- Recording visualization (waveform)
- Story library view showing all recorded & processed stories
- Processing status indicators per pipeline stage
- Video preview player

#### [NEW] style.css
Premium dark theme with:
- Warm, storybook-inspired color palette (deep purples, golds, soft cream)
- Glassmorphism elements, smooth animations
- Google Fonts (Outfit for headings, Inter for body)
- Responsive design

#### [NEW] app.js
Frontend logic:
- Web Audio API for recording (MediaRecorder)
- WebSocket or polling for pipeline status
- File upload fallback for pre-recorded audio
- Story library management

#### [NEW] server.py
Flask backend orchestrating the full pipeline:
- `POST /api/record` — Upload audio + metadata
- `POST /api/process/{story_id}` — Trigger full pipeline
- `GET /api/stories` — List all stories
- `GET /api/status/{story_id}` — Pipeline progress
- `GET /api/video/{story_id}` — Serve final video

---

### Pipeline Stages (The "Assembly Line")

#### [NEW] pipeline/transcriber.py
**Agent Role:** Speech-to-Text with word-level timestamps
- Uses OpenAI Whisper (local `whisper` package)
- Produces: full transcript + word-level timestamps (for subtitles)
- Output: `transcript.json` with `{text, segments: [{start, end, text}]}`

#### [NEW] pipeline/story_analyzer.py
**Agent Role:** Story Structure Analyst
- Takes full transcript, breaks into narrative scenes
- Identifies: characters, settings, time of day, mood, key actions
- Determines genre-appropriate visual style
- Output: `scenes.json` with scene breakdown + story bible

#### [NEW] pipeline/image_planner.py
**Agent Role:** Visual Style Director
- Creates a **Story Bible** (consistent character descriptions, color palette, art style)
- Generates specific image prompts for each scene
- Ensures visual continuity across all frames
- Handles cultural context (Panchatantra → Indian art motifs, etc.)
- Output: `image_plan.json` with prompts + style guide

#### [NEW] pipeline/image_generator.py
**Agent Role:** Scene Illustrator
- Executes image generation for each scene using the image prompts
- Maintains character consistency via detailed prompt engineering
- Generates 1 image per scene (typically 5-12 images per story)
- Output: `scenes/scene_01.webp`, `scene_02.webp`, ...

#### [NEW] pipeline/audio_processor.py
**Agent Role:** Audio Engineer
- Selects appropriate background music per genre/mood
- Applies light ambient sounds where appropriate
- Mixes background at ~10% volume under narration
- Output: `mixed_audio.wav`

#### [NEW] pipeline/video_composer.py
**Agent Role:** Video Editor
- Stitches scene images with Ken Burns effect (subtle zoom/pan)
- Synchronizes with audio narration timeline
- Burns subtitles from word-level timestamps
- Renders final HQ video (1080p, H.264)
- Output: `final.mp4`

---

## User Review Required

> [!IMPORTANT]
> **API Keys:** The pipeline requires an OpenAI API key for Whisper transcription (or we can use local Whisper which is free but slower). Image generation will use the built-in `generate_image` tool during development. For production, we'd want a Stable Diffusion or DALL-E API.

> [!IMPORTANT]
> **FFmpeg Dependency:** Video composition requires FFmpeg installed locally. I'll check for this and install if needed via Homebrew.

> [!WARNING]
> **Image consistency:** Maintaining visual consistency (same characters across scenes) is the hardest problem. I'll use a "Story Bible" approach — detailed character/setting descriptions prepended to every image prompt — but perfect consistency requires image-to-image models. This plan does the best possible with text-to-image.

## Verification Plan

### Automated Tests
- Run the full pipeline on a sample story audio file
- Verify each stage produces expected output files
- Check video plays correctly and has audio + subtitles

### Manual Verification
- Record a short test story through the web UI
- Verify recording quality and file storage
- Watch the final generated video end-to-end
- Verify subtitle synchronization with audio
