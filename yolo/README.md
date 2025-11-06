# YOLO Module

This directory contains the necessary scripts and configurations to train a custom YOLO (You Only Look Once) object detection model.

## Directory Structure

- `data/`: Contains dataset configuration files (e.g., `data.yaml`).
- `models/`: Stores model configuration files (e.g., `yolov5s.yaml`).
- `weights/`: Pre-trained weights for transfer learning.
- `train.py`: Script for training the YOLO model.
- `detect.py`: Script for running inference with a trained YOLO model.
- `utils/`: Utility scripts for data preparation, visualization, etc.

## Setup

1.  **Clone YOLOv5 Repository (or similar):**
    If you're using YOLOv5, you'll typically clone the official repository into this directory or integrate its components.
    ```bash
    git clone https://github.com/ultralytics/yolov5.git yolo_repo
    cd yolo_repo
    pip install -r requirements.txt
    ```
    *Note: Adjust this step based on the specific YOLO version you plan to use.*

2.  **Dataset Preparation:**
    Prepare your custom dataset in a format compatible with YOLO. This usually involves creating image files and corresponding `.txt` annotation files for each image.

3.  **Configuration:**
    -   Update `data/data.yaml` with paths to your training and validation images/labels, and define your class names.
    -   Select or modify a model configuration file in `models/` based on your requirements (e.g., `yolov5s.yaml` for a small model).

## Training

To train a new model, use the `train.py` script. An example command:

```bash
python train.py --img 640 --batch 16 --epochs 100 --data data/data.yaml --cfg models/yolov5s.yaml --weights weights/yolov5s.pt --name custom_yolo_model
```

Adjust parameters like `--img` (image size), `--batch` (batch size), `--epochs`, `--data` (data configuration), `--cfg` (model configuration), and `--weights` (initial weights) as needed.

## Inference

To use a trained model for object detection on new images or videos, use the `detect.py` script:

```bash
python detect.py --weights runs/train/custom_yolo_model/weights/best.pt --source path/to/your/images_or_videos/ --conf 0.25 --imgsz 640
```

Replace `runs/train/custom_yolo_model/weights/best.pt` with the path to your trained model weights and `--source` with the path to your input data.

## Further Customization

For more advanced configurations, refer to the official YOLO documentation (e.g., [YOLOv5 GitHub](https://github.com/ultralytics/yolov5)).