# SignBridge Project – Working Details

This document explains how the project works end-to-end, especially:

- how a message entered in the frontend is converted into sign language playback,
- how the backend prepares the video queue,
- and how fallback logic works when exact word videos are missing.

---

## 1) Project Overview

**SignBridge** is a Flask-based web app that translates text/speech into sign language output.

It supports:

- **ASL / ISL mode toggle**
- **Text input** and **mic speech input**
- Word-level sign video playback
- Multi-word phrase matching (for example: `thank you`)
- Fallback to **MS-ASL YouTube clip** when local video is not present
- Final fallback to **fingerspelling** (letter videos/images/text)

Main files:

- `app.py` → backend routes + sentence processing + queue generation
- `templates/index.html` → frontend UI + playback engine + interaction logic
- `static/gestures/asl/` and `static/gestures/isl/` → local gesture videos
- `MS-ASL/MSASL_train.json` → fallback mapping for known words to YouTube clips

---

## 2) High-Level Data Flow

```text
User types message in frontend
      ↓
Frontend calls POST /process-sentence
      ↓
Backend cleans + normalizes sentence
      ↓
Backend creates queue items (word/youtube/fingerspell)
      ↓
Frontend receives queue JSON
      ↓
Frontend playback engine plays each item sequentially
      ↓
UI highlights active/completed words + updates progress
```

---

## 3) What Happens When User Types a Message

### Step A: Frontend Input and Trigger

In `templates/index.html`:

- User types text in textarea (`#textInput`)
- Clicks **Sign It!** button (`#signBtn`)
- JS function `processAndPlay(text)` is called

`processAndPlay` does:

1. Validates non-empty text
2. Checks easter egg keyword (`antigravity`)
3. Sends request to backend:
   - endpoint: `POST /process-sentence`
   - payload:
     ```json
     {
       "sentence": "<typed text>",
       "language": "asl" | "isl"
     }
     ```

### Step B: Backend Sentence Processing

In `app.py`, route `process_sentence()` receives the sentence and performs:

1. **Lowercasing**
2. **Contraction expansion**
   - example: `don't` → `do not`, `i'm` → `i am`
3. **Spelling auto-correction** using `autocorrect.Speller`
4. **Punctuation cleanup** (keeps alphanumeric and spaces)
5. **Synonym normalization**
   - example: `thanks` / `thx` / `ty` → `thank you`
6. **Greedy longest-phrase matching**
   - tries longest possible phrase first (n-gram style)

For each matched token/phrase, backend tries in order:

1. **Local word video exists?**
   - checks file: `static/gestures/<language>/<phrase>.mp4`
   - queue item type = `word`

2. **Else MS-ASL fallback exists?**
   - checks preloaded `msasl_db` from `MSASL_train.json`
   - queue item type = `youtube`
   - includes video ID + start/end time for clip trimming

3. **Else fingerspell fallback**
   - splits word into letters
   - queue item type = `fingerspell`
   - includes per-letter video/image paths

Finally backend returns:

```json
{
  "queue": [ ...items... ],
  "corrected_sentence": "..."
}
```

---

## 4) Queue Item Types Returned by Backend

### 4.1 `word` item

Used when exact local video is found.

Example shape:

```json
{
  "word": "hello",
  "type": "word",
  "video": "/static/gestures/asl/hello.mp4",
  "fallback_videos": ["/static/gestures/asl/h.mp4", "..."],
  "fallback_images": ["/static/gestures/alphabets_images/H.jpg", "..."]
}
```

### 4.2 `youtube` item

Used when local file is missing but MS-ASL mapping has that word.

```json
{
  "word": "challenge",
  "type": "youtube",
  "video_id": "<youtube_id>",
  "start": 1.2,
  "end": 2.6,
  "fallback_videos": [...],
  "fallback_images": [...]
}
```

### 4.3 `fingerspell` item

Used when word is not available in local dictionary and not found in MS-ASL fallback.

```json
{
  "word": "newword",
  "type": "fingerspell",
  "letters": ["n", "e", "w", "w", "o", "r", "d"],
  "videos": ["/static/gestures/asl/n.mp4", "..."],
  "images": ["/static/gestures/alphabets_images/N.jpg", "..."]
}
```

---

## 5) How Frontend Converts Queue to Actual Playback

In `templates/index.html`, class `VideoQueue` controls playback.

### Playback flow

1. `engine.loadSentence(data.queue)`
   - stores queue
   - resets index/progress
   - creates word pills in top bar

2. `engine.playNext()`
   - reads current queue item
   - highlights active word
   - dispatches to correct handler by `type`

3. Per type:

- `type = word` → `playSource(item)`
  - loads `<video id="gestureVideo">`
  - plays local MP4
  - on end → next item

- `type = youtube` → `playYouTube(item)`
  - uses YouTube IFrame API player
  - starts at `start` time
  - auto-stops at `end` time (timeout based)
  - then moves to next queue item

- `type = fingerspell` → `playFingerspell(item, idx)`
  - plays letter videos one-by-one quickly
  - if letter video missing, tries letter image
  - if image missing, shows text character fallback
  - then proceeds to next letter/word

4. `handleVideoEnd()`
   - marks current word pill as completed
   - increments queue index
   - plays next item

5. `onAllDone()`
   - sets status to complete
   - shows confetti
   - updates final progress

---

## 6) Why User Sees Correct/Incorrect Video Sometimes

The shown output depends on available dataset files:

- If exact phrase/word file exists (`hello.mp4`) → accurate direct sign video
- If missing but in MS-ASL mapping → YouTube clip playback
- If both missing → fingerspelling letters

So quality mainly depends on how many correctly named videos are present in:

- `static/gestures/asl/`
- `static/gestures/isl/`

---

## 7) Additional Features Related to Translation UX

- **Auto-correction:** Backend may correct typos before building queue
- **History:** Last 5 translations saved in browser localStorage
- **Playback controls:** Pause, resume, replay, speed (0.5x to 2x)
- **Language mode:** ASL/ISL toggle changes folder used for lookup
- **Speech input:** Browser speech recognition can fill text input and trigger same flow

---

## 8) Summary (Frontend Message → Video)

When user writes a message in frontend:

1. Frontend sends it to `/process-sentence`
2. Backend cleans text and converts it into a **playable queue**
3. Queue contains `word`, `youtube`, or `fingerspell` items
4. Frontend playback engine renders each item in order
5. User sees final sign output as videos (or letter fallback)

That is the complete message-to-sign-video pipeline for this project.

---

## 9) Simple Explanation (Easy to Understand)

Think of this app like a **translator** between normal text and sign videos.

### In very simple words

1. You type a message in the website (for example: `hello my friend`).
2. Frontend sends your message to Python backend.
3. Backend breaks your message into words and checks:
   - Do we have a direct video for this word?
   - If not, do we have MS-ASL YouTube clip info?
   - If not, show letters one by one (fingerspelling).
4. Backend sends a **queue** back to frontend.
5. Frontend plays each item one by one.
6. You see the sign output as:
   - full word video, or
   - YouTube clip, or
   - letter-by-letter signs.

### Real example

If user types: `thanks brother`

- `thanks` is normalized to `thank you` (synonym rule)
- app checks if `thank you.mp4` exists in current language folder
- if yes, it plays that video
- then checks `brother.mp4`
- if missing, it tries MS-ASL fallback
- if still missing, it shows `b`, `r`, `o`, `t`, `h`, `e`, `r` using letter signs

### Why this is useful

- Even if full-word videos are missing, output still works.
- Users still get understandable sign output using fallback logic.
- Better dataset = better full-word video accuracy.

### One-line summary

**Typed message → backend converts to playable sign queue → frontend plays videos/fallbacks in order.**
