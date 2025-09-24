👁️ Virtual Eyes Mouse

The Virtual Eyes Mouse is a computer vision–based project that allows users to control the mouse pointer using only their eyes. It uses a webcam to track eye movement and performs actions such as moving the cursor, clicking, and scrolling — providing a hands-free interaction system.

This project is useful for accessibility, gaming, and touchless computing.

🚀 Features

Real-time Eye Tracking – Uses webcam to detect and track eyes.

Mouse Control – Move cursor with eye movement.

Blink Detection – Use blinks for actions:

Single blink → Left click

Double blink → Right click

Hands-Free Scrolling – Look up/down to scroll.

Customizable Controls – Define gestures for specific actions.

🛠️ Tech Stack

Programming Language: Python

Computer Vision: OpenCV, MediaPipe / Dlib

Automation: PyAutoGUI (for controlling mouse & keyboard)

Libraries: Numpy, Imutils

⚙️ Installation
1️⃣ Clone the repository
git clone https://github.com/your-username/virtual-eyes-mouse.git
cd virtual-eyes-mouse

2️⃣ Create virtual environment
python -m venv venv
source venv/bin/activate   # Linux/Mac
venv\Scripts\activate      # Windows

3️⃣ Install dependencies
pip install -r requirements.txt

4️⃣ Run the project
python app.py

📄 requirements.txt
opencv-python==4.10.0.84
mediapipe==0.10.14
pyautogui==0.9.54
numpy==1.26.4
imutils==0.5.4

🏗️ Workflow

Capture Webcam Feed – Reads real-time video using OpenCV.

Detect Face & Eyes – Uses MediaPipe/Dlib for facial landmark detection.

Track Eye Movement – Calculate gaze direction (left, right, up, down).

Control Mouse – Map gaze direction → cursor movement via PyAutoGUI.

Blink Detection – Single/double blinks mapped to mouse clicks.

📝 Future Improvements

Advanced calibration for better accuracy.

Support for head pose estimation.

Integration with voice commands.

Cross-platform mobile/IoT support (Raspberry Pi).

🤝 Contributing

Contributions are welcome! Please fork this repo and submit a pull request.

📜 License

This project is licensed under the MIT License – see the LICENSE
 file for details.

👨‍💻 Author

Najaf Jafri

AI & Data Science Enthusiast

Computer Vision Developer
