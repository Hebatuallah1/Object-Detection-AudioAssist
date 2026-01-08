# Object Detection with Audio Feedback (YOLOv3)

This project implements **real-time object detection** using **YOLOv3** and provides **audio feedback** for detected objects using **Text-to-Speech (pyttsx3)**.  
It is designed to assist visually impaired users or for hands-free object awareness in computer vision applications.

---

## Features

- Real-time object detection using YOLOv3
- Threaded text-to-speech for smooth audio output
- Non-Maximum Suppression (NMS) to avoid duplicate detections
- Webcam input support with configurable resolution
- Lightweight and easy-to-run Python script

---

## Requirements

- Python 3.8 or higher
- OpenCV
- NumPy
- pyttsx3

Install dependencies using:

```bash
pip install -r requirements.txt
```

---

## YOLO Setup

1. Download the following YOLOv3 files:

- [`yolov3.cfg`](https://pjreddie.com/media/files/yolov3.cfg)
- [`yolov3.weights`](https://pjreddie.com/media/files/yolov3.weights)
- [`coco.names`](https://github.com/pjreddie/darknet/blob/master/data/coco.names)

2. Place them in a folder, for example:

```
Object-Detection-Audio-Assist/yolo/
```

3. Update the file paths in `object_detection_tts.py` if needed:

```python
YOLO_CFG     = "yolo/yolov3.cfg"
YOLO_WEIGHTS = "yolo/yolov3.weights"
YOLO_NAMES   = "yolo/coco.names"
```

---

## Usage

Run the script:

```bash
python object_detection_tts.py
```

- Press **Q** to quit the application.  
- Newly detected objects will be announced through the system audio.

---

## Notes

- This project is designed to run on **local machines** (Windows, Linux).  
- It may not work on cloud platforms like Google Colab due to audio driver requirements.  
- Ensure your webcam and audio output are working properly.

---

## Author

**Heba Abdeltallah**  
AI & Computer Vision Engineer  
[LinkedIn](https://www.linkedin.com/in/hebatuallah-abdelhamed-2860b625a)

