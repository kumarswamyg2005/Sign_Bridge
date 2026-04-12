# SignBridge Code Explanation

This file explains the code implementation of the project in a practical way.

---

## 1) Backend Code (`app.py`)

`app.py` is the main Flask server. It handles page loading, API endpoints, sentence processing, and fallback logic.

### 1.1 Imports and setup

- `Flask`, `request`, `jsonify`, `render_template` → web server + API handling
- `flask_cors.CORS` → allow frontend requests
- `speech_recognition` → optional speech-to-text API endpoint
- `autocorrect.Speller` → auto-correction of text
- `os`, `json` → filesystem + JSON data loading

Important globals:

- `GESTURES_DIR` → `static/gestures`
- `spell = Speller(lang='en')`
- `msasl_db` → dictionary loaded from `MS-ASL/MSASL_train.json`

### 1.2 MS-ASL preload logic

At startup, app reads `MSASL_train.json` and builds `msasl_db` mapping:

- key = `clean_text` (word)
- value = full entry (URL, start/end times, etc.)

This is used when local gesture video does not exist.

### 1.3 Routes in `app.py`

#### `/` (GET)

Function: `index()`

- returns `templates/index.html`

#### `/speech-to-text` (POST)

Function: `speech_to_text()`

- expects uploaded audio file under `audio`
- uses `speech_recognition.Recognizer()` and Google recognizer
- returns recognized text in lowercase
- handles recognition/service errors

#### `/get-word-list` (GET)

Function: `get_word_list()`

- scans `static/gestures/asl/*.mp4`
- returns available words

#### `/gestures/<language>/<word>` (GET)

Function: `get_gesture(language, word)`

- checks if direct word video exists
- if yes: returns `type = word`
- if no: returns `type = fingerspell` with letter video paths

#### `/process-sentence` (POST) **(Most important route)**

Function: `process_sentence()`

Input JSON:

```json
{
  "sentence": "user text",
  "language": "asl" | "isl"
}
```

Processing steps:

1. Convert to lowercase
2. Expand contractions (`don't` → `do not`)
3. Apply auto-correct (`spell(...)`)
4. Remove punctuation
5. Apply synonym normalization (`thanks` → `thank you`, etc.)
6. Run greedy longest-phrase matching over sentence

For each phrase/word, matching order is:

1. local video file exists? → queue item `word`
2. exists in `msasl_db`? → queue item `youtube`
3. otherwise → queue item `fingerspell`

Returns:

```json
{
  "queue": [...],
  "corrected_sentence": "..."
}
```

#### `/easter-egg` (GET)

Function: `easter_egg()`

- imports `antigravity`
- returns success message

---

## 2) Frontend Code (`templates/index.html`)

This file has:

1. HTML layout
2. CSS styling and animations
3. JavaScript logic (main app behavior)

### 2.1 Main UI sections

- Header (title, language toggle, theme toggle)
- Word highlight bar (shows progress per word)
- Video player area
- Input panel (textarea + mic + sign button)
- Playback controls (pause/resume/replay/speed)
- Camera section (MediaPipe beta feature)
- Translation history section

### 2.2 Key JavaScript parts

#### `currentLang` + language toggle

- tracks current language (`asl` or `isl`)
- affects backend request and file lookup path

#### `updateStatus(msg)`

- updates animated status text under player

#### YouTube setup

- loads YouTube IFrame API
- creates `ytPlayer`
- reacts to play/end/error states

#### `class VideoQueue` **(Main playback engine)**

This class controls all playback operations.

Important properties:

- `queue` → items from backend
- `currentIndex` → current item being played
- `isPaused` → playback pause state
- `speed` → playback speed

Important methods:

- `loadSentence(queueData)`
  - loads queue
  - resets progress
  - creates word pills in top bar

- `playNext()`
  - gets current item and routes by type:
    - `word` → `playSource(item)`
    - `youtube` → `playYouTube(item)`
    - `fingerspell` → `playFingerspell(item, idx)`

- `playSource(item)`
  - plays local mp4 in `<video>`
  - on error, uses fallback fingerspelling

- `playYouTube(item)`
  - loads YouTube video by ID
  - starts from `start`
  - ends near `end` using timer

- `playFingerspell(item, idx)`
  - plays letter videos one by one
  - fallback order per letter: video → image → text

- `handleVideoEnd()`
  - marks current pill completed
  - increments index
  - calls `playNext()`

- `pause()`, `resume()`, `replay()`, `changeSpeed()`

- `onAllDone()`
  - final UI updates + confetti

#### `processAndPlay(text)`

This function starts translation after user action:

1. validate input
2. check easter egg
3. call `POST /process-sentence`
4. receive `queue` + optional `corrected_sentence`
5. call:
   - `engine.loadSentence(data.queue)`
   - `engine.playNext()`

#### History functions

- `saveHistory(text)` → store recent entries in localStorage
- `renderHistory()` → render previous requests in UI
- `playHistoryItem(text)` → replay old sentence

---

## 3) Camera / Hand Tracking Code (Beta)

In same frontend file:

- uses MediaPipe Hands (`hands.js`)
- `startWebcam()` starts camera and model
- `onResults(results)` draws landmarks and applies heuristic logic
- detects rough sign patterns for some letters/hand shapes
- optional recording builds a transcript string

This part is heuristic and approximate, not a trained full sign-recognition model.

---

## 4) Dataset Utility Scripts

### `setup_dataset.py`

Purpose:

- create placeholder videos so app can run even without real datasets

How it works:

- function `create_placeholder_video(...)` uses OpenCV to generate black video with centered text
- creates files for common words + `a-z` in:
  - `static/gestures/asl/`
  - `static/gestures/isl/`

### `organize_dataset.py`

Purpose:

- move/copy actual WLASL clips into app folder with word names

How it works:

- reads `archive/WLASL_v0.3.json`
- for each gloss, finds first available matching video in `archive/videos/`
- copies to `static/gestures/asl/<word>.mp4`

---

## 5) End-to-End Code Path (Quick Revision)

1. User clicks **Sign It**
2. `processAndPlay()` sends API request
3. Backend `process_sentence()` builds queue
4. Frontend `VideoQueue` plays queue item-by-item
5. UI shows active word, progress, and completion

---

## 6) Key Point for Developers

The **core logic** of this project is not in one place only; it is split into two main engines:

- **Backend engine:** sentence normalization + lookup + queue generation
- **Frontend engine:** queue playback + media fallback + UI state updates

If you understand these two engines, you understand the whole project.
