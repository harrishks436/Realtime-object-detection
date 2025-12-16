# Real-Time Object Detection Web Application (Flask + YOLOv8)

This repository contains a complete real-time and offline object detection web application built using **Flask**, **YOLOv8**, and **OpenCV**.  
It supports:

- Real-time webcam-based object detection  
- Image upload and detection  
- Video upload and detection with annotated video output  
- Result storage, timestamping, and retrieval  
- A clean modular Flask architecture  

---

## Features

### 1. Real-Time Object Detection
- Streams video frames from the webcam.
- Runs YOLOv8 inference on each frame.
- Returns annotated frames in MJPEG format over `/video_feed`.

### 2. Image Upload Detection
- Upload JPG, JPEG, PNG.
- YOLO model processes the image.
- A new annotated version is saved with a timestamped filename.

### 3. Video Upload Detection
- Upload MP4 or AVI.
- Every frame is processed and annotated.
- Produces a downloadable output video file.
- Object count and class names returned as JSON.

### 4. Dashboard
- Lists processed files.
- Shows original filename, result filename, and timestamps.

### 5. API Endpoints
| Endpoint | Method | Description |
|---------|--------|-------------|
| `/` | GET | Dashboard |
| `/upload` | GET | Image/Video upload UI |
| `/detect_objects` | POST | Detects objects in uploaded files |
| `/realtime` | GET | Webcam detection page |
| `/video_feed` | GET | MJPEG real-time streaming |
| `/start_camera` | GET | Activates webcam |
| `/stop_camera` | GET | Deactivates webcam |
| `/results/<filename>` | GET | Serve processed files |

---

## Installation

### 1. Clone the Repository
```bash
git clone https://github.com/harrishks436/Realtime-object-detection
.git
cd Realtime-object-detection

