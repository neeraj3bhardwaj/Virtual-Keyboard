# 🖐️ AI Virtual Keyboard & Air Mouse

A real-time **AI-powered Virtual Keyboard and Air Mouse** built using **Python**, **OpenCV**, and **MediaPipe**. This project allows users to control the mouse and type on a virtual keyboard using only hand gestures captured through a webcam.

---

# 📌 Features

* 🎥 Real-time hand tracking using MediaPipe
* ⌨️ Virtual keyboard controlled by hand gestures
* 🖱️ Air mouse using finger movement
* 👆 Pinch gesture to perform mouse click
* ✍️ Pinch gesture on virtual keys to type
* 🔤 Space bar support
* 💻 Smooth mouse movement with interpolation
* 🎨 Glassmorphism-inspired keyboard UI

---

# 🛠️ Technologies Used

* Python 3.12
* OpenCV
* MediaPipe
* NumPy
* pynput

---

# 📁 Project Structure

```text
Virtual-Keyboard/
│
├── test.py                 # Main application
├── requirements.txt        # Python dependencies
├── README.md
└── venv/                   # Virtual Environment (optional)
```

---

# 📋 Requirements

* Windows 10/11
* Python 3.12.x
* Webcam
* Internet connection (for installing packages)

---

# ⚙️ Installation Guide

## Step 1: Clone the Repository

```bash
git clone https://github.com/neeraj3bhardwaj/Virtual-Keyboard.git
```

Move into the project directory.

```bash
cd Virtual-Keyboard
```

---

## Step 2: Create a Virtual Environment

Windows

```bash
python -m venv venv
```

---

## Step 3: Activate the Virtual Environment

Command Prompt

```bash
venv\Scripts\activate
```

PowerShell

```powershell
.\venv\Scripts\Activate.ps1
```

---

## Step 4: Upgrade pip

```bash
python -m pip install --upgrade pip
```

---

## Step 5: Install Required Libraries

```bash
pip install opencv-python==4.10.0.84
pip install mediapipe==0.10.21
pip install numpy==1.26.4
pip install pynput
```

Or install everything at once using:

```bash
pip install -r requirements.txt
```

---

# 📄 requirements.txt

Create a file named `requirements.txt` containing:

```text
opencv-python==4.10.0.84
mediapipe==0.10.21
numpy==1.26.4
pynput
```

Install using:

```bash
pip install -r requirements.txt
```

---

# ▶️ Running the Project

Run:

```bash
python test.py
```

If everything is installed correctly, a webcam window named **Virtual Keyboard** will open.

---

# 🖐️ Controls

## Mouse Control

Use your **left hand**.

| Gesture                    | Action            |
| -------------------------- | ----------------- |
| Move index finger          | Move mouse cursor |
| Pinch thumb + index finger | Left mouse click  |

---

## Keyboard Control

Use your **right hand**.

| Gesture                       | Action             |
| ----------------------------- | ------------------ |
| Hover index finger over a key | Select key         |
| Pinch thumb + index finger    | Press selected key |

---

# ⌨️ Keyboard Layout

```text
Q W E R T Y U I O P
A S D F G H J K L ;
Z X C V B N M , . /
        SPACE
```

---

# ⚙️ How It Works

## 1. Webcam Capture

The webcam continuously captures frames using OpenCV.

```python
cap = cv2.VideoCapture(0)
```

---

## 2. Hand Detection

MediaPipe detects and tracks both hands.

```python
hands = mp.solutions.hands.Hands(
    min_detection_confidence=0.8,
    max_num_hands=2
)
```

---

## 3. Landmark Detection

MediaPipe detects 21 landmarks on each hand.

Important landmarks:

* Thumb Tip → 4
* Index Finger Tip → 8

---

## 4. Distance Calculation

The distance between thumb and index finger determines whether the user is pinching.

```python
distance = math.hypot(x2 - x1, y2 - y1)
```

If the distance is less than the threshold, a click or key press is triggered.

---

## 5. Mouse Control

The index finger position is mapped from webcam coordinates to screen coordinates using interpolation.

```python
np.interp()
```

Smoothing is applied for stable cursor movement.

---

## 6. Virtual Keyboard

Every key is represented by a custom `Button` object.

Example:

```python
Button([640,180],"Q")
```

Each button stores:

* Position
* Size
* Text

---

## 7. Hover Detection

The index fingertip position is checked against every key.

If the fingertip lies inside a key rectangle, the key becomes highlighted.

---

## 8. Key Press Detection

When the fingertip is hovering over a key and a pinch gesture is detected:

* The corresponding keyboard key is pressed using `pynput`.
* The key is visually highlighted.

---

## 9. Mouse Click Detection

To avoid accidental clicks:

* Pinch must remain for multiple frames.
* A cooldown timer prevents repeated clicks.

---

## 10. UI Rendering

The interface includes:

* Transparent glass background
* Highlighted keys
* Pointer visualization
* Hand landmarks
* Mouse click animation

---

# 📚 Dependencies

| Library   | Purpose                    |
| --------- | -------------------------- |
| OpenCV    | Webcam and drawing         |
| MediaPipe | Hand tracking              |
| NumPy     | Numerical operations       |
| pynput    | Keyboard and mouse control |

---

# 🐞 Common Errors

## MediaPipe Error

```
AttributeError:
module 'mediapipe' has no attribute 'solutions'
```

**Solution**

Use:

* Python 3.12
* MediaPipe 0.10.21

---

## NumPy Conflict

```
opencv requires numpy>=2
```

Install compatible versions:

```bash
pip uninstall numpy opencv-python
pip install numpy==1.26.4
pip install opencv-python==4.10.0.84
```

---

## Camera Not Opening

Replace

```python
cv2.VideoCapture(1)
```

with

```python
cv2.VideoCapture(0)
```

---

## Black Window Closes Immediately

Run the program from the terminal instead of double-clicking the file to see the full error traceback.

---

# 🚀 Future Improvements

* Backspace key
* Enter key
* Shift/Caps Lock
* Number row
* Emoji keyboard
* Right-click gesture
* Scroll gesture
* Gesture customization
* Dark/Light themes
* Adjustable keyboard position
* Multi-language keyboard support

---

# 📷 Demo

Add screenshots or a GIF of the application here after recording the project.

Example:

```
images/demo.gif
```

---

# 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to GitHub
5. Open a Pull Request

---

# 📄 License

This project is licensed under the MIT License.

---

# 👨‍💻 Author

**Neeraj Bhardwaj**

* Full Stack Developer
* Python Developer
* MERN Stack Enthusiast
* AI & Computer Vision Learner

If you found this project useful, consider giving it a ⭐ on GitHub.