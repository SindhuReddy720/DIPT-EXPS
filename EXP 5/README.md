# Image Smoothing and Sharpening Using OpenCV

## Aim

To write a Python program using OpenCV to apply different smoothing filters (Averaging, Weighted Averaging, Gaussian, Median) and sharpening filters (Laplacian Kernel and Laplacian Operator) for image enhancement, and display each result separately along with the original image for comparison.

---

## The program performs the following operations:

- Read and display an input image  
- Apply Averaging filter  
- Apply Weighted Averaging filter  
- Apply Gaussian filter  
- Apply Median filter  
- Apply Laplacian sharpening using kernel  
- Apply Laplacian operator  
- Display all outputs for comparison  

---

##  Software Used

- Anaconda – Python 3.7  
- Jupyter Notebook / VS Code  
- OpenCV (cv2)  
- NumPy  
- Matplotlib  

---

##  Algorithm

### Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:
Read the input image (e.g., `image.jpg`).

### Step 3:
Convert the image from BGR to RGB format for display.

### Step 4:
Apply Averaging Filter using `cv2.blur()`.

### Step 5:
Apply Weighted Averaging Filter using a custom kernel with `cv2.filter2D()`.

### Step 6:
Apply Gaussian Filter using `cv2.GaussianBlur()`.

### Step 7:
Apply Median Filter using `cv2.medianBlur()`.

### Step 8:
Apply Laplacian Sharpening using Kernel with `cv2.filter2D()`.

### Step 9:
Convert image to grayscale and apply Laplacian Operator using `cv2.Laplacian()`.

### Step 10:
Display all filtered images using a grid layout for comparison.

---

##  Developed By

- **Name:** Pelleti Sindhu Sri
- **Register No:** 212224240113
---

## Program

### Original Image
```
import cv2
import numpy as np
import matplotlib.pyplot as plt

img = cv2.imread(r"C:\Users\admin\blurred_flower.jpg")

img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

plt.imshow(img_rgb)
plt.title("Original Image")
plt.axis("off")
plt.show()
```

### Averaging Filter
```
avg_blur = cv2.blur(img_rgb, (5, 5))

plt.imshow(avg_blur)
plt.title("Averaging Filter")
plt.axis('off')
plt.show()
```

### Weighted Averaging Filter
```
weighted_kernel = np.array([
    [1, 2, 1],
    [2, 4, 2],
    [1, 2, 1]
], dtype=np.float32) / 16.0

weighted_blur = cv2.filter2D(img_rgb, -1, weighted_kernel)

plt.imshow(weighted_blur)
plt.title("Weighted Averaging Filter")
plt.axis('off')
plt.show()
```

### Gaussian Filter
```
gaussian_blur = cv2.GaussianBlur(img_rgb, (5, 5), 0)

plt.imshow(gaussian_blur)
plt.title("Gaussian Filter")
plt.axis('off')
plt.show()
```

### Median Filter
```
median_blur = cv2.medianBlur(img_rgb, 5)

plt.imshow(median_blur)
plt.title("Median Filter")
plt.axis('off')
plt.show()
```

### Laplacian Sharpening(Custom Kernel)
```
sharpen_kernel = np.array([
    [ 0, -1,  0],
    [-1,  5, -1],
    [ 0, -1,  0]
], dtype=np.float32)

sharpened_img = cv2.filter2D(img_rgb, -1, sharpen_kernel)

plt.imshow(sharpened_img)
plt.title("Laplacian Sharpening (Custom Kernel)")
plt.axis('off')
plt.show()
```

### Laplacian Operator
```
gray_img = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

laplacian = cv2.Laplacian(gray_img, cv2.CV_64F)

laplacian_abs = np.uint8(np.absolute(laplacian))

plt.imshow(laplacian_abs, cmap='gray')
plt.title("Laplacian Operator")
plt.axis("off")
plt.show()
```

```
fig, axes = plt.subplots(2, 4, figsize=(16, 8))

axes[0, 0].imshow(img_rgb)
axes[0, 0].set_title("1. Original Image")
axes[0, 0].axis('off')

axes[0, 1].imshow(avg_blur)
axes[0, 1].set_title("2. Averaging Filter")
axes[0, 1].axis('off')

axes[0, 2].imshow(weighted_blur)
axes[0, 2].set_title("3. Weighted Averaging")
axes[0, 2].axis('off')

axes[0, 3].imshow(gaussian_blur)
axes[0, 3].set_title("4. Gaussian Filter")
axes[0, 3].axis('off')

axes[1, 0].imshow(median_blur)
axes[1, 0].set_title("5. Median Filter")
axes[1, 0].axis('off')

axes[1, 1].imshow(sharpened_img)
axes[1, 1].set_title("6. Laplacian Sharpening")
axes[1, 1].axis('off')

axes[1, 2].imshow(laplacian_abs, cmap='gray')
axes[1, 2].set_title("7. Laplacian Operator")
axes[1, 2].axis('off')

axes[1, 3].axis('off')

plt.tight_layout()
plt.show()
```

##  Output

### Smoothing Filters
- Original image

<img width="655" height="436" alt="image" src="https://github.com/user-attachments/assets/0c93c465-f47f-4da6-9cbd-5ced1d85f5ec" />

- Averaging filter produces blurred image

<img width="650" height="443" alt="image" src="https://github.com/user-attachments/assets/9f65c89f-f786-4e54-96ad-6c32b0732076" />

- Weighted averaging provides smoother result with less distortion

<img width="657" height="446" alt="image" src="https://github.com/user-attachments/assets/00dfbdac-ffb6-4c70-94d0-af15d3eb5e6f" />

- Gaussian filter preserves edges better while reducing noise

<img width="668" height="445" alt="image" src="https://github.com/user-attachments/assets/6e1ccdfa-1a27-4a13-8a20-485ce637b485" />

- Median filter removes salt-and-pepper noise effectively

<img width="667" height="448" alt="image" src="https://github.com/user-attachments/assets/fe7595ef-431e-4de1-845d-e8eee6db5050" />


###  Sharpening Filters

- Laplacian kernel enhances edges and fine details

<img width="663" height="451" alt="image" src="https://github.com/user-attachments/assets/46076e52-0b3a-4199-a281-7648fc7eb9b9" />

- Laplacian operator detects edges clearly in grayscale  

<img width="695" height="453" alt="image" src="https://github.com/user-attachments/assets/7be8c5d5-bf20-4502-9300-84b918b26c96" />

<img width="1377" height="580" alt="image" src="https://github.com/user-attachments/assets/65f5a144-0606-4325-9bda-b2ef8286b530" />

---

##  Result

Thus, smoothing filters and sharpening filters are successfully implemented using OpenCV.

The smoothing filters reduce noise and improve image quality, while sharpening filters enhance edges and details for better feature extraction.
