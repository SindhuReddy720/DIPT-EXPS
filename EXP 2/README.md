# Image Capture and Video Processing Using OpenCV

---

## Aim

To write a Python program using OpenCV to capture an image from the webcam and perform the following operations:

1. Write the frame as a JPG file  
2. Display the video  
3. Display the video by resizing the window  
4. Rotate and display the video  

---

## 🛠️ Software Used

- Anaconda – Python 3.7  
- Jupyter Notebook / VS Code  
- OpenCV (`cv2`)  

---

## ⚙️ Algorithm

### Step 1:
Import the required libraries and initialize the webcam using `cv2.VideoCapture()`.

### Step 2:
Capture frames continuously from the webcam.

### Step 3:
Save a frame as a JPG image using `cv2.imwrite()`.

### Step 4:
Display the live video stream using `cv2.imshow()`.

### Step 5:
Resize the frame and rotate it using OpenCV functions, then display the processed frames.

---

## 💻 Program
```

import cv2

cap = cv2.VideoCapture(0)

# Get webcam frame dimensions
width = int(cap.get(3))
height = int(cap.get(4))

# Create video writers
original_writer = cv2.VideoWriter(
    "original_video.avi",
    cv2.VideoWriter_fourcc(*'XVID'),
    20,
    (width, height)
)

resized_writer = cv2.VideoWriter(
    "resized_video.avi",
    cv2.VideoWriter_fourcc(*'XVID'),
    20,
    (640, 480)
)

rotated_writer = cv2.VideoWriter(
    "rotated_video.avi",
    cv2.VideoWriter_fourcc(*'XVID'),
    20,
    (height, width)
)

while True:
    ret, frame = cap.read()

    if not ret:
        break

    # Save JPG image
    cv2.imwrite("captured_image.jpg", frame)

    # Original video
    cv2.imshow("Original Video", frame)
    original_writer.write(frame)

    # Resized video
    resized = cv2.resize(frame, (640, 480))
    cv2.imshow("Resized Video", resized)
    resized_writer.write(resized)

    # Rotated video
    rotated = cv2.rotate(frame, cv2.ROTATE_90_CLOCKWISE)
    cv2.imshow("Rotated Video", rotated)
    rotated_writer.write(rotated)

    if cv2.waitKey(1) == 27:
        break

cap.release()
original_writer.release()
resized_writer.release()
rotated_writer.release()

cv2.destroyAllWindows()
```

### Developed By:
### Name:  Pelleti Sindhu Sri
### Register No: 212224240113
---

## Output

### i) Write the frame as JPG image
Captured image is saved as `captured_image.jpg`

<img width="640" height="480" alt="captured_image" src="https://github.com/user-attachments/assets/8159cf79-0405-4aba-a49f-c00f6aaeb5ca" />


### ii) Display the video
Live webcam video is displayed

<img width="1596" height="1198" alt="image" src="https://github.com/user-attachments/assets/96283c6f-4f33-4a0a-9569-b19cb0f889c1" />


### iii) Display the video by resizing the window
Video is shown in resized resolution (640 × 480)

<img width="1521" height="1136" alt="image" src="https://github.com/user-attachments/assets/4973842e-3ce0-43a6-9d89-16a438993a4e" />


### iv) Rotate and display the video
Video is displayed after rotation (90° clockwise)

<img width="851" height="1140" alt="image" src="https://github.com/user-attachments/assets/8c052ff0-c025-43b2-86fb-17688873e040" />


---

## Result

Thus, the image is successfully captured from the webcam and various video processing operations such as saving, displaying, resizing, and rotating are performed using OpenCV.
