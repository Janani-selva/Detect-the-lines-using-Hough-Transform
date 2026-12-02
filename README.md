# EXP-6 EDGE DETECTION
---
```
Name : JANANI S
reg no : 212224230103
```
## Aim

To implement a basic edge detection pipeline using OpenCV by completing missing code segments at specified locations.

---

## Learning Objective

* Understand each stage of image processing
* Learn how to build a complete computer vision pipeline
* Practice writing code in guided sections

**Important Instruction:**

👉 Write code **ONLY in places marked as `# Your Code Here`**  
👉 Do NOT modify any other part of the code

---

## Software Used

* Anaconda – Python 3.7
* Jupyter Notebook / VS Code
* OpenCV (cv2)
* NumPy
* Matplotlib

---

## Algorithm & Explanation

---

### Step 1: Import Libraries

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
```

---

### Step 2: Read the Image

```python

image = cv2.imread('Qn_7_.jpg')
```

---

### Step 3: Convert to Grayscale

```python


gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
```

---

### Step 4: Display Images

```python
plt.figure(figsize=(10,5))

plt.subplot(1, 2, 1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis("off")

plt.subplot(1, 2, 2)
plt.imshow(gray_image, cmap="gray")
plt.title("Grayscale Image")
plt.axis("off")

plt.show()
```

---

### Step 5: Thresholding

```python

threshold = cv2.threshold(
    gray_image,
    127,
    255,
    cv2.THRESH_BINARY
)[1]

plt.imshow(threshold, cmap="gray")
plt.title("Thresholded Image")
plt.axis("off")
plt.show()
```

---

### Step 6: Region of Interest (ROI)

```python
# ROI masking already provided
height, width = threshold.shape

# Define a broad polygonal region of interest
roi_vertices = np.array([[
    (0, height),
    (0, int(height * 0.45)),
    (width, int(height * 0.45)),
    (width, height)
]], dtype=np.int32)

roi_mask = np.zeros_like(threshold)
cv2.fillPoly(roi_mask, roi_vertices, 255)
roi_image = cv2.bitwise_and(threshold, roi_mask)
```

---

### Step 7: Edge Detection (Canny)

```python

edges = cv2.Canny(
    gray_image,
    50,
    150
)

plt.imshow(edges, cmap="gray")
plt.title("Canny Edge Detection")
plt.axis("off")
plt.show()
```

---

### Step 8: Gaussian Blur

```python

blurred = cv2.GaussianBlur(
    edges,
    (5, 5),
    0
)

plt.imshow(blurred, cmap="gray")
plt.title("Smoothed Image")
plt.axis("off")
plt.show()
```

---

### Step 9: Hough Transform

```python


lines = cv2.HoughLinesP(
    blurred,
    1,
    np.pi / 180,
    threshold=100,
    minLineLength=50,
    maxLineGap=10
)
```

---

### Step 10: Edge Detection Logic

```python
# Already implemented
# Step 5: Detect lines using HoughLinesP
lines = cv2.HoughLinesP(
    edges,
    1,
    np.pi / 180,
    100,
    minLineLength=50,
    maxLineGap=10
)
# Step 6: Using a for loop, draw the lines on the original image using the detected coordinates
# The lines variable contains the endpoints of the detected lines
if lines is not None:
    print(lines.shape)
    print(lines[:5])
    for line in lines:
        x1, y1, x2, y2 = line
        cv2.line(image, (x1, y1), (x2, y2), (0, 255, 0), 2)
# Display the result of Hough Transform (Image with lines)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Image with lines drawn
plt.title("Result of Hough Transform")
plt.axis('off')

```

---

## Expected Output
### Original image
<img width="656" height="532" alt="Screenshot 2026-12-02 154037" src="https://github.com/user-attachments/assets/c28bcad7-6da6-40ae-b49f-022eb9b8955a" />



  
### Grayscale image
<img width="653" height="557" alt="Screenshot 2026-12-02 154044" src="https://github.com/user-attachments/assets/13db2914-b972-405f-84fa-80d38e92ad00" />

### Thresholded image

<img width="562" height="510" alt="Screenshot 2026-12-02 154052" src="https://github.com/user-attachments/assets/3355bca9-76f5-4edf-a253-df418a896dbb" />


### Edge detected image

<img width="570" height="503" alt="Screenshot 2026-12-02 154059" src="https://github.com/user-attachments/assets/1ba778c6-04de-4154-a103-e0499f985539" />


### Smoothed image

<img width="582" height="511" alt="Screenshot 2026-12-02 154104" src="https://github.com/user-attachments/assets/f86b6ca1-3c68-4851-b3ea-1b4323ba8e19" />



### Final edge detection output

<img width="665" height="657" alt="Screenshot 2026-12-02 154114" src="https://github.com/user-attachments/assets/6b56a30c-9a32-491b-b528-b64d53d270e7" />



---

## Instructions

* Fill ONLY in `# Your Code Here` sections
* Do NOT change existing code
* Run step-by-step
* Verify outputs

---

## Result

Thus, the edge detection pipeline is successfully implemented by completing the missing code sections. The system detects and highlights edges and lines effectively.

---
