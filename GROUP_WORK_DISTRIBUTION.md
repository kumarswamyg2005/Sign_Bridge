# SignBridge – 3 Member Group Work Distribution

## Team Members

1. **Kumar** (Team Lead)
2. **Peter**
3. **Kranthi**

---

## Role Allocation (Who does what)

## 1) Kumar – Backend & Core Translation Logic

**Primary ownership:** `app.py` and API behavior

### Responsibilities

- Build and maintain Flask backend routes
- Implement sentence processing pipeline:
  - lowercase + contraction expansion
  - typo correction
  - synonym normalization
  - queue generation logic
- Implement fallback order:
  - local word video → MS-ASL YouTube clip → fingerspelling
- Integrate backend with frontend API requests
- Final integration debugging across modules

### Deliverables

- Stable `POST /process-sentence` response
- Clean JSON queue output
- Reliable backend error handling

---

## 2) Peter – Frontend UI/UX & Playback Engine

**Primary ownership:** `templates/index.html` (UI + JavaScript logic)

### Responsibilities

- Design and improve user interface (theme, layout, controls)
- Implement text input and mic input interactions
- Build and maintain `VideoQueue` playback logic
- Implement media rendering for:
  - local mp4 signs
  - YouTube clip playback
  - fingerspelling fallback (video/image/text)
- Add progress tracking, word highlights, history, and playback controls

### Deliverables

- Smooth and responsive UI
- Correct queue playback and transitions
- User-friendly controls and status updates

---

## 3) Kranthi – Dataset, Testing, Validation & Documentation

**Primary ownership:** dataset preparation + project quality checks

### Responsibilities

- Prepare and organize datasets:
  - WLASL / MS-ASL / ISL folders
  - video naming consistency
- Maintain helper scripts:
  - `setup_dataset.py`
  - `organize_dataset.py`
- Validate whether signs are mapped correctly
- Create test cases for known/unknown words and fallback scenarios
- Maintain project documentation and demo readiness

### Deliverables

- Organized `static/gestures` data structure
- Working placeholder dataset setup
- Test notes + documentation files for review/viva

---

## Shared Responsibilities (All 3 members)

- Weekly integration and code review
- End-to-end testing before submission
- Demo preparation and presentation practice
- Bug fixing before final evaluation

---

## Viva / Presentation Split

- **Kumar:** Project objective, architecture, backend logic, API flow
- **Peter:** Frontend flow, UI features, playback engine demo
- **Kranthi:** Dataset pipeline, testing strategy, limitations and future scope

---

## Effort Distribution (Approx.)

- **Kumar:** 35%
- **Peter:** 35%
- **Kranthi:** 30%

(Distribution is balanced, with shared responsibility during integration and final demo.)

---

## One-Line Team Summary

**Kumar handles backend intelligence, Peter handles frontend experience, and Kranthi handles datasets/testing/documentation to deliver SignBridge as a complete Multimedia Systems project.**
