# SignBridge – Multimedia Work Split by Team Member

> This document maps each team member's work directly to **Multimedia Systems concepts**, making it easy to explain who did what during the viva.

---

## Overview: Where Multimedia Lives in This Project

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         MULTIMEDIA SYSTEMS PIPELINE                         │
├─────────────┬─────────────┬─────────────┬─────────────┬─────────────────────┤
│   INPUT     │ PREPROCESS  │  RETRIEVAL  │ COMPOSITION │     RENDERING       │
│             │             │             │             │                     │
│ Text        │ Lowercase   │ Local Video │ Ordered     │ Video Playback      │
│ Speech      │ Contraction │ MS-ASL DB   │ Queue       │ YouTube Streaming   │
│ Camera      │ Spell Check │ YouTube API │ Fallback    │ Fingerspelling      │
│             │ Synonyms    │ Fingerspell │ Chain       │ Images + Text       │
│             │             │             │             │                     │
│   KUMAR     │   KUMAR     │   KUMAR     │   KUMAR     │      PETER          │
│  + PETER    │             │  + KRANTHI  │  + PETER    │                     │
│  (Mic UI)   │             │  (Dataset)  │             │                     │
├─────────────┴─────────────┴─────────────┴─────────────┴─────────────────────┤
│                         MEDIA STORAGE & FORMATS                             │
│          MP4 Videos │ JPG Images │ JSON Metadata │ WAV Audio               │
│                              KRANTHI + KUMAR                                │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 1. Kumar – Backend & Core Translation Logic
### Primary Files: `app.py`, API Routes
### Multimedia Contribution: **Input Acquisition → Preprocessing → Retrieval → Composition**

| What Kumar Built | Multimedia Concept / Theory |
|---|---|
| `POST /process-sentence` route | **Media Analysis & Selection Engine** — converts text input into structured media descriptors |
| Text lowercasing + contraction expansion | **Text Normalization** — preprocessing raw input into canonical form for media matching |
| Autocorrect (`autocorrect.Speller`) | **Noise Reduction** — cleaning corrupted/typo input before media lookup |
| Synonym dictionary (`thanks` → `thank you`) | **Semantic Mapping** — aligning user vocabulary to available media vocabulary |
| Punctuation stripping | **Tokenization** — breaking input into discrete media-query units |
| Greedy longest-phrase matching | **Content-Based Retrieval** — n-gram search over media index for best match |
| Local video file check (`os.path.exists`) | **Media Existence Verification** — checking storage before promising playback |
| MS-ASL JSON preload at startup | **Indexing & Caching** — building in-memory lookup table for O(1) media retrieval |
| YouTube fallback with start/end times | **Streaming Media Metadata** — preparing temporal clip descriptors for remote playback |
| Fingerspelling fallback generation | **Graceful Degradation** — generating lowest-level media representation when high-level is unavailable |
| `POST /speech-to-text` route | **Audio Acquisition & Recognition** — converting speech waveform to text using Google Speech API |
| Queue JSON output | **Media Composition Descriptor** — structured playlist for frontend rendering engine |
| Error handling (try/except) | **Fault Tolerance** — ensuring one missing dataset doesn't crash the entire pipeline |

### Kumar's Key Multimedia Systems Principles:
1. **Cross-Modal Transformation** — text/audio → video composition plan
2. **Content-Based Retrieval** — matching text tokens to media assets by name/synonym
3. **Temporal Metadata** — attaching start/end timestamps for YouTube clip extraction
4. **Graceful Degradation** — 3-level fallback (local → YouTube → fingerspelling)
5. **Indexing** — preloading MS-ASL JSON to avoid repeated disk reads

### Viva Answer Template (Kumar):
> "My role was the backend intelligence layer. I implemented the cross-modal transformation pipeline: taking text or speech input, preprocessing it through normalization and noise reduction, then performing content-based retrieval against our local media index and MS-ASL database. If no match is found, the system gracefully degrades to fingerspelling. The output is a composed media queue with temporal metadata that Peter's frontend engine renders."

---

## 2. Peter – Frontend UI/UX & Playback Engine
### Primary File: `templates/index.html`
### Multimedia Contribution: **Rendering → Presentation → Interaction → Feedback**

| What Peter Built | Multimedia Concept / Theory |
|---|---|
| `VideoQueue` class | **Media Playback Engine / Temporal Synchronizer** — state machine for sequential media rendering |
| `playSource()` — local MP4 playback | **File-Based Media Rendering** — HTML5 `<video>` element decoding and display |
| `playYouTube()` — YouTube IFrame | **Streaming Media Playback** — embedded player with start/end time control |
| `playFingerspell()` — letter videos | **Sequential Micro-Media Composition** — recursive playback of tiny media units |
| Video → Image → Text fallback chain | **Layered Fallback Rendering** — 3 visual layers with crossfade transitions |
| `hideAllMedia()` + opacity transitions | **Media Visibility Management** — z-index switching with CSS crossfade |
| `handleVideoEnd()` + `setTimeout` | **Inter-Media Synchronization** — ensuring item N finishes before item N+1 starts |
| YouTube `setTimeout` duration control | **Temporal Trimming** — calculating `(end - start) / speed` for clip boundaries |
| 5-second YouTube timeout | **Streaming Resilience** — detecting stalled streams and falling back |
| Word highlight pills | **Visual Feedback / Progress Indication** — showing playback state per media unit |
| Progress bar + counter | **QoE Visualization** — user-perceived progress through the media queue |
| Pause / Resume / Replay / Speed | **Interactive Media Control** — VCR-style controls over playback state machine |
| Dark/Light mode | **Accessibility & User Preference** — adapting presentation to user environment |
| Confetti animation on completion | **Reward Feedback** — positive reinforcement after media consumption |
| Web Speech API mic button | **Audio Input Acquisition** — browser-native speech recognition UI |
| MediaPipe hand tracking UI | **Video Input Acquisition** — webcam feed with real-time landmark overlay |
| `localStorage` history | **Personal Media Session History** — client-side persistence of past translations |
| CSS animations (fade, pulse, slide) | **Motion Graphics** — enhancing perceived quality of media transitions |

### Peter's Key Multimedia Systems Principles:
1. **Temporal Synchronization** — queue-based sequential playback with event-driven transitions
2. **Multimodal Integration** — text input + audio input + video output + camera feedback
3. **Inter-Media Synchronization** — switching between HTML5 video, YouTube IFrame, and static images
4. **QoE (Quality of Experience)** — progress bars, word highlights, smooth transitions, speed control
5. **Media Adaptation** — playback speed adjustment (0.5x–2x) for user preference
6. **Intra-Media Synchronization** — fingerspelling videos synchronized with letter images and text glyphs

### Viva Answer Template (Peter):
> "My role was the frontend rendering and presentation layer. I built the VideoQueue playback engine that handles temporal synchronization across three different media types: local MP4 files, YouTube streaming clips, and fingerspelling sequences. The system switches between video, image, and text layers with smooth crossfades, provides interactive playback controls, and gives rich visual feedback through word highlighting, progress bars, and animations. I also implemented the multimodal input features: microphone speech recognition and webcam hand tracking."

---

## 3. Kranthi – Dataset, Testing, Validation & Documentation
### Primary Files: `setup_dataset.py`, `organize_dataset.py`, `static/gestures/`
### Multimedia Contribution: **Media Storage → Format Management → Quality Assurance**

| What Kranthi Built | Multimedia Concept / Theory |
|---|---|
| `setup_dataset.py` — placeholder video generator | **Synthetic Media Generation** — using OpenCV to create test videos when real data is unavailable |
| OpenCV `VideoWriter` with `mp4v` FourCC | **Video Encoding** — generating H.264 MP4 files at 30fps, 450×450 resolution |
| `organize_dataset.py` — WLASL importer | **Media Asset Management** — parsing metadata JSON and organizing video files by word name |
| WLASL dataset integration | **Real Media Ingestion** — importing authentic ASL video content into the system |
| MS-ASL dataset organization | **Streaming Media Catalog** — curating YouTube clip metadata with temporal annotations |
| ISL dataset preparation | **Multilingual Media Support** — maintaining separate media libraries for different sign languages |
| Alphabet videos (a–z) | **Fingerspelling Media Library** — creating baseline visual alphabet for fallback |
| `static/gestures/asl/` & `/isl/` folders | **Hierarchical Media Storage** — structured filesystem layout for fast retrieval |
| Video naming convention (`hello.mp4`) | **Media Naming Schema** — consistent identifier mapping between text and files |
| Fallback testing (known/unknown words) | **Media Coverage Validation** — verifying graceful degradation across all fallback levels |
| Dataset documentation | **Media Metadata Documentation** — recording source, format, and coverage information |
| Sign mapping validation | **Semantic Accuracy Testing** — confirming text-to-sign mappings are correct |
| Demo readiness checks | **End-to-End Media Pipeline Validation** — ensuring all components work together |

### Kranthi's Key Multimedia Systems Principles:
1. **Media Formats & Compression** — MP4 (H.264) for video, JPG for images, JSON for metadata
2. **Media Storage Architecture** — hierarchical directory structure for O(1) file path resolution
3. **Synthetic vs. Real Media** — placeholder generation for development vs. authentic datasets for production
4. **Media Coverage Analysis** — understanding what percentage of vocabulary has full video coverage
5. **Quality Assurance** — testing fallback chains to ensure output continuity

### Viva Answer Template (Kranthi):
> "My role was media asset management and quality assurance. I prepared the multimedia datasets that power the system: WLASL for real ASL videos, MS-ASL for YouTube fallback metadata, and ISL for Indian Sign Language support. I built scripts to generate placeholder videos using OpenCV when real data isn't available, and to organize downloaded datasets into our structured storage. I also tested the fallback chains to verify that when a sign video is missing, the system correctly degrades to YouTube clips or fingerspelling, ensuring continuous media output."

---

## Cross-Cutting Multimedia Concepts (All 3 Members)

| Concept | How It Appears in the Project | Who Contributed |
|---|---|---|
| **Multimodal Input** | Text + Speech + Camera | Kumar (API), Peter (UI), Kranthi (camera testing) |
| **Cross-Modal Transformation** | Text/Audio → Video plan → Video playback | Kumar (plan), Peter (playback) |
| **Temporal Synchronization** | Queue-based sequential playback with timing control | Peter (engine), Kumar (metadata) |
| **Graceful Degradation** | Full sign → YouTube → fingerspell video → image → text | Kumar (logic), Peter (rendering), Kranthi (datasets) |
| **Media Retrieval** | Local filesystem + in-memory JSON index | Kumar (index), Kranthi (files) |
| **Media Rendering** | HTML5 Video + YouTube IFrame + Image + Text | Peter |
| **Media Formats** | MP4 (H.264), JPG, JSON, WAV | Kranthi (prep), Kumar (handling) |
| **QoE / User Feedback** | Progress bars, highlights, animations, confetti | Peter |
| **Fault Tolerance** | Missing datasets don't crash the app | Kumar (code), Kranthi (testing) |

---

## Visual: Multimedia Pipeline with Names

```
┌──────────────────────────────────────────────────────────────────────────┐
│                         SIGNBRIDGE MULTIMEDIA PIPELINE                    │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐                 │
│  │   INPUT      │   │  PREPROCESS  │   │  RETRIEVAL   │                 │
│  │              │   │              │   │              │                 │
│  │ • Text       │──▶│ • Lowercase  │──▶│ • Local MP4  │                 │
│  │ • Speech     │   │ • Contractions│  │ • MS-ASL DB  │                 │
│  │ • Camera     │   │ • Spell Check│   │ • YouTube API│                 │
│  │              │   │ • Synonyms   │   │ • Fingerspell│                 │
│  │   [PETER UI] │   │   [KUMAR]    │   │ [KUMAR +     │                 │
│  │   [KUMAR API]│   │              │   │  KRANTHI]    │                 │
│  └──────────────┘   └──────────────┘   └──────────────┘                 │
│                                                 │                        │
│                                                 ▼                        │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                     COMPOSITION (Queue Builder)                   │   │
│  │                                                                   │   │
│  │  [{word:"hello", type:"word", video:"..."},                       │   │
│  │   {word:"thanks", type:"youtube", video_id:"...", start:1.2}]    │   │
│  │                                                                   │   │
│  │                         [KUMAR]                                   │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                                 │                        │
│                                                 ▼                        │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                     RENDERING (VideoQueue Engine)                 │   │
│  │                                                                   │   │
│  │  ┌─────────┐   ┌─────────┐   ┌─────────┐   ┌─────────┐          │   │
│  │  │  VIDEO  │   │ YOUTUBE │   │  IMAGE  │   │  TEXT   │          │   │
│  │  │  Layer  │   │  Layer  │   │  Layer  │   │  Layer  │          │   │
│  │  └─────────┘   └─────────┘   └─────────┘   └─────────┘          │   │
│  │       │             │             │             │                │   │
│  │       └─────────────┴─────────────┴─────────────┘                │   │
│  │                         │                                        │   │
│  │                    [PETER]                                       │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                                 │                        │
│                                                 ▼                        │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                     FEEDBACK & INTERACTION                        │   │
│  │                                                                   │   │
│  │  • Word Highlights  • Progress Bar  • Confetti  • Speed Control  │   │
│  │  • Pause/Resume     • History       • Dark Mode • Mic Button     │   │
│  │                                                                   │   │
│  │                    [PETER]                                        │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                                                          │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                     MEDIA STORAGE LAYER                           │   │
│  │                                                                   │   │
│  │  static/gestures/asl/*.mp4   ←── WLASL + Placeholders [KRANTHI]  │   │
│  │  static/gestures/isl/*.mp4   ←── ISL Dataset          [KRANTHI]  │   │
│  │  MS-ASL/MSASL_train.json     ←── YouTube Metadata     [KRANTHI]  │   │
│  │  static/gestures/alphabets_images/*.jpg              [KRANTHI]   │   │
│  │                                                                   │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                                                          │
└──────────────────────────────────────────────────────────────────────────┘
```

---

## Quick Viva Cheat Sheet by Person

### If the professor asks Kumar:
- "Explain the multimedia pipeline" → Input → Preprocess → Retrieve → Compose
- "How does text become video?" → Cross-modal transformation via queue generation
- "What is graceful degradation?" → 3-level fallback chain in the backend
- "Why preload MS-ASL?" → Indexing for O(1) media retrieval

### If the professor asks Peter:
- "How is temporal sync handled?" → VideoQueue state machine with event-driven transitions
- "How do you switch between media types?" → Layered visibility with crossfade
- "What input modalities exist?" → Text, speech, camera (multimodal integration)
- "How do you handle YouTube streaming?" → IFrame API with calculated duration timeouts

### If the professor asks Kranthi:
- "What datasets are used?" → WLASL, MS-ASL, ISL — real + synthetic media
- "How are videos created?" → OpenCV VideoWriter generating MP4 placeholders
- "What is the fallback strategy?" → Tested 4-level degradation chain
- "How is data organized?" → Hierarchical storage with naming conventions

---

## Summary Table

| Member | Primary Multimedia Role | Key Files | Core Concepts |
|---|---|---|---|
| **Kumar** | **Media Analyst & Composer** | `app.py` | Cross-modal transformation, content-based retrieval, indexing, graceful degradation, fault tolerance |
| **Peter** | **Media Renderer & Presenter** | `templates/index.html` | Temporal synchronization, multimodal integration, streaming playback, QoE, interaction design |
| **Kranthi** | **Media Curator & Validator** | `setup_dataset.py`, `organize_dataset.py`, `static/gestures/` | Media formats (MP4/JPG/JSON), synthetic generation, storage architecture, coverage testing |

---

**Use this document to clearly articulate who built what and how each piece connects to Multimedia Systems theory.**
