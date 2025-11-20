# Opening_and_Closing
## Aim
To implement and demonstrate the fundamental morphological operations: Erosion, Dilation, Opening, and Closing using Python and OpenCV.

## Software Required
1. Anaconda - Python 3.x
2. OpenCV
3. Matplotlib
4. NumPy

## Algorithm:
### Step 1: Load and Convert Image
- Load the input image. Convert it to grayscale and ensure it's a binary image (thresholded) suitable for morphological ops.
### Step 2: Define Structural Element (Kernel)
- Define a structuring element (or kernel), which is a small matrix used to probe the input image (e.g., a 5 x 5 square).
### Step 3: Implement Dilation and Erosion
- Dilation is performed by moving the kernel across the image and setting the output pixel to 1 if any pixel under the kernel is 1.
- Erosion is performed by setting the output pixel to 1 only if all pixels under the kernel are 1.
### Step 4: Implement Opening Operation
- The Opening operation is executed by applying Erosion followed immediately by Dilation using the same kernel. This removes small bright spots (noise).
### Step 5: Implement Closing Operation
- The Closing operation is executed by applying Dilation followed immediately by Erosion using the same kernel. This fills small holes inside foreground objects.
