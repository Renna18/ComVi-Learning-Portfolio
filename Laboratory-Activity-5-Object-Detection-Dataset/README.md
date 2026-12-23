# Laboratory Activity 5: Build Your First Object Detection Dataset

## Overview

This laboratory activity focuses on creating an object-detection dataset using Roboflow. It involves collecting images, annotating objects using bounding boxes, reviewing annotations, and exporting the prepared dataset in YOLO format.

The dataset consists of five object classes: bottle, camera, cup, phone, and wire.

## Objectives

- Create an object-detection dataset using Roboflow.
- Collect and upload images for annotation.
- Identify objects using bounding boxes.
- Assign consistent class labels to objects.
- Review and correct automatically generated annotations.
- Export the dataset in YOLO format.
- Understand the structure of an object-detection dataset.

## Dataset Information

| Property | Details |
|---|---|
| Total Images | 54 |
| Number of Classes | 5 |
| Image Dimensions | 512 × 512 |
| Export Format | YOLO |
| Training Set | 38 images |
| Validation Set | 11 images |
| Testing Set | 5 images |
| Data Augmentation | None |

## Object Classes

| Class ID | Object Class |
|---|---|
| 0 | Bottle |
| 1 | Camera |
| 2 | Cup |
| 3 | Phone |
| 4 | Wire |

## Technologies and Tools Used

- Roboflow
- Python
- OpenCV
- YOLO Dataset Format

## Methodology

### 1. Dataset Collection

A total of 54 images containing the five target object classes were collected for the object-detection dataset.

### 2. Image Uploading

The collected images were uploaded to a Roboflow project for annotation and dataset preparation.

### 3. Object Annotation

Roboflow's Auto Label feature was used to generate initial bounding-box annotations for the objects.

### 4. Annotation Review

The generated annotations were manually reviewed. Inaccurate bounding boxes were corrected or removed to improve annotation quality.

### 5. Class Labeling

Each object was assigned to its corresponding class: bottle, camera, cup, phone, or wire.

### 6. Dataset Export

The annotated dataset was exported in YOLO format and organized into training, validation, and testing subsets.

### 7. Annotation Verification

Sample YOLO label files were inspected to verify class IDs and normalized bounding-box coordinates. Python and OpenCV were also used to visualize bounding boxes on sample images.

## Project Folder Structure

The activity files are organized into the following folders:

| Folder | Description |
|---|---|
| `1_IMAGE DATASET` | Contains the original collected images used for the object-detection dataset. |
| `2_ANNOTATED IMAGES` | Contains images with bounding-box annotations and corresponding class labels. |
| `3_YOLO EXPORT` | Contains the exported YOLO dataset, including images, label files, and configuration files. |
| `4_SCREENSHOTS` | Contains screenshots documenting the dataset creation, annotation, and export process. |

## YOLO Annotation Format

Each YOLO annotation is stored in a text file using the following format:

```text
class_id x_center y_center width height
```

The bounding-box coordinates are normalized between 0 and 1 relative to the image dimensions. The class ID corresponds to the object category defined in the dataset configuration file.

## Quality Checking

The dataset was reviewed through the following checks:

- Inspection of sample YOLO label files.
- Verification of class IDs and class names.
- Checking normalized bounding-box coordinates.
- Comparing label entries with annotated objects.
- Visualizing bounding boxes using Python and OpenCV.

## Key Learnings

- Understanding the process of creating an object-detection dataset.
- Applying bounding-box annotations to different object classes.
- Using Roboflow for image annotation and dataset preparation.
- Understanding YOLO annotation format and class IDs.
- Reviewing and validating automatically generated annotations.
- Organizing images and labels into training, validation, and testing sets.

## Conclusion

This activity provided practical experience in building an object-detection dataset using Roboflow. It demonstrated the importance of accurate bounding boxes, consistent class labeling, and annotation verification in preparing datasets for computer vision applications.

**Note:** This activity focuses on dataset preparation and annotation. It does not include training or evaluation results from an object-detection model.

## Author

**Renna M. Israel**

Bachelor of Science in Computer Science  
BSCS 4A
