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

## Developed By

**Name: KIRAN KUMAR CS** 

**Register No:212224240076** 

## Output

### Original Image
```
import cv2
import matplotlib.pyplot as plt

img = cv2.imread("kiran.png")

if img is None:
    print("Error: Image not found. Check the file path.")
else:
    img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
    plt.imshow(img_rgb)
    plt.title("Original Image")
    plt.axis("off")
    plt.show()
```

<img width="240" height="197" alt="image" src="https://github.com/user-attachments/assets/c00ad9e0-7db9-4473-b8d0-f43f4a1c517c" />




### ORIGINAL grayscale image
```
import cv2
import matplotlib.pyplot as plt
img = cv2.imread("kiran.png", cv2.IMREAD_GRAYSCALE)
plt.imshow(img, cmap="gray")
plt.title("Original Grayscale Image")
plt.axis("off")
plt.show()
```
<img width="461" height="383" alt="image" src="https://github.com/user-attachments/assets/2efb9a74-706b-43fc-bfe5-76cd873a2a1d" />




### Global Thresholding

```
import cv2
import matplotlib.pyplot as plt
img = cv2.imread("kiran.png", cv2.IMREAD_GRAYSCALE)
_, result = cv2.threshold(img, 127, 255, cv2.THRESH_BINARY)
plt.imshow(result, cmap="gray")
plt.title("Global Thresholding")
plt.axis("off")
plt.show()
```
<img width="270" height="230" alt="image" src="https://github.com/user-attachments/assets/339120b9-cbe1-41a4-8fa2-f95d0b53922f" />



### Adaptive Thresholding

```
import cv2
import matplotlib.pyplot as plt
img = cv2.imread("midhun.jpg", cv2.IMREAD_GRAYSCALE)
result = cv2.adaptiveThreshold(
    img, 255,
    cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
    cv2.THRESH_BINARY,
    11, 2
)
plt.imshow(result, cmap="gray")
plt.title("Adaptive Thresholding")
plt.axis("off")
plt.show()
```
<img width="272" height="222" alt="image" src="https://github.com/user-attachments/assets/c8b5dcfc-3845-4d4a-a2a9-2c8410b51d9e" />




### Otsu's Thresholding

```
import cv2
import matplotlib.pyplot as plt
img = cv2.imread("kiran.png", cv2.IMREAD_GRAYSCALE)
_, result = cv2.threshold(
    img, 0, 255,
    cv2.THRESH_BINARY + cv2.THRESH_OTSU
)
plt.imshow(result, cmap="gray")
plt.title("Otsu's Thresholding")
plt.axis("off")
plt.show()
```
<img width="297" height="233" alt="image" src="https://github.com/user-attachments/assets/4bccdc36-2a02-4547-b8d9-ab5ee2d6d51f" />





## Result

Thus, image segmentation is successfully performed using **Global Thresholding, Adaptive Thresholding, and Otsu's Thresholding** techniques in OpenCV. 
