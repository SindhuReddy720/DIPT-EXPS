# Implementation of Erosion and Dilation Using OpenCV

## Aim

To write a Python program using OpenCV to perform morphological operations such as Erosion and Dilation on an image.

The program performs the following operations:

- Image Erosion
- Image Dilation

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

Create a blank image using NumPy.

### Step 3:

Insert text onto the image using OpenCV's text drawing function.

### Step 4:

Display the original image.

### Step 5:

Create a structuring element (kernel) of suitable size.

### Step 6: Image Erosion

- Apply the erosion operation using the created kernel.
- Remove pixels from the boundaries of foreground objects.
- Display the eroded image.

### Step 7: Image Dilation

- Apply the dilation operation using the same kernel.
- Add pixels to the boundaries of foreground objects.
- Display the dilated image.

### Step 8:

Compare the original, eroded, and dilated images.

## Developed By

**Name:** Pelleti Sindhu Sri

**Register No:** 212224240113

## Program
```

import cv2
import numpy as np
import matplotlib.pyplot as plt

# Load the cat image
img = cv2.imread(r"C:\Users\admin\cat.img", 0)

if img is None:
    print("Image not found!")
else:
    # Create a large elliptical kernel
    kernel = cv2.getStructuringElement(
        cv2.MORPH_ELLIPSE, (31, 31)
    )

    # Apply erosion to the entire image
    erosion = cv2.erode(img, kernel, iterations=2)

    # Apply dilation to the entire image
    dilation = cv2.dilate(img, kernel, iterations=2)

    # Display results
    plt.figure(figsize=(15, 6))

    plt.subplot(1, 3, 1)
    plt.imshow(img, cmap='gray')
    plt.title('Original Cat Image')
    plt.axis('off')

    plt.subplot(1, 3, 2)
    plt.imshow(erosion, cmap='gray')
    plt.title('Erosion')
    plt.axis('off')

    plt.subplot(1, 3, 3)
    plt.imshow(dilation, cmap='gray')
    plt.title('Dilation')
    plt.axis('off')

    plt.tight_layout()
    plt.show()
```

## Output

### Original Image

- A text image containing characters is displayed.
- The image serves as the input for morphological processing.

<img width="382" height="635" alt="image" src="https://github.com/user-attachments/assets/f2739f55-35c6-4843-864c-725d74c06ab7" />

### Erosion

- Original image is displayed.
- Eroded image is displayed.
- The thickness of the characters is reduced.
- Object boundaries shrink inward.

<img width="407" height="645" alt="image" src="https://github.com/user-attachments/assets/b6a08502-bc4a-4973-a4e3-963c93fa3694" />


### Dilation

- Original image is displayed.
- Dilated image is displayed.
- The thickness of the characters increases.
- Object boundaries expand outward.

<img width="383" height="618" alt="image" src="https://github.com/user-attachments/assets/71b4a170-b87c-4ea9-b7a4-08848878e7be" />

## Result

Thus, the morphological operations **Erosion** and **Dilation** are successfully implemented using OpenCV.
