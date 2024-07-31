# Welcome to the colourtint wiki!

In this wiki you will learn how to give colour tints, like the ones you can do on photo editing apps such as Instagram or Picsart, but in MATLAB. I will go through each step and explain to you the basics underlying the steps. Feel free to follow the steps or tweak the codes to get the colour tint that you desire.

Have fun! :)

## Table of contents
1. [Load your image](#Load-your-image)
2. [Adjust image intensity and gamma](#Adjust-image-intensity-and-gamma)
3. [Separate image into RGB layers](#Separate-image-into-RGB-layers)
4. [Modify each RGB layer (adding the colour tint)](#Modify-each-rgb-layer-adding-the-colour-tint)
5. [Modify HSV attributes](#Modify-HSV-attributes)
6. [Sharpen image](#Sharpen-image)
7. [Show image before and after](#Show-image-before-and-after)

## Before you start

You will need a working MATLAB application with the following toolboxes:
* Image Processing and Computer Vision

## Load your image
We can't have an image editing tutorial without an image, so pop in any image that you would like in the code 
`imread`

Here, I am using this nice photo of Tim Henson.

<img src="https://github.com/xxratna/colourtint/blob/main/timhenson.jpg" width="350">

## Adjust image intensity and gamma
Depending on the image that you use, the overall image intensity will differ. Thus, the end results will look different as well.
You can adjust the image intensity using the function `imadjust` on MATLAB.
Following the code is enough, but if the end results don't look great, I highly suggest that you tweak the code to obtain optimum results.

If you want to take it a little step further, let's take a look at the image histogram.


### See image histogram
The histogram basically tells you the intensity information of your image using the function `imhist`. It lets you know if the intensity 

For example, my photo has the intensity profile below

<img src="https://github.com/xxratna/colourtint/blob/main/timhenson_hist.jpg" width="450">

To help you set the right intensity adjustment, I compiled the table below:

| Image brightness type | Range |
--- | ---
| Bright-intensity dominant | |
| Mid-intensity dominant | |
| Dark-intensity dominant | |

## Separate image into RGB layers

## Modify each RGB layer (adding the colour tint)

## Modify HSV attributes

## Sharpen image

## Show image before and after

### Save image