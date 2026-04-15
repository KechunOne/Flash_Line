# Flash Line

**A real-time body-driven glitch visual system built in TouchDesigner**

Kechun Wang | 26/03/2026

---

## Overview

Flash Line is a real-time interactive visual project that uses the human body as a signal source to drive generative glitch imagery. Built in TouchDesigner with MediaPipe integration, it captures facial landmarks and hand movements through a live camera feed, translating body data into continuous visual distortion — tearing, streaking, and layered decay.

---

## How It Works

The system pipeline:

1. **Input** — Live camera feed via MediaPipe, tracking facial keypoints and hand gestures (`hand_tracking2`)
2. **Data Processing** — Body coordinates are filtered and normalized (`select`, `rename`, `constant`)
3. **Visual Generation** — Data drives noise generation, edge detection, blur, and displacement effects (`noise`, `edge`, `blur`, `displace`)
4. **Feedback Loop** — The previous frame is continuously fed back into the system (`feedback`), creating accumulation and residual traces

When the body is present, the image breaks apart. When it leaves, the residual traces slowly fade away.

---

## Built With

- [TouchDesigner](https://derivative.ca/)
- [MediaPipe](https://mediapipe.dev/) — face landmark & hand tracking

---

## Reference

- Ryoji Ikeda — *datamatics* (2006–)

---


