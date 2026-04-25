# 🎮 Hand Gesture Controlled Gaming (OpenCV)

A real-time computer vision project that allows you to control games using hand gestures through a webcam.

This project uses **OpenCV + HSV-based hand detection** to map hand movements to keyboard inputs (W, A, S, D), enabling gesture-based control in games like **Watch Dogs 2**.

---

## 🚀 Features

* ✋ Real-time hand detection using webcam
* 🎯 HSV-based skin segmentation
* 🎮 Control game movement using gestures
* ⬆️ Forward / ⬇️ Reverse using palm distance
* ⬅️➡️ Steering using hand tilt (slope)
* ⚡ Smooth and responsive controls
* 🧠 Lightweight (no heavy ML model required)

---

## 🕹️ Controls

| Hand Position | Action |
| ------------- | ------ |
| Straight      | W      |
| Tilt left     | W + A  |
| Tilt right    | W + D  |
| Slight down   | S      |


---

## 🧰 Tech Stack

* Python
* OpenCV
* NumPy
* Imutils
* Scikit-learn (distance calculation)
* ctypes (keyboard input simulation)

---

## 📂 Project Structure

```
project-folder/
│
├── final.py        # Main script (gesture detection)
├── control.py      # Logic for mapping gestures to keys
├── directkeys.py   # Keyboard input simulation
├── README.md
```

---

## ⚙️ Installation

### 1. Clone the repository

```
git clone https://github.com/yourusername/hand-gesture-game-control.git
cd hand-gesture-game-control
```

---

### 2. Install dependencies

```
pip install opencv-python numpy imutils scikit-learn
```

---

## ▶️ How to Run

```
python final.py
```

---

## 🎯 Setup Instructions

1. Adjust HSV sliders until:

   * Hand appears **white**
   * Background is **black**
2. Keep your hand inside the green box (ROI)
3. Ensure proper lighting (avoid bright background)
4. Click inside the game window before using gestures

---

## ⚠️ Notes

* Works best in **consistent lighting conditions**
* Some games may require **running as administrator**
* Uses **SendInput**, so certain games may block input

---

## 📸 Demo

(Add your screenshots here)

---

## 🔮 Future Improvements

* MediaPipe-based hand tracking (more accuracy)
* Auto skin detection (remove HSV sliders)
* Gesture recognition using deep learning
* Multi-hand support
* Custom gesture mapping

---

## 🙌 Author

**Mithun M**
B.Tech Electronics & Computer Engineering
Interested in Computer Vision & Game Development

---

## ⭐ If you like this project

Give it a star on GitHub ⭐
