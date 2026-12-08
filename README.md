# Hard Hat Detection Using YOLO11

## Project Overview
This project focuses on detecting hard hats and people in images and videos using the YOLO11 object detection model.

The goal is to identify:
- **Head**
- **Helmet**
- **Person**

The model was trained and evaluated using a Roboflow dataset, and tested on both images and video footage.

## Technologies Used
- Python
- YOLO11 (Ultralytics)
- Roboflow
- OpenCV
- Matplotlib
- Kaggle Notebooks
- PyYAML

## Dataset
The dataset was downloaded from Roboflow:

- **Project:** Hard Hat Workers
- **Version:** 10
- **Format:** YOLOv11
- **Classes:** `head`, `helmet`, `person`

### Dataset Split

| Split | Number of Images |
|---|---:|
| Training | 4,916 |
| Validation | 1,413 |
| Testing | 706 |
| **Total** | **7,035** |

## Project Structure

The project is organized into two main notebooks:

### 1. `01_Download_Prepare_Dataset`
- Download the dataset from Roboflow.
- Inspect the dataset structure.
- Explore class distribution.
- Analyze bounding box dimensions.
- Visualize sample images and annotations.

### 2. `02_Train_Evaluate_Test`
- Load the YOLO11n pretrained model.
- Prepare dataset configuration.
- Train the model.
- Evaluate performance on the test set.
- Test predictions on images.
- Run object detection on video footage.

## Model Training

The model used in this project is **YOLO11n**.

Training configuration:
- Model: `yolo11n.pt`
- Epochs: 30
- Image Size: 640 × 640
- Batch Size: 8
- Device: GPU (Tesla T4)
- Early Stopping Patience: 10

## Evaluation Results

The model was evaluated on the **test set**, which contains 706 images.

| Metric | Result |
|---|---:|
| Precision | 96.44% |
| Recall | 62.99% |
| mAP@50 | 65.77% |
| mAP@50-95 | 46.13% |

### Per-Class Performance

| Class | Precision | Recall | mAP@50 |
|---|---:|---:|---:|
| Head | 94.3% | 94.3% | 96.1% |
| Helmet | 95.0% | 94.7% | 97.8% |
| Person | 100%* | 0% | 3.43% |

*The person class had no successful detections in the test evaluation, so its precision value should not be interpreted as perfect performance.*

## Results and Observations

- The model achieved strong detection performance for the `head` and `helmet` classes.
- The `person` class showed very poor performance.
- The test set contains only 64 person instances, compared with 1,915 helmet instances.
- Class imbalance may be one factor contributing to the poor performance of the person class.
- Additional training data and class balancing may improve the results.

## Video Detection

The trained model was also tested on a video containing 448 frames.

The model generated an output video with object detection predictions.

## How to Run

1. Open the notebooks using Kaggle.
2. Add the required dataset as input.
3. Add your Roboflow API key to Kaggle Secrets using the name `ROBOFLOW_API_KEY`.
4. Enable notebook access to the secret.
5. Run `01_Download_Prepare_Dataset`.
6. Run `02_Train_Evaluate_Test` to train and evaluate the model.
7. Provide an image or video path to test predictions.

## Future Improvements

- Increase the number of training samples for the `person` class.
- Apply class balancing techniques.
- Experiment with different YOLO model sizes.
- Tune training hyperparameters.
- Improve detection performance across all classes.

## Conclusion

This project demonstrates the use of YOLO11 for hard hat detection in images and videos. The model achieved good results for head and helmet detection, while person detection requires further improvement.

---
