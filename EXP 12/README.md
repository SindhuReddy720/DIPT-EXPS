# Face Detection using Haar Cascades with OpenCV and Matplotlib

## Aim

To write a Python program using OpenCV to perform the following image manipulations:  
i) Extract ROI from an image.  
ii) Perform face detection using Haar Cascades in static images.  
iii) Perform eye detection in images.  
iv) Perform face detection with label in real-time video from webcam.

## Software Required

- Anaconda - Python 3.7 or above  
- OpenCV library (`opencv-python`)  
- Matplotlib library (`matplotlib`)  
- Jupyter Notebook or any Python IDE (e.g., VS Code, PyCharm)

## Algorithm

### I) Load and Display Images

- Step 1: Import necessary packages: `numpy`, `cv2`, `matplotlib.pyplot`  
- Step 2: Load grayscale images using `cv2.imread()` with flag `0`  
- Step 3: Display images using `plt.imshow()` with `cmap='gray'`

### II) Load Haar Cascade Classifiers

- Step 1: Load face and eye cascade XML files 
### III) Perform Face Detection in Images

- Step 1: Define a function `detect_face()` that copies the input image  
- Step 2: Use `face_cascade.detectMultiScale()` to detect faces  
- Step 3: Draw white rectangles around detected faces with thickness 10  
- Step 4: Return the processed image with rectangles  

### IV) Perform Eye Detection in Images

- Step 1: Define a function `detect_eyes()` that copies the input image  
- Step 2: Use `eye_cascade.detectMultiScale()` to detect eyes  
- Step 3: Draw white rectangles around detected eyes with thickness 10  
- Step 4: Return the processed image with rectangles  

### V) Display Detection Results on Images

- Step 1: Call `detect_face()` or `detect_eyes()` on loaded images  
- Step 2: Use `plt.imshow()` with `cmap='gray'` to display images with detected regions highlighted  

### VI) Perform Face Detection on Real-Time Webcam Video

- Step 1: Capture video from webcam using `cv2.VideoCapture(0)`  
- Step 2: Loop to continuously read frames from webcam  
- Step 3: Apply `detect_face()` function on each frame  
- Step 4: Display the video frame with rectangles around detected faces  
- Step 5: Exit loop and close windows when ESC key (key code 27) is pressed  
- Step 6: Release video capture and destroy all OpenCV windows  

## Program
```

import cv2
import matplotlib.pyplot as plt

# I) Load Grayscale Image
img_path = r"C:\Users\admin\Downloads\DSC_0171.jpg"

img = cv2.imread(img_path, 0)

if img is None:
    raise FileNotFoundError("Image not found. Check the image path.")

# II) Load Haar Cascade Classifiers
face_cascade = cv2.CascadeClassifier(
    cv2.data.haarcascades + "haarcascade_frontalface_default.xml"
)

eye_cascade = cv2.CascadeClassifier(
    cv2.data.haarcascades + "haarcascade_eye.xml"
)

# III) Define Face Detection Function
def detect_face(image):
    face_img = image.copy()

    face_rects = face_cascade.detectMultiScale(
        face_img, scaleFactor=1.2, minNeighbors=5
    )

    for (x, y, w, h) in face_rects:
        cv2.rectangle(
            face_img, (x, y), (x+w, y+h), 255, 10
        )

    return face_img

# IV) Define Eye Detection Function
def detect_eyes(image):
    eye_img = image.copy()

    eye_rects = eye_cascade.detectMultiScale(
        eye_img, scaleFactor=1.2, minNeighbors=5
    )

    for (x, y, w, h) in eye_rects:
        cv2.rectangle(
            eye_img, (x, y), (x+w, y+h), 255, 10
        )

    return eye_img

# V) Extract Face ROI
faces = face_cascade.detectMultiScale(
    img, scaleFactor=1.2, minNeighbors=5
)

if len(faces) > 0:
    x, y, w, h = faces[0]
    roi = img[y:y+h, x:x+w]
else:
    roi = img[50:250, 50:250]

# VI) Perform Face and Eye Detection
face_detected_img = detect_face(img)
eye_detected_img = detect_eyes(img)

# VII) Display Static Image Results
fig, axes = plt.subplots(1, 4, figsize=(16, 5))

axes[0].imshow(img, cmap="gray")
axes[0].set_title("Original Grayscale")

axes[1].imshow(roi, cmap="gray")
axes[1].set_title("Extracted Face ROI")

axes[2].imshow(face_detected_img, cmap="gray")
axes[2].set_title("Face Detection")

axes[3].imshow(eye_detected_img, cmap="gray")
axes[3].set_title("Eye Detection")

for ax in axes:
    ax.axis("off")

plt.tight_layout()
plt.show()

# VIII) Real-Time Face Detection Using Webcam
cap = cv2.VideoCapture(0)

if not cap.isOpened():
    print("Camera not opened!")

else:
    save_path = r"C:\Users\admin\Downloads\realtime_face.jpg"

    print("Press S to capture the image.")
    print("Press ESC to exit.")

    captured = False

    while True:
        ret, frame = cap.read()

        if not ret:
            print("Unable to capture video!")
            break

        gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)

        webcam_faces = face_cascade.detectMultiScale(
            gray, scaleFactor=1.1, minNeighbors=5
        )

        for (x, y, w, h) in webcam_faces:
            cv2.rectangle(
                frame, (x, y), (x+w, y+h), (0, 255, 0), 2
            )

            cv2.putText(
                frame, "Face", (x, y-10),
                cv2.FONT_HERSHEY_SIMPLEX, 0.8,
                (0, 255, 0), 2
            )

        cv2.imshow("Real-Time Face Detection", frame)

        key = cv2.waitKey(1) & 0xFF

        if key == ord('s'):
            captured = cv2.imwrite(save_path, frame)

            if captured:
                print("Image saved successfully!")
            else:
                print("Image could not be saved!")

            break

        elif key == 27:
            break

    cap.release()
    cv2.destroyAllWindows()

    # IX) Display Captured Image
    if captured:
        saved_img = cv2.imread(save_path)
        saved_img = cv2.cvtColor(saved_img, cv2.COLOR_BGR2RGB)

        plt.figure(figsize=(8, 6))
        plt.imshow(saved_img)
        plt.title("Captured Real-Time Face Image")
        plt.axis("off")
        plt.show()

        print("Image location:", save_path)
```
## Output

<img width="1367" height="445" alt="image" src="https://github.com/user-attachments/assets/332dd6e3-27bf-474f-a14f-c2e101afc0ab" />

<img width="871" height="731" alt="image" src="https://github.com/user-attachments/assets/7bed28e2-e131-40e2-a201-dd9a76529404" />

## Result

Thus, the program has been executed successfully.

