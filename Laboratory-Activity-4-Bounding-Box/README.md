
# Laboratory Activity 4: Bounding Box Annotation Using Python

## Overview

This laboratory activity demonstrates object annotation using Python and OpenCV. It focuses on identifying an object in an image and drawing a bounding box with a corresponding class label.

For this activity, a car is used as the sample object. A green rectangular bounding box is drawn around the car, with the label "Car" displayed above it.

## Objectives

- Load and display an image using OpenCV.
- Understand image dimensions and object coordinates.
- Identify the location of an object in an image.
- Draw a bounding box around the selected object.
- Add a class label to the annotated image.
- Save and display the resulting annotated image.

## Technologies Used

- Python
- OpenCV
- Matplotlib
- Google Colab
- Jupyter Notebook

## Methodology

### 1. Image Uploading

The sample image was uploaded to Google Colab and loaded using OpenCV.

### 2. Image Resizing

The original image was resized to 800 × 600 pixels to establish a consistent image dimension.

### 3. Color Conversion

The image was converted from BGR to RGB format for proper visualization using Matplotlib.

### 4. Bounding Box Annotation

A rectangular bounding box was drawn around the car using the following coordinates:

- Top-left coordinate: (110, 270)
- Bottom-right coordinate: (695, 490)

The rectangle was displayed using a green outline.

### 5. Object Labeling

The text label "Car" was added above the bounding box to identify the annotated object.

### 6. Output Generation

The annotated image was displayed and saved as `annotated_image.jpg`.

## Annotation Details

| Property | Value |
|---|---|
| Object Class | Car |
| Top-left Coordinate | (110, 270) |
| Bottom-right Coordinate | (695, 490) |
| Bounding Box Color | Green |
| Line Thickness | 3 pixels |
| Output Filename | annotated_image.jpg |

## Project Files

| Filename | Description |
|---|---|
| LA4_Bounding_Box_ISRAEL.ipynb | Jupyter Notebook containing the Python annotation code. |
| annotated_image.jpg | Final annotated image showing the car with its bounding box and label. |

## Key Learnings

- Understanding how bounding boxes represent object locations.
- Learning how image coordinates determine the position of rectangles.
- Applying object labels to annotated images.
- Using OpenCV functions for drawing rectangles and text.
- Understanding the importance of annotation in computer vision and object detection.

## Conclusion

This activity provided practical experience in object annotation using Python and OpenCV. Through drawing bounding boxes and adding class labels, the activity demonstrated a fundamental process used in preparing image datasets for object-detection applications.

## Author

**Renna M. Israel**

Bachelor of Science in Computer Science  
BSCS 4A

