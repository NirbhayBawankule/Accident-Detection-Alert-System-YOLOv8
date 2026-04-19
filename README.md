# 🚗 Accident Detection System using YOLOv8

A web-based application that detects road accidents from uploaded video footage using YOLOv8 object detection, IoU-based collision detection, and sends real-time Telegram alerts with captured evidence.

---

## 📌 Features

- 🎥 Upload video through web interface
- 🚘 Detect vehicles (car, bus, truck, motorcycle) using YOLOv8
- ⚡ Frame-by-frame processing with optimized sampling
- 💥 Collision detection using IoU (Intersection over Union)
- 📸 Capture accident frame automatically
- 📩 Send instant alert via Telegram with image
- 📊 Display processing statistics (frames analyzed, time taken)

---

## 🛠️ Tech Stack

- Backend: Flask (Python)
- Computer Vision: OpenCV
- Object Detection: Ultralytics YOLOv8
- Frontend: HTML, CSS, JavaScript (Templates)
- Notification: Telegram Bot API

---

## 📂 Project Structure
├── app.py
├── uploads/ # Uploaded videos
├── frames/ # Extracted frames
├── static/
│ └── detected_frames/ # Accident images
├── templates/
│ ├── index.html
│ └── result.html
├── yolov8n.pt # YOLO model weights
└── README.md



---

## ⚙️ How It Works

1. User uploads a video via web interface
2. Video is processed frame-by-frame
3. Every 5th frame is extracted for efficiency
4. YOLOv8 detects vehicles in each frame
5. Bounding boxes are compared using IoU
6. If IoU > 0.6 → potential collision detected
7. After delay confirmation:
   - Accident frame is saved
   - Telegram alert is sent
8. Results displayed on UI

---

## 🧠 Core Logic

### IoU Calculation
iou = intersection / union


### Accident Detection Rule

- If IoU > 0.6
- Sustained for a few frames → confirmed accident

---

## 🚀 Installation & Setup

### 1. Clone Repository

```bash
git clone https://github.com/your-username/accident-detection.git
cd accident-detection
```

### 2. Create Virtual Environment
python -m venv venv
source venv/bin/activate     # Linux/Mac
venv\Scripts\activate        # Windows


### 3. Install Dependencies
pip install flask opencv-python ultralytics requests


## 🔑 Telegram Bot Setup
Create bot using BotFather
Get:
- Bot Token
- Chat ID
Replace in code:
TOKEN = "YOUR_BOT_TOKEN"
CHAT_ID = "YOUR_CHAT_ID"

⚠️ Never expose your token publicly.


⚠️ Never expose your token publicly.

---

## ▶️ Run the Application
python app.py

Open in browser:  
http://127.0.0.1:5000  

---

## 📊 Sample Output

- Accident detected: Yes / No  
- Frames analyzed: e.g., 120  
- Processing time: e.g., 3.5 seconds  
- Captured accident image displayed  

---

## 📈 Performance Optimizations

- Frame skipping (every 5th frame)  
- Lightweight YOLOv8n model  
- Early stopping after accident detection  
- Folder cleanup before processing  

---

## ⚠️ Limitations

- IoU-based collision detection is approximate  
- May produce false positives in crowded scenes  
- Works best with clear visibility and stable camera  
- Not real-time (batch video processing)  

---

## 🔮 Future Improvements

- Real-time CCTV integration  
- Multi-camera tracking  
- Deep learning-based collision classification  
- Cloud deployment (AWS/GCP)  
- Analytics dashboard  

---

## 📌 API Endpoint

### Upload Video
POST /upload

Response:

```json
{
  "accident": true,
  "image_path": "static/detected_frames/accident.jpg",
  "stats": {
    "frames_analyzed": 100,
    "processing_time": 2.5
  }
}



