# Real-Time Object Detection using YOLOv3  

This project demonstrates real-time object detection using YOLOv3 and OpenCV. It can detect 80+ objects like people, cars, animals, and more from webcam feed.  

---

## Features  
- Detects multiple objects in real-time  
- Uses YOLOv3 pre-trained weights (COCO dataset)  
- Implemented with Python and OpenCV  
- Easy to set up and run locally  

---

## Project Structure  
yolo_object_detection.py # Main script
├── yolov3.cfg # YOLOv3 configuration file
├── yolov3.weights # YOLOv3 pre-trained weights
├── coco.names # Class labels
└── README.md # Project documentation


---

## Installation  
1. Clone this repository  
   ```bash
   git clone https://github.com/Vishal-458/yolo-object-detection.git
   cd yolo-object-detection

# Install dependencies

pip install opencv-python

# Run the script:

python yolo_object_detection.py


### Download Pretrained Weights
Download YOLOv3 weights from [here](https://pjreddie.com/media/files/yolov3.weights)  
and place them inside the `data/` folder.

## Run Locally

1. Clone the repo:
   ```bash
   git clone https://github.com/Vishal-458/Real-time-object-detection.git
   cd real-time-object-detection
