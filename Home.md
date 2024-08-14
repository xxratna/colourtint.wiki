# Overview

In this wiki, you will learn how to give colour tints (or colour filters) in MATLAB. I will go through each step and explain to you some basics underlying the steps. Feel free to follow the steps first, then tweak the code to your liking to get the results you desire. You can find the complete script [here](https://github.com/xxratna/colourtint/blob/main/colourtint_matlab.m).

I will show you how to go from the original image on the left to the colour-tinted image on the right.

<p align="center">
  <img src="https://github.com/xxratna/colourtint/blob/main/colourtint_final_crop.png" />
</p>

Happy coding and have fun!

## Table of contents
0. [Before you start](#Before-you-start)
1. [Load your image](#Load-your-image)
2. [Adjust image intensity and gamma](#Adjust-image-intensity-and-gamma)
3. [Separate image into RGB layers](#Separate-image-into-RGB-layers)
4. [Modify each RGB layer (adding the colour tint)](#Modify-each-rgb-layer-adding-the-colour-tint)
5. [Modify HSV attributes](#Modify-HSV-attributes)
6. [Sharpen image (optional)](#Sharpen-image-optional)
7. [Result](#result)

## Before you start

You need the following items to do this tutorial:
*  MATLAB (any version)
*  Image Processing and Computer Vision toolbox
*  the image you want to use

## Load your image
Prepare the image you want to use, then copy that to the same directory you save your code. Load any image that you would like to use in the function `imread`. Then, display the image using `imshow`.

```
im = imread('timhenson.jpg');
imshow(im)
```

<p align="center">
  <img src="https://github.com/xxratna/colourtint/blob/main/timhenson.jpg" width="250" />
</p>

Here, I am using this photo of Polyphia guitarist Tim Henson.

## Adjust image intensity and gamma
Depending on the image that you use, the overall image intensity will differ. Thus, the end results will look different as well.
You can adjust the image intensity using the function `imadjust`. Visually, this adjusts the image contrast. If you have a well-contrasted image like my example image, narrowing the intensity range can lower the contrast, while widening the range can make the image more contrasted.

```
imbright = imadjust(im,[], [0.1 0.8], [1.45]);
imshow(imbright)
```

<p align="center">
  <img src="https://github.com/xxratna/colourtint/blob/main/colourtint_intensityadjust.png" width="300"/>
</p>

**Tip:** To monitor the changes, always use `imshow` after every modification to the image.

If you want to take it a little step further, you can generate the image histogram and personalise according to the image intensity.

## Separate image into RGB layers

The image you see on your screen consists of three colour layers: red, green, and blue. Hence, RGB.

The RGB layers are stacked with each other to create the coloured image that we see. To give the image some colour tint, we tweak the colour by doing mathematical operations on each layer. Before we do that, the image should be separated into their respective R, G, and B layers. 

```
imdbl = double(imbright); 
inputRed = imdbl(:,:,1); 
inputGreen = imdbl(:,:,2);
inputBlue = imdbl(:,:,3);
```

## Modify each RGB layer (adding the colour tint)

In this step, we modify the RGB layers by doing mathematical operations on each layer. These operations will alter the outcome of the image. The output image, consisting of outputRed, outputGreen and outputBlue, is merged again at the end to obtain the modified image.

```
outputRed = inputRed + (inputRed*11/100)+ (inputBlue * 12/100) ;
outputGreen = inputGreen + (inputGreen*14/100) + (inputBlue*23/100);
outputBlue = inputBlue + (inputBlue*10/100)+(inputGreen*7/100) + (inputRed * 29/100);
outmain = uint8(cat(3, outputRed, outputGreen, outputBlue));
imshow(outmain)
```
<p align="center">
  <img src="https://github.com/xxratna/colourtint/blob/main/colourtint_RGBmodified.png" width="300"/>
</p>

## Modify HSV attributes

The image looks a little dull. We can tweak the hue, saturation and value (HSV) attributes to create a more lively image. Hue refers to the colour of the image, saturation is how intense the colour looks and values are the light/dark spectrum of the image.

Here, we split the image again into HSV components. We convert our RGB image into the HSV space using the function `rgb2hsv`. Then, with some multiplications, we modify the HSV components to alter the look of the image.

```
HSV = rgb2hsv(outmain);  %# Convert the image to HSV space
HSV(:,:,1) = HSV(:,:,1)*0.99;   % hue
HSV(:,:,2) = HSV(:,:,2)*1.65;   % saturation
HSV(:,:,3) = HSV(:,:,3)*1.15;   % value
imrgb = hsv2rgb(HSV);  %# Convert the image back to RGB space
imshow(imrgb)
```

<p align="center">
  <img src="https://github.com/xxratna/colourtint/blob/main/coloutint_HSV.png" width="300"/>
</p>

## Sharpen image (optional)

This is an optional step, but it gives a nice finishing touch. You can sharpen your image using the function `imsharp`. You can control the amount of sharpening and the radius by specifying the 'Amount' and 'Radius' parameters.

```
imsharp = imsharpen(imrgb,'Radius',0.4,'Amount',0.5);
imshow(imsharp)
```

<p align="center">
  <img src="https://github.com/xxratna/colourtint/blob/main/colourtint_sharpen.png" width="300"/>
</p>

## Result
That's it, you have successfully done a colour tint on your image.
To save the image, we export it to a ".jpg" file with `imwrite`.
```
imwrite(imsharp,'timhenson_colourtint.jpg');
```

<p align="center">
  <img src="https://github.com/xxratna/colourtint/blob/main/timhenson_colourtint.jpg" width="300"/>
</p>

Feel free to explore the code and customise it however you like!