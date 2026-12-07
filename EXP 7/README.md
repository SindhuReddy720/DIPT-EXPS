#  Lane Detection

##  Aim

To implement a basic lane detection pipeline using OpenCV by completing missing code segments at specified locations.

---

## Learning Objective

* Understand each stage of image processing
* Learn how to build a complete computer vision pipeline
* Practice writing code in guided sections

---

##  Software Used

* Anaconda – Python 3.7
* Jupyter Notebook / VS Code
* OpenCV (cv2)
* NumPy
* Matplotlib

---

##  Algorithm & Explanation
  Step 1: Import Libraries
  
  Step 2: Read the Image
  
  Step 3: Convert to Grayscale
  
  Step 4: Display Images
  
  Step 5: Thresholding
  
  Step 6: Region of Interest (ROI)
  
  Step 7: Edge Detection (Canny)
  
  Step 8: Gaussian Blur
  
  Step 9: Hough Transform
  
  Step 10: Lane Detection Logic

## Program
```

import cv2
import numpy as np
import matplotlib.pyplot as plt

# Step 1: Import Libraries

# Step 2: Read the Image
image = cv2.imread(r'C:\Users\admin\road.img')

if image is None:
    print("Image not found!")
    exit()

image = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)

# Step 3: Convert to Grayscale
gray = cv2.cvtColor(image, cv2.COLOR_RGB2GRAY)

# Step 4: Display Original and Grayscale Images
plt.figure(figsize=(10,5))

plt.subplot(1,2,1)
plt.imshow(image)
plt.title("Original Image")
plt.axis('off')

plt.subplot(1,2,2)
plt.imshow(gray, cmap='gray')
plt.title("Grayscale Image")
plt.axis('off')

plt.show()

# Step 5: Thresholding
threshold = cv2.threshold(gray, 150, 255, cv2.THRESH_BINARY)[1]

plt.imshow(threshold, cmap='gray')
plt.title("Thresholded Image")
plt.axis('off')
plt.show()

# Step 6: Region of Interest (ROI)
height, width = gray.shape

mask = np.zeros_like(gray)

polygon = np.array([[
    (0, height),
    (width, height),
    (width, int(height*0.6)),
    (0, int(height*0.6))
]])

cv2.fillPoly(mask, polygon, 255)

roi = cv2.bitwise_and(threshold, mask)

plt.imshow(roi, cmap='gray')
plt.title("ROI Masked Image")
plt.axis('off')
plt.show()

# Step 7: Edge Detection (Canny)
edges = cv2.Canny(roi, 50, 150)

plt.imshow(edges, cmap='gray')
plt.title("Edge Detected Image")
plt.axis('off')
plt.show()

# Step 8: Gaussian Blur
blur = cv2.GaussianBlur(edges, (5,5), 0)

plt.imshow(blur, cmap='gray')
plt.title("Smoothed Image")
plt.axis('off')
plt.show()


# Step 9: Hough Transform
lines = cv2.HoughLinesP(
    blur,
    1,
    np.pi/180,
    threshold=50,
    minLineLength=50,
    maxLineGap=100
)

line_image = image.copy()

if lines is not None:
    for line in lines:
        x1, y1, x2, y2 = np.array(line).reshape(-1)[:4]
        cv2.line(line_image, (int(x1), int(y1)),
                 (int(x2), int(y2)), (255, 0, 0), 3)

plt.imshow(line_image)
plt.title("Detected Lines")
plt.axis('off')
plt.show()


# Step 10: Final Lane Detection Output
final_image = image.copy()

if lines is not None:
    for line in lines:
        x1, y1, x2, y2 = np.array(line).reshape(-1)[:4]
        cv2.line(final_image, (int(x1), int(y1)),
                 (int(x2), int(y2)), (0, 255, 0), 5)

plt.imshow(final_image)
plt.title("Final Lane Detection Output")
plt.axis('off')
plt.show()

```
##  Expected Output

* Original image
  
<img width="478" height="297" alt="image" src="https://github.com/user-attachments/assets/4d078a82-1083-44cc-b6eb-4c490e21e6f5" />

* Grayscale image
  
<img width="516" height="310" alt="image" src="https://github.com/user-attachments/assets/ce76e486-4e10-44e0-a568-78ca61c8f21b" />

* Thresholded image
  
<img width="677" height="411" alt="image" src="https://github.com/user-attachments/assets/0f03f2d0-491b-48af-bc7b-afcc79dc4ce1" />

* ROI masked image

<img width="667" height="412" alt="image" src="https://github.com/user-attachments/assets/abb4dbdd-47d3-49e8-8eb9-eb654f8de97e" />

* Edge detected image

<img width="655" height="411" alt="image" src="https://github.com/user-attachments/assets/283f2d2c-dddc-4d5e-b4fb-e2e4397658a3" />

* Smoothed image
  
<img width="667" height="412" alt="image" src="https://github.com/user-attachments/assets/64943649-2930-4246-a175-0692f46526d5" />

* Detected lines

<img width="662" height="410" alt="image" src="https://github.com/user-attachments/assets/b4373f5e-2243-45a3-a288-9f0b2d336562" />

* Final lane detection output

<img width="653" height="400" alt="image" src="https://github.com/user-attachments/assets/0b0be5c7-be2e-463a-bf19-7d8b3fc787e8" />

---

## Result

Thus, the lane detection pipeline is successfully implemented by completing the missing code sections. The system detects and highlights lane lines effectively.

---

##  Developed By

* **Name:** Pelleti Sindhu Sri
* **Register No:** 212224240113
