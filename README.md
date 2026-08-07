# EXP-4: Image Transformations

## Name : Venkatanathan P R

## Register No : 212223240173

---

# Aim

To perform image transformations such as **Translation, Scaling, Shearing, Reflection, Rotation, and Cropping** using OpenCV and Python.

---

# Software Required

* Anaconda – Python 3.7
* OpenCV (`cv2`)
* NumPy
* Matplotlib

---

# Algorithm

### Step 1

Import the required libraries such as `cv2`, `numpy`, and `matplotlib`.

### Step 2

Read the input image using `cv2.imread()` and display the original image.

### Step 3

Perform the following image transformations:

* **Translation:** Shift the image using a transformation matrix.
* **Scaling:** Resize the image using `cv2.resize()`.
* **Shearing:** Apply an affine transformation to shear the image.
* **Reflection:** Flip the image using `cv2.flip()`.
* **Rotation:** Rotate the image using `cv2.getRotationMatrix2D()` and `cv2.warpAffine()`.
* **Cropping:** Extract a region of interest using array slicing.

### Step 4

Display each transformed image.

### Step 5

Observe the results of each transformation.

---

# Program

## Import Python Necessary Libraries

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
```

---

## Step 1: Load the Image

```python
image = cv2.imread('marina.jpg')

plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis('off')
plt.show()
```

### Output

<img width="771" height="385" alt="image" src="https://github.com/user-attachments/assets/44f85c48-74e1-47cc-b0de-d3d242917ab6" />


---

## Step 2: Image Translation

```python
tx, ty = 100, 50

M_translation = np.float32([
    [1, 0, tx],
    [0, 1, ty]
])

translated_image = cv2.warpAffine(
    image,
    M_translation,
    (image.shape[1], image.shape[0])
)

plt.imshow(cv2.cvtColor(translated_image, cv2.COLOR_BGR2RGB))
plt.title("Translated Image")
plt.axis('off')
plt.show()
```

### Output

<img width="809" height="386" alt="image" src="https://github.com/user-attachments/assets/e07702e1-3f03-43dc-ab01-aee4786f68e5" />


---

## Step 3: Image Scaling

```python
fx, fy = 5.0, 2.0

scaled_image = cv2.resize(
    image,
    None,
    fx=fx,
    fy=fy,
    interpolation=cv2.INTER_LINEAR
)

plt.imshow(cv2.cvtColor(scaled_image, cv2.COLOR_BGR2RGB))
plt.title("Scaled Image")
plt.axis('off')
plt.show()
```

### Output

<img width="761" height="216" alt="image" src="https://github.com/user-attachments/assets/443e8cb6-1568-4847-89cf-fa9daec27df0" />


---

## Step 4: Image Shearing

```python
shear_matrix = np.float32([
    [1, 0.5, 0],
    [0.5, 1, 0]
])

sheared_image = cv2.warpAffine(
    image,
    shear_matrix,
    (image.shape[1], image.shape[0])
)

plt.imshow(cv2.cvtColor(sheared_image, cv2.COLOR_BGR2RGB))
plt.title("Sheared Image")
plt.axis('off')
plt.show()
```

### Output

<img width="769" height="430" alt="image" src="https://github.com/user-attachments/assets/07ab2e97-3808-4cb5-9603-ac11ca785015" />


---

## Step 5: Image Reflection

```python
reflected_image = cv2.flip(image, 1)

plt.imshow(cv2.cvtColor(reflected_image, cv2.COLOR_BGR2RGB))
plt.title("Reflected Image")
plt.axis('off')
plt.show()
```

### Output

<img width="756" height="420" alt="image" src="https://github.com/user-attachments/assets/6a077a8a-ba80-4e3d-a63f-5adf3e68e457" />


---

## Step 6: Image Rotation

```python
(height, width) = image.shape[:2]

angle = 45
center = (width // 2, height // 2)

M_rotation = cv2.getRotationMatrix2D(center, angle, 1)

rotated_image = cv2.warpAffine(
    image,
    M_rotation,
    (width, height)
)

plt.imshow(cv2.cvtColor(rotated_image, cv2.COLOR_BGR2RGB))
plt.title("Rotated Image")
plt.axis('off')
plt.show()
```

### Output

<img width="849" height="425" alt="image" src="https://github.com/user-attachments/assets/8104604f-3f9c-4497-aaa6-bff95e2006ae" />


---

## Step 7: Image Cropping

```python
x, y, w, h = 100, 100, 200, 150

cropped_image = image[y:y+h, x:x+w]

plt.imshow(cv2.cvtColor(cropped_image, cv2.COLOR_BGR2RGB))
plt.title("Cropped Image")
plt.axis('off')
plt.show()
```

### Output

<img width="854" height="547" alt="image" src="https://github.com/user-attachments/assets/fe5a2984-1179-44eb-95bb-3b4b106f3e70" />


---

# Result

Thus, the image transformation operations including **Translation, Scaling, Shearing, Reflection, Rotation, and Cropping** were successfully performed using the OpenCV library in Python.
