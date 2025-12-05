# ai-vision-system
Face Detection • Emotion Recognition • Age &amp; Gender Prediction • Face Recognition • Hands Tracking • Pose Estimation • Heart-Rate (rPPG) Built using OpenCV, MediaPipe, optional TensorFlow models, SciPy, and more.
🚀 Overview
This project is a complete real-time AI vision pipeline that unifies several computer-vision systems into one webcam application.
👇 Included Features
Feature	Description
Face Detection	Haar-cascade + multi-face support
Emotion Recognition	Optional deep-learning model (emotion_model.h5) + heuristic fallback
Age & Gender Prediction	Optional CNN models (age_model.h5, gender_model.h5) + heuristic fallback
Face Recognition	Loads known faces from /known_faces/ if face_recognition library is installed
Hand Tracking	MediaPipe Hands (optional)
Pose Detection	MediaPipe Pose
Face Mesh	MediaPipe Face Mesh (optional)
Head Pose Estimation	PnP (Euler angles from 2D landmarks)
rPPG Heart-Rate Estimation	Extracts BVP from forehead, FFT-based HR estimation
FPS Counter	Smoothed FPS overlay
Snapshot Capture	Press S to save a frame
Everything runs in real time with fallback logic so the program never crashes when optional modules are missing.
🖼 Demo (Optional)
If you upload a screenshot or short video, I can generate this section for you.
🧠 Architecture
This system is modular and designed to gracefully degrade:
✔ Optional modules (auto-detected)
mediapipe
tensorflow + .h5 models
face_recognition
scipy
If a dependency is missing:
the feature simply disables itself,
a safe fallback is used (e.g., heuristic emotion or gender).
📂 Project Structure
ai-vision-system/
│── main.py                  # Main runtime script
│── emotion_model.h5         # (Optional) CNN model
│── age_model.h5             # (Optional) CNN model
│── gender_model.h5          # (Optional) CNN model
│── known_faces/             # Optional images for recognition
│── README.md
└── requirements.txt         # Dependencies
📦 Installation
1. Clone the repository
git clone https://github.com/rayendevlop/ai-vision-system.git
cd ai-vision-system
2. Install dependencies
Minimum required:
pip install opencv-python numpy
Optional features:
pip install mediapipe
pip install face_recognition
pip install scipy
pip install tensorflow
Or install everything at once:
pip install -r requirements.txt
▶️ Running the Program
python3 main.py
Keyboard Controls
Key	Action
q	Quit
s	Capture & save image
🧠 Technical Breakdown
🔹 Face Detection
Haar Cascades (fast, CPU-friendly)
🔹 Emotion Recognition
If emotion_model.h5 exists → run CNN
Else → heuristic (smile detection + mouth region intensity)
🔹 Age Prediction
Optional .h5 CNN
Fallback → face height ratio vs frame
🔹 Gender Prediction
Optional CNN
Fallback → face aspect ratio (simple heuristic)
🔹 Face Recognition
Place known faces inside:
known_faces/
   ├── rayen.jpg
   ├── mariem.png
   └── ahmed.jpeg
The filename = label (ex: rayen.jpg → "rayen").
🔹 rPPG Heart-Rate
Extracts forehead ROI for each frame
Applies detrending
FFT peak detection in physiological range
Estimates HR 42–210 bpm
🔹 MediaPipe Pipeline
Hands
Pose
Face Mesh
Auto-enabled only if Mediapipe is installed.
🖥 Performance
Device	FPS
MacBook Pro M1	30–60 FPS
Mid-range laptop	20–30 FPS
Older machines	~10–20 FPS
📄 Example Output (Console)
Loaded emotion_model.h5
Loaded known face: rayen
Press 'q' to quit, 's' to save
🔮 Future Features (Planned)
Gesture recognition
Eye-blink detection
Drowsiness detection
Body posture scoring
Full dashboard UI
🧑‍💻 Author
Rayen Gharbi
AI / Computer Vision Developer
📍 Tunisia
📜 License
MIT License – Free for commercial and personal use.
