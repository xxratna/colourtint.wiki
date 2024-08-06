# Overview

In this wiki you will learn how to give colour tints, like the ones you can do on photo editing apps, but in MATLAB. I will go through each step and explain to you some basics underlying the steps. Feel free to follow the steps first, then tweak the code to your liking to get the colour tint you desire.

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

You need any version of MATLAB with the Image Processing and Computer Vision toolbox.

## Load your image
We can't have an image editing tutorial without an image, so pop in any image that you would like in the function
`imread()`.
Then, display the image using `imshow()`.

Here, I am using this nice photo of Tim Henson.

<img src="https://github.com/xxratna/colourtint/blob/main/timhenson.jpg" width="350">

## Adjust image intensity and gamma
Depending on the image that you use, the overall image intensity will differ. Thus, the end results will look different as well.
You can adjust the image intensity using the function `imadjust()` on MATLAB. Visually, this adjusts the image contrast. If you have a well-contrasted image like mine, narrowing the intensity range can lower the contrast. On the contrary, increasing the intensity range can make the image more contrasted.
Following the code is enough, but if the end results don't look great, I highly suggest that you tweak the code to obtain optimum results.

If you want to take it a little step further, you can generate the image histogram and personalise according to the image intensity.

## Separate image into RGB layers

The image you see on your screen consists of three colour layers: red, green, and blue. Hence, RGB.

The RGB layers are stacked with each other to create the coloured image that we see. To give the image some colour tint, we tweak each colour layer using mathematical operations. Before we do that, the image should be separated into their respective R, G, and B layers. 

## Modify each RGB layer (adding the colour tint)

In this step, we modify the RGB layers by doing mathematical operations on each layer. These operations will alter the outcome of the image. The output image, consisting of outputRed, outputGreen and outputBlue, is merged again at the end to obtain the modified image.


## Modify HSV attributes

The image looks a little dull. We can tweak the hue, saturation and value (HSV) attributes to create a more lively image. Hue refers to the colour of the image, saturation is how intense the colour looks and values are the light/dark spectrum of the image.

Here, we split the image again into HSV components. Firstly, we convert our RGB image into the HSV space using the function `rgb2hsv()`. Then, with mathematical operations, we alter modify the HSV components to alter the look of the image.

## Sharpen image (optional)

This is an optional step, but it gives a nice finishing touch. 

## Result

### Save image