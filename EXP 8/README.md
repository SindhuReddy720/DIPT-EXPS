# Image Segmentation Using Thresholding Techniques in OpenCV

## Aim

To segment an image using Global Thresholding, Adaptive Thresholding, and Otsu's Thresholding techniques using Python and OpenCV.

The program performs the following operations:

- Global Thresholding
- Adaptive Thresholding
- Otsu's Thresholding

## Software Used

- Anaconda – Python 3.7
- Jupyter Notebook / VS Code
- OpenCV (cv2)
- NumPy
- Matplotlib

## Algorithm

### Step 1:

Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:

Load the input image using OpenCV.

### Step 3:

Convert the input image into grayscale format.

### Step 4: Global Thresholding

- Select a fixed threshold value.
- Apply thresholding to separate foreground and background pixels.
- Display the thresholded image.

### Step 5: Adaptive Thresholding

- Compute threshold values for small regions of the image.
- Apply Adaptive Mean Thresholding.
- Apply Adaptive Gaussian Thresholding.
- Display the segmented images.

### Step 6: Otsu's Thresholding

- Automatically determine the optimal threshold value.
- Apply Otsu's thresholding technique.
- Display the segmented image.

### Step 7:

Compare the results obtained from Global, Adaptive, and Otsu's thresholding methods.

## Program
```

import cv2
import numpy as np
import matplotlib.pyplot as plt

# Load input image
img = cv2.imread('cat.img')

# Convert image into grayscale
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

# 1. Global Thresholding
ret, global_thresh = cv2.threshold(
    gray, 127, 255, cv2.THRESH_BINARY
)

# 2. Adaptive Mean Thresholding
adaptive_mean = cv2.adaptiveThreshold(
    gray, 255, cv2.ADAPTIVE_THRESH_MEAN_C,
    cv2.THRESH_BINARY, 11, 2
)

# 3. Adaptive Gaussian Thresholding
adaptive_gaussian = cv2.adaptiveThreshold(
    gray, 255, cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
    cv2.THRESH_BINARY, 11, 2
)

# 4. Otsu's Thresholding
ret2, otsu_thresh = cv2.threshold(
    gray, 0, 255,
    cv2.THRESH_BINARY + cv2.THRESH_OTSU
)

# Display all images
titles = [
    'Original Grayscale Image',
    'Global Thresholding',
    'Adaptive Mean Thresholding',
    'Adaptive Gaussian Thresholding',
    "Otsu's Thresholding"
]

images = [
    gray,
    global_thresh,
    adaptive_mean,
    adaptive_gaussian,
    otsu_thresh
]

plt.figure(figsize=(12, 8))

for i in range(5):
    plt.subplot(2, 3, i + 1)
    plt.imshow(images[i], cmap='gray')
    plt.title(titles[i])
    plt.axis('off')

plt.tight_layout()
plt.show()

print("Global Threshold Value:", ret)
print("Otsu Threshold Value:", ret2)
```

## Developed By

**Name:** Pelleti Sindhu Sri

**Register No:** 212224240113

## Output

### Original Grayscale Image

- The grayscale version of the input image is displayed.
- Serves as the input for thresholding operations.

<img width="285" height="492" alt="image" src="https://github.com/user-attachments/assets/991f996c-2cd8-4cd0-a671-f42709d6cadc" />

### Global Thresholding

- Original image is displayed.
- Thresholded image is displayed.
- A fixed threshold value is used for segmentation.
- Pixels are classified as foreground or background.

<img width="300" height="495" alt="image" src="https://github.com/user-attachments/assets/794b6a97-9be5-4e85-a8bc-a9735f4da582" />


### Adaptive Thresholding

- Original image is displayed.
- Adaptive Mean Thresholded image is displayed.
- Adaptive Gaussian Thresholded image is displayed.
- Threshold values vary across different regions of the image.
- Suitable for images with uneven illumination.

<img width="320" height="505" alt="image" src="https://github.com/user-attachments/assets/9c705ade-b18a-419e-a214-97e8c4c62364" />

<img width="377" height="495" alt="image" src="https://github.com/user-attachments/assets/2d87146f-0885-4781-b2a2-1d02737d88ab" />

### Otsu's Thresholding

- Original image is displayed.
- Otsu segmented image is displayed.
- Optimal threshold value is calculated automatically.
- Produces improved segmentation for bimodal histograms.

<img width="320" height="502" alt="image" src="https://github.com/user-attachments/assets/4d586f01-2f64-44dc-85cf-4b41e675a2cb" />

<img width="295" height="66" alt="image" src="https://github.com/user-attachments/assets/edfdcd87-1b1a-4711-abbd-19d0e18d1ad2" />

## Result

Thus, image segmentation is successfully performed using **Global Thresholding, Adaptive Thresholding, and Otsu's Thresholding** techniques in OpenCV. 
