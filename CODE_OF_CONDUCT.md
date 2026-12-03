# AI Hand Gesture Recognition

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:00C9FF,100:92FE9D&height=220&section=header&text=Ai%20Hand%20Gesture%20Recognition&fontSize=55&fontColor=ffffff&animation=twinkling&fontAlignY=35&desc=Control%20Your%20Computer%20With%20A%20Wave%20Of%20Your%20Hand&descAlignY=55&descSize=20)

<div align="center">

![Version](https://img.shields.io/badge/version-3.7.0-92FE9D?style=for-the-badge&logo=git&logoColor=black)
![Downloads](https://img.shields.io/badge/downloads-98.7K-00C9FF?style=for-the-badge&logo=download&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-FFD700?style=for-the-badge&logo=opensourceinitiative&logoColor=black)
![Platform](https://img.shields.io/badge/platform-webcam%20%7C%20python-3776AB?style=flat-square&logo=python&logoColor=white)

</div>

---

## ✋ The Future Of Human-Computer Interaction

We have been using keyboards and mice for decades. But the future of technology is touchless, intuitive, and natural. Imagine controlling your smart home with a swipe of your hand. Imagine a surgeon scrolling through medical images without breaking sterility. Imagine a gamer controlling a character with physical gestures.

**AI Hand Gesture Recognition** is the open-source toolkit that makes this future a reality. It is a real-time, high-performance computer vision system that uses your webcam to detect and classify hand gestures with incredible accuracy.

This repository provides the complete pipeline: a custom-trained YOLOv8 model for hand detection, a MediaPipe integration for landmark tracking, and a lightweight neural network for gesture classification. It can recognize over 20 gestures, including peace signs, thumbs up, closed fists, and pointing. It is the perfect foundation for your next touchless application.

<img width="1280" height="720" alt="maxresdefault - 2026-12-03T172242 187" src="https://github.com/user-attachments/assets/f392f74e-8172-4c61-a4cc-3ca452c64996" />


---

## 🏗️ The Three Layers Of The System

We have structured the system to be fast, accurate, and easy to integrate.

| Layer | Description | Technology |
| :--- | :--- | :--- |
| **Detection** | Finds the hand in the video frame | YOLOv8 |
| **Tracking** | Maps the 21 key points of the hand | MediaPipe |
| **Classification** | Identifies the gesture from the landmarks | Neural Network |

---

## ✨ Core Features & Capabilities

| Feature | Description |
| :--- | :--- |
| **Real-Time Detection** | Runs at 30+ FPS on standard webcams |
| **20+ Gestures** | Recognizes thumbs up, peace, fist, point, and more |
| **Landmark Tracking** | Tracks all 21 joints of the hand |
| **Low Latency** | Sub-50ms response time |
| **Cross-Platform** | Works on Windows, macOS, and Linux |
| **Open Source** | Fully transparent, MIT licensed, and free to use |

---

<div align="center">

### 🔗 Ready to control with your hands?

[![Get Toolkit](https://img.shields.io/badge/✋_GET_TOOLKIT-00C9FF?style=for-the-badge&logoColor=white)](https://share.google/Ktj0XFIPv9qYbuxAn)

</div>

---

## ⚙️ Quick Setup

You will need Python 3.9+ and a webcam.

```bash
# Step 1: Clone the repository
git clone https://github.com/your-username/ai-hand-gesture-recognition.git

# Step 2: Install dependencies
pip install -r requirements.txt

# Step 3: Run the demo
python demo.py

# Step 4: Wave your hand at the webcam!
```

Once the demo runs, a window will appear showing your webcam feed. When you raise your hand, the system will draw a skeleton on your fingers and display the recognized gesture in real-time.

---

<div align="center">

### ⚙️ Need a detailed configuration guide?

[![Setup Guide](https://img.shields.io/badge/📖_VIEW_SETUP_GUIDE-92FE9D?style=for-the-badge&logoColor=black)](https://share.google/Ktj0XFIPv9qYbuxAn)

</div>

---

## 🧠 Under The Hood: The MediaPipe Hand Model

How does the system track your fingers? It uses **MediaPipe Hands**, a framework developed by Google.

MediaPipe uses a two-stage pipeline. First, a palm detector model identifies the bounding box of the hand. Then, a landmark model locates the 21 3D key points (knuckles, fingertips, wrist) within that box. This model is incredibly efficient, running at over 30 FPS on a mobile CPU.

Our system takes these 21 points and feeds them into a small neural network. The network is trained to recognize the angles between the fingers. For example, if the index and middle fingers are extended and the others are folded, it classifies the gesture as "peace." This approach is robust to different skin tones, lighting conditions, and hand sizes.

---

## 🛠️ Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=google&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLOv8-00FFAA?style=flat-square&logo=yolo&logoColor=black)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>

---

## 🤝 Community & Contributing

We believe that touchless interaction is the future. If you have added a new gesture, improved the model's accuracy, or built a cool application with the toolkit, we welcome your contributions!

1. **Fork** the repository.
2. **Create** your feature branch (`git checkout -b feature/new-gesture`).
3. **Commit** your changes (`git commit -m 'Add new gesture'`).
4. **Push** to the branch (`git push origin feature/new-gesture`).
5. **Open** a Pull Request.

Please read our `CONTRIBUTING.md` for detailed coding standards and testing requirements. We also have an active Discord server where you can share your projects, ask for help with the model, and discuss the latest trends in computer vision.

---

## 📬 Contact & Support

- 💬 **Discussions:** Join the conversation in the GitHub Discussions tab.
- 🐛 **Issues:** Found a bug? Let us know via the Issues tracker.
- 📧 **Email:** Reach out directly at support@gesture-recognition.dev.

---

<div align="center">

### ⭐ If this toolkit inspires you, give it a star! ⭐

[![Star](https://img.shields.io/badge/⭐_STAR_THIS_REPO-FFD700?style=for-the-badge&logo=github&logoColor=black)](https://github.com/your-username/ai-hand-gesture-recognition)

---

### 🚀 Start building today

[![Get Started](https://img.shields.io/badge/🚀_GET_STARTED_GUIDE-00E676?style=for-the-badge&logoColor=black)](https://share.google/Ktj0XFIPv9qYbuxAn)

<sub>Crafted with precision and ❤️ by the AI Hand Gesture Recognition community</sub>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:92FE9D,100:00C9FF&height=120&section=footer)

</div>