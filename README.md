# Object Detection Project

This project uses SSD MobileNet V3 for object detection.

## Project Structure

- `main.py`: Main script for object detection
- `frozen_inference_graph.pb`: Pre-trained model weights
- `ssd_mobilenet_v3_large_coco_2020_01_14.pbtxt`: Model configuration file
- `coco.names`: COCO dataset class names
- `requirements.txt`: List of required Python packages

## Requirements

- Python 3.x
- Required packages can be installed using:

```bash
pip install -r requirements.txt
```

The main dependencies are:

- OpenCV (opencv-python)
- TensorFlow
- NumPy

## Usage

Run the main script:

```bash
python main.py
```

## Model Information

This project uses SSD MobileNet V3 model trained on COCO dataset for object detection.
