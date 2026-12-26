# Social Distance Violation Detection System (YOLOv3 + OpenCV)

Real-time crowd proximity monitoring system combining **YOLOv3** person detection, **Haar Cascade** face detection, and pairwise Euclidean distance alerts.

![Sample Output](./yolo_project.png)

## Project Structure
```
Social-Distance-Violation_System/
├── YOLO_face_people.py     # YOLOv3 person + Haar face detection pipeline
├── working_facerecord.py   # NMS-filtered person detection & distance violation alerts
├── yolo_project.png        # Sample detection output
└── LICENSE                 # MIT License
```

## Tech Stack
Python · OpenCV DNN (YOLOv3) · SciPy · NumPy · `imutils`

## Installation & Usage
```bash
git clone https://github.com/Abdul-Insighht/Social-Distance-Violation_System.git
cd Social-Distance-Violation_System
pip install opencv-python numpy scipy imutils
python working_facerecord.py
```

## Author
**Hafiz Abdul Rehman** — [GitHub](https://github.com/Abdul-Insighht) · [LinkedIn](https://www.linkedin.com/in/hafiz-abdul-rehman-9990ab329/)

## License
Licensed under the **MIT License** ([`LICENSE`](./LICENSE)).
