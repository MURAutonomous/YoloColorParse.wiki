Welcome to the YoloColorParse wiki!

In this page, we will discuss how to review the labels. We will also look at some of the heuristics you can employ in situation when the bounded cone images are unclear. The aim is to **do your best** to assign the right label to each bounding box, and they do not need to be 100% perfect.

## FSG Cone Specifications and Layout

![cone-specs](images/cone-specs.png)

The image above shows the cones which are used in the FSG competition. Image sourced from FSG 2019 competition handbook.

![cone-layout](images/cone-placement.png)

From FSG [`FSG19_Competition_Handbook_v1.0.pdf`](https://www.formulastudent.de/fileadmin/user_upload/all/2019/rules/FSG19_Competition_Handbook_v1.0.pdf) section DE6.2.6 we can see that the cone placement are usually as follows:

* Blue cones are placed on the **left**
* Yellow cones are placed on the **right**
* Big orange cones between different sections of the track
* Small orange cones surround the stop area

Using these knowledge, we can make educated guesses in situations where it is hard to distinguish between different coloured cones.

## Suggested Setup

A lot of operating systems have `Night Mode` which may or may not be enabled. It is recommended that you turn off anything which may affect the colour accuracy of the monitor, so that you can make the best judgement. This is useful for cases where lighting is not optimal, and you are trying to distinguish between yellow and orange cones.

In addition, everything included in the repository is developed and tested in MATLAB 2020. However, it is expected that it should work on previous versions of MATLAB.

## Example 1: Well-lit Environment

In well-lit environments, the threshold automated labelling approach works pretty well, and often you would just be visually checking the automated labels.

In the image example below, we can see that most of the cones already have the correct colour labels already, except for the closest and furtherest blue cones. To correct this, use the keyboard shortcut `1` to select the colour label `Blue`, and then click on the bounding boxes which have the incorrect colours.

![well-lit-before](images/well-lit-before.png)

Once that is done, you should have something like the image below, where the blue cones now have blue bounding boxes around them.

![well-lit-after](images/well-lit-after.png)

## Example 2: Challening Environment 

The image below shows an example of what a challenging environment may look like. In scenarios like this, the automated labels can be **all incorrect**. Therefore, more care is required for reviewing these labels.
![c-before](images/challenge-before.png)

First step is to use the zoom option which can be enabled by clicking the magnifying scope on the top right corner. This allows you to zoom in and see the cones in greater details.

At first glance, it is difficult to say whether the cone are orange or yellow. However, from the cone specifications above, recall that yellow cones have a **black stripe** in the middle, therefore the cones must be all **orange**.
![c-zoomed](images/challenge-zoomed.png)

The image below shows what the **reviewed/corrected** video frame would look like.
![c-after](images/challenge-after.png)

## Other Ideas

In most cases, the frames are captured as part of a video. If the bounding boxes are too small for you to determine between blue, yellow or orange. Then it may be useful for you to skip a few frames 'into the future' to see what the cones are like when the car gets closer to them. Then you can come back to the original frame which you were stuck on and assign the corresponding colours.

For illustration purposes, such an example is provided below. (i.e. you can skip frames into the future to see what the cones actually is then revert back to 'current frame' and label the cones)
![frames](images/frames.gif)

If you do end up doing this, please be careful to take note of your current video frame name or frame ID, so that you don't accidentally skip over certain frames.