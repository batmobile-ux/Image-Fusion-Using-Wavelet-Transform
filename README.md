# Image Fusion using Wavelet Transform

## Project Overview

This project implements various image fusion techniques using the **wavelet transform** in MATLAB. The core idea is to combine information from multiple source images into a single, enhanced output image. The fusion process is performed at the wavelet coefficient level, allowing for effective integration of features from different sources.

## Key Features

- **Multiple Fusion Rules:** The code includes several fusion techniques, such as:
    - **Max-Max:** Selects the maximum absolute wavelet coefficient from both images.
    - **Min-Min:** Selects the minimum absolute wavelet coefficient from both images.
    - **Max-Min:** A hybrid approach combining the max and min coefficients.
- **Custom Input:** The project is designed to be flexible, allowing you to use your own image files as input.

## Usage

1.  **Download and Unzip:** Get the project files and place them in your desired directory.
2.  **Open MATLAB:** Launch MATLAB and set the project directory as your current folder.
3.  **Place Your Images:** Put your input images (e.g., `image1.jpg`, `image2.jpg`) in the project directory or update the file paths in the main script.
4.  **Run the Script:** Open the main script file (e.g., `main_image_fusion.m`) and run it. The script will load the images, apply the fusion method, and display or save the result.

Example MATLAB code for loading and running the fusion:

```matlab
% Clear workspace and close figures
clear;
clc;
close all;

% Load the two input images
I1 = imread('my_image_1.jpg');
I2 = imread('my_image_2.jpg');

% Convert to grayscale if necessary
if size(I1, 3) > 1
    I1_gray = rgb2gray(I1);
else
    I1_gray = I1;
end
if size(I2, 3) > 1
    I2_gray = rgb2gray(I2);
else
    I2_gray = I2;
end

% Example: Run the max-max fusion function
fused_image = max_max_fusion(I1_gray, I2_gray);

% Display the results
figure;
subplot(1, 3, 1), imshow(I1_gray), title('Image 1');
subplot(1, 3, 2), imshow(I2_gray), title('Image 2');
subplot(1, 3, 3), imshow(fused_image), title('Fused Image (Max-Max)');