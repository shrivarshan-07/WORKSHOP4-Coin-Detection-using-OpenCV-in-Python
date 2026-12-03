# WORKSHOP 4 – Coin Detection using OpenCV in Python

## Developed By
- **Name:** SHRIVARSHAN P G
- **Register Number:** 212225240146

---

## Aim

To develop an AI-based coin detection and counting system using OpenCV in Python. The system identifies coins in an image by applying image processing techniques such as grayscale conversion, Gaussian blurring, Canny edge detection, and contour detection.

## Software Requirements

- Python 3.x
- OpenCV
- NumPy
- Matplotlib
- Jupyter Notebook

## Algorithm

1. Import the required libraries: OpenCV, NumPy, Matplotlib, and OS.
2. Specify the input image path (`coin.jpg`).
3. Load the coin image using OpenCV.
4. Check whether the image is loaded successfully.
5. Convert the original image into a grayscale image.
6. Apply Gaussian Blur to reduce noise.
7. Apply Canny Edge Detection to identify the edges of the coins.
8. Find the external contours from the detected edges.
9. Initialize the coin counter to zero.
10. Iterate through the detected contours.
11. Filter out small contours with an area less than 300 to remove noise.
12. Calculate the minimum enclosing circle for each valid contour.
13. If the radius is greater than 15, consider it a detected coin.
14. Draw a green circle around each detected coin.
15. Display the coin number in red.
16. Print the total number of coins detected.
17. Display the original image, detected coins, and intermediate image-processing stages.

## Program

```python

# WORKSHOP 4- Coin Detection using OpenCV in Python #
# Developed by : Shrivarshan P G #
# Register number: 212225240146 #

import cv2
import numpy as np
import matplotlib.pyplot as plt
import os

image_path = "coin.jpg"

# Load image
image = cv2.imread(image_path)
if image is None:
    raise FileNotFoundError(f"Image not found at {image_path}")

# Convert to grayscale
gray = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

# Apply Gaussian Blur and Canny Edge Detection
blurred = cv2.GaussianBlur(gray, (11, 11), 0)
edges = cv2.Canny(blurred, 30, 150)

# Find contours
contours, _ = cv2.findContours(
    edges.copy(),
    cv2.RETR_EXTERNAL,
    cv2.CHAIN_APPROX_SIMPLE
)

# Copy original image for output
output = image.copy()

coin_count = 0

for contour in contours:
    # Filter out small contours (noise)
    area = cv2.contourArea(contour)
    if area < 300:
        continue

    # Draw contour
    ((x, y), radius) = cv2.minEnclosingCircle(contour)

    if radius > 15:
        coin_count += 1

        cv2.circle(
            output,
            (int(x), int(y)),
            int(radius),
            (0, 255, 0),
            2
        )

        cv2.putText(
            output,
            f"{coin_count}",
            (int(x - 10), int(y + 10)),
            cv2.FONT_HERSHEY_SIMPLEX,
            0.6,
            (0, 0, 255),
            2
        )

print(f"Total coins detected: {coin_count}")

# Display original and detected images
plt.figure(figsize=(12, 6))

plt.subplot(1, 2, 1)
plt.title("Original Image")
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.axis("off")

plt.subplot(1, 2, 2)
plt.title(f"Detected Coins: {coin_count}")
plt.imshow(cv2.cvtColor(output, cv2.COLOR_BGR2RGB))
plt.axis("off")

plt.show()

# Display intermediate processing stages
fig, axs = plt.subplots(1, 5, figsize=(20, 6))

axs[0].imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
axs[0].set_title("Original Image")
axs[0].axis("off")

axs[1].imshow(gray, cmap='gray')
axs[1].set_title("Grayscale Image")
axs[1].axis("off")

axs[2].imshow(blurred, cmap='gray')
axs[2].set_title("Blurred Image")
axs[2].axis("off")

axs[3].imshow(edges, cmap='gray')
axs[3].set_title("Edge Detection (Canny)")
axs[3].axis("off")

axs[4].imshow(cv2.cvtColor(output, cv2.COLOR_BGR2RGB))
axs[4].set_title(f"Detected Coins: {coin_count}")
axs[4].axis("off")

plt.tight_layout()
plt.show()
```

## Output

The program displays:

### 1.Original coin image.
<img width="270" height="282" alt="image" src="https://github.com/user-attachments/assets/dfda2fb3-d9e9-4195-a490-70f464aa5396" />


### 2.Grayscale image.

<img width="271" height="276" alt="image" src="https://github.com/user-attachments/assets/4bfd2cd1-1416-4a2b-904b-98cd358b7f67" />


### 3. Gaussian blurred image.

<img width="275" height="295" alt="image" src="https://github.com/user-attachments/assets/aaf2d461-4162-4cd0-866c-d56b131d6684" />


### 4. Canny edge-detected image.

<img width="292" height="297" alt="image" src="https://github.com/user-attachments/assets/7159a0cc-f70f-4332-808b-cf80133d6ee8" />


### 5. Final image with detected coins highlighted using green circles and numbered in red.

<img width="262" height="277" alt="image" src="https://github.com/user-attachments/assets/8e48112a-2181-4696-b82c-c10344073745" />


The total number of detected coins is printed in the output.

## Result

Thus, the coin detection and counting system was successfully implemented using OpenCV in Python. The system detects coins by applying grayscale conversion, Gaussian blurring, Canny edge detection, and contour analysis, and displays the total number of coins detected.

---
