# 🖐️ Virtual Mouse Demo

A real-time virtual mouse system that allows you to control your computer using hand gestures via webcam.

Built using computer vision and hand tracking, this project replaces traditional mouse input with natural gestures.

## 🚀 Features
Cursor Movement
    Move your index finger to control the mouse pointer.
    Left Click (Pinch)
    Touch your thumb and index finger together to perform a click.
    Scroll Down (Reversed)
    Move two fingers (index + middle) upward to scroll down.
    Scroll Up (Reversed)
    Move three fingers (index + middle + ring) downward to scroll up.
    Smooth Tracking
    Includes motion smoothing for stable and responsive cursor movement.
"How It Works"
* Uses MediaPipe to detect 21 hand landmarks in real time
* Tracks finger positions and gestures
* Maps hand movement to screen coordinates
* Uses gesture logic to trigger mouse actions (move, click, scroll)


## 🛠️ Built With
Python
OpenCV
MediaPipe
PyAutoGUI
NumPy

"Controls Summary"
Gesture	Action
- Index finger	Move cursor
- Thumb + Index	Left click
- Two fingers (move up)	Scroll down
- Three fingers (move down)	Scroll up

Future Improvements
Right-click gesture
Drag and drop
Gesture indicators (UI feedback)
Performance optimization

## 🎥 Demo Video
https://youtu.be/r7lNFKTXe7g