# People Counter Application

A real-time people counter application using YOLOv8 for object detection and tracking.

## Features

- Real-time video feed from webcam
- People detection and tracking using YOLOv8
- Enter/Exit counting with visual indicators
- Modern, responsive UI
- FPS monitoring
- Start/Stop controls

## Setup

### Backend Setup

1. Install Python dependencies:
```bash
pip install -r requirements.txt
```

2. Make sure `yolov8n.pt` is in the `Backend` folder (it will be downloaded automatically on first run if not present)

3. Start the Flask server:
```bash
cd Backend
python app.py
```

The backend will run on `http://localhost:5000`

### Frontend Setup

1. Install Node.js dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

The frontend will run on `http://localhost:3000`

## Usage

1. Start both backend and frontend servers
2. Open your browser and navigate to `http://localhost:3000`
3. Click "Start" to begin camera feed and detection
4. People crossing the detection line will be counted
5. Use "Reset" to reset the counters
6. Click "Stop" to stop the camera feed

## Project Structure

```
.
├── Backend/
│   ├── app.py          # Flask API server
│   └── yolov8n.pt      # YOLO model file
├── Frontend/
│   ├── frontend.jsx    # React component
│   └── App.css         # Styles
├── src/
│   └── main.jsx        # React entry point
├── package.json        # Node.js dependencies
├── requirements.txt    # Python dependencies
└── vite.config.js      # Vite configuration
```

## API Endpoints

- `POST /api/start` - Start camera and detection
- `POST /api/stop` - Stop camera
- `GET /api/stats` - Get current statistics (counts, FPS)
- `POST /api/reset` - Reset counters
- `GET /video_feed` - Video stream endpoint








