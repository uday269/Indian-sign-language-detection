# Smart Voice

Smart Voice is an Indian Sign Language recognition and voice-to-sign assistance system built with Python, OpenCV, MediaPipe, and Tkinter.

## Features

- Real-time sign detection using webcam input
- Landmark visualization for hand tracking
- Voice recognition to map spoken letters to sign images
- Simple Tkinter GUI with user login and navigation
- Reference sign chart display during prediction

## Project Structure

- `main.py` - GUI entrypoint and application launcher
- `inference_classifier.py` - real-time sign detection using pretrained hand-pose models
- `drawLandmarks.py` - visualize hand landmarks for sample dataset images
- `test.py` - live hand landmark detection preview using webcam
- `Voice_to_sign.py` - speech recognition and reverse sign lookup
- `data/` - dataset images used for landmark visualization and training
- `files/` - application assets and SQLite user database
- `model1.p`, `model2.p` - pretrained classification models

## Dependencies

The project relies on the following Python packages:

- `opencv-python`
- `mediapipe`
- `scikit-learn`
- `Pillow`
- `speechrecognition`
- `imageio`
- `matplotlib`
- `scikit-video`
- `numpy`

Install dependencies with:

```bash
pip install -r requirements.txt
```

> You may also need to install `pyaudio` or an equivalent audio backend for `speech_recognition`.

## Usage

1. Make sure your webcam is available and working.
2. Run the app from the project folder:

```bash
python main.py
```

3. Use the GUI buttons to:

- `Predict Sign` — detect sign gestures from the webcam
- `Show Landmarks` — visualize hand landmarks on sample dataset images
- `Test` — preview live hand landmark detection
- `Sound Recognition` — speak into the microphone and show matching sign images

## Notes

- The app stores user login information in `files/users_info.db`.
- If `model1.p` or `model2.p` are missing, the sign prediction feature will not work.
- The voice recognition feature expects letters as input and displays corresponding sign images from `Reverse sign images/`.

## License

This repository includes a custom license in the `License` file.


# Indian-sign-language-detection
# Indian-sign-language-detection
