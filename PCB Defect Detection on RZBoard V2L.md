# PCB Defect Detection on RZBoard V2L
Detecting short circuits, open circuits, and missing holes in PCB boards with Edge Impulse and RZBoard V2L

![rzboard_v2l](https://github.com/Avnet/RZ-V2L-HUB/assets/44109284/b09ad2b2-0074-4d58-830c-b674c32adbc5)

Difficulty: Intermediate

## Tutorial Time

- **Hands-on** Estimate: 2 hours

## Table of Contents

- [PCB Defect Detection on RZBoard V2L](#pcb-defect-detection-on-rzboard-v2l)
  - [Tutorial Time](#tutorial-time)
  - [Table of Contents](#table-of-contents)
  - [Prerequisites](#prerequisites)
    - [Hardware Requirements](#hardware-requirements)
      - [Primary Components](#primary-components)
      - [Peripherals](#peripherals)
    - [Packages, Software, and References](#packages-software-and-references)
  - [Introduction](#introduction)
  - [Requirements](#requirements)
  - [Gathering Data](#gathering-data)
  - [Impulse Design \& Iteration](#impulse-design--iteration)
    - [Create Impulse](#create-impulse)
    - [Image](#image)
    - [Model1](#model1)
    - [Model2](#model2)
    - [Model3](#model3)
    - [Model4](#model4)
  - [Model Selection](#model-selection)
  - [Model Testing](#model-testing)
  - [Model Deployment](#model-deployment)
    - [Deploy as a Customizable Library](#deploy-as-a-customizable-library)
    - [Deploy as a Pre-Built Firmware](#deploy-as-a-pre-built-firmware)
  - [Feedback and Contributions](#feedback-and-contributions)

## Prerequisites

Before you begin, make sure you have the following hardware and software in place:

### Hardware Requirements

#### Primary Components

- RzBoard V2L

#### Peripherals

- 1x FHD USB Webcam (I'm using DEPSTECH D04)
- USB-Serial adapter cable (I'm using PL2303TA)

### Packages, Software, and References

This blog post is an extention/fork of [Solomon's blog post for the raspberry pi](https://www.hackster.io/sologithu/pcbs-defect-detection-with-edge-impulse-s-fomo-8d48b7)!

This blog assumes the reader is running an RZBoard V2L with a BSP from VLP 3.0.2 or 3.0.4 (two most recent official releases of RZBoard BSP at this time), but any BSP containing NPM/Node should do.

**Want to use pre-built images?** Check out the 'Reference Design' tab of the [V2L product page](https://www.avnet.com/wps/portal/us/products/avnet-boards/avnet-board-families/rzboard-v2l/)

## Introduction

Growing # of devices/PCBs...

## Requirements

## Gathering Data

## Impulse Design & Iteration

Knowing our requirements and having our data gathered, we are prepared to begin training! The newest problem is: what model is optimal for the RZBoard and supplied Edge Impulse resources? While there are several hints to put us on the right path, finding our model and training parameters will be an iterative process.

Unsurprisingly, some of our hints are: (vision solution, limited resolution, limited compute on Edge Impulse)

The following sections will cover my training experiences so you can build off of them yourself!

### Create Impulse

### Image

### Model1

Having worked with YOLO before on defect detection, the first model I trained was a YOLOv5 model. With a 320x320 RGB model input, I selected **50** **training cycles** and **0.002** **learning rate.**

I kicked off model training with the *Start Training* button, selected the notification bell in the top right for emails, and came back to the following model training results:

![yolo-hyperparams](yolo_training_results.png)

An F1 score of 42.4% is not too bad for the first model trained! 42% is obviously better than baseline. Exciting, we're getting meaningful results!

What about the rest of the model performance? 21 ms inference time -> ~47 FPS... Okay that would be great if true! Ofcourse, there would be all sorts of processing happening at runtime besides inference, but we can definitely work with this inference time. Lets see if we can get a more accurate model.

### Model2

[Solomon](https://www.hackster.io/sologithu) gets 48% on his first model trained, can we beat that? His first model trained is FOMO grayscale at 1024x1024 image size. My intuition tells me that image size is quite large for several reasons. Generally, model complexity scales model training complexity (training time, dataset size, iteration speed). Thankfully, Edge Impulse is giving us foundational models to transfer learn off of, allowing us to use smaller datasets. Still, this image size is quite large for training and edge device deployment.

I'll opt to train 320x320 grayscale and see what happens. Model hyperparemeters: **60 training cyles, 0.002 learning rate, data augmentation enabled**. I kicked off the model and returned to the following:

![fomo-hyperparams](fomo_grayscale_training_results.png)

Wow! 77% F1 score is significantly better! Honestly, its incredible we can get this sort of model training so quickly.

**What is up with the on-device performance metrics?** Instantaenous training time? Unlimited power?! No. Unfortunately, digging into this error more (on edge impulse and DRP AI documentation), I've realized a limitation we must work around when iterating- currently, the DRP-AI engine only supports RGB format images.

Understanding this model cant be deployed to DRP-AI, we have a new target of 77% F1 score with RGB model input!

### Model3

Naturally, using FOMO to reach 77% seemed like a good idea. I updated my model input to become 290x290 RGB and went back to the FOMO training tab. Selecting **60 training cycles and 0.002 learning rate**, I kicked off a new model.

Wondering why I have this pattern of model hyperperameters? Simple answer: I don't have a professional Edge Impulse account, so I'm restricted on training times.

Anyway, an email came in notifying me of the following model results:

![fomo-290-rgb-hyperparams](fomo_rgb_290_training_results.png)

71% F1 score with 8 ms inference time? This looks promising! We didn't achieve the 77%, but we could certainly try with increased training times & some tuning of model input. This seems to imply higher image resolution is a better predictor of model performance than more color channels for our application, but its obviously very early to be confident of that.

### Model4

How do other models compare? Edge Impulse also provides Mobilenet SSD, we should give it a try! Edge Impulse does note that [FOMO was designed for a small footprint object detection that performs well for many, small objects](https://edgeimpulse.com/blog/announcing-fomo-faster-objects-more-objects), so FOMO is expected to perform better than Mobilenet SSD for our use case.

The pretrained Mobilenet models expect model input size 320x320, so I updated my model input for 320x320 RGB. Lastly, I selected **35 training cycles and 0.015 learning rate** at Edge Impulse's recommendation. I kicked off my model training and came back to the following results:

![mobilenet-rgb-results](mobilenet_rgb_training_results.png)

Wow! Surprisingly bad model performance; not much to talk about here. I tried a few more training configurations, but the results were poor so I moved on.

## Model Selection

Of the displayed training results, its clear FOMO is a highly-performant model for us. Specifically, the 290x290 RGB 60 epoch session. I would love to see what sort of results can be achieved with more compute and time! At this point, I knew it was time to begin model testing and deployment with the FOMO model.

## Model Testing

Model testing on Edge Impulse is painless if you already have a holdout set. Thankfully, this work has been done for us by Solomon and the PCB dataset authors. To test model performance of the FOMO model, I simply started a classify job with the "Classify all" button at the top of the "Model Testing" page.

The results came back for analysis. Lets start by looking at the test graph.

![fomo-test-graph](fomo_model_testing_graph.png)

**33.36% accuracy on our hold out set. What does that mean?** In this case, Edge Impulse has defined accuracy as *The percentage of all samples with precision score above 80%*, as seen from hovering over the "?" icon. BUT WAIT! For the use case of defect filtering or [MTBF](https://en.wikipedia.org/wiki/Mean_time_between_failures) analysis, identifying a *single* defect on a board is sufficient. This implies that our model could be performing better than expected, if we are frequently detecting some, but not all of the defects. We will need to verify by looking at individual test samples. Here is an arbitrary screenshot of some labeled samples:

![fomo-test-list](fomo_model_testing_list.png)

This list is very promising. It is clear that our model is consistently detecting some, but not all occurrences of open circuit and short circuit defects. Additionally, looking through the confusion matrix and sample data, the model is great at detecting missing hole defects (88.8% accuracy). Ultimately, it will be up to manufacturers to define what is most important to them: precision or recall; however, it's been demonstrated training and testing on Edge Impulse can quickly yield impressive results.

Now, lets deploy the model for on-board testing with RZBoard V2L.

## Model Deployment

Edge Impulse offers [several ways to deploy models](https://docs.edgeimpulse.com/docs/edge-impulse-studio/deployment). This blog will focus on methods 1) *Deploy as a customizable library* and 2) *Deploy as a pre-built firmware - for fully supported development boards*.

### Deploy as a Customizable Library

In this section, I'll detail deploying the FOMO model as a C++ SDK. This solution offers boilerplate to build performant application code around DRP-AI and model weights. If you want to see immediate model testing, visit the *Deploy as a Pre-Built Firmware* section.

TODO:
Generate and Download pkg
write main file
copy model weights from test tab
compile
run & compare

### Deploy as a Pre-Built Firmware

Lastly, I'll describe deploying the FOMO model and firmware through the edge impulse CLI. This solution grants a rapid way to demo model performance on the edge, automatically making use of DRP-AI and camera peripherals.

TODO:
Do this again from scratch & document process
enter CLI commands
run model
view browser code

## Feedback and Contributions

We welcome feedback, bug reports, and contributions. If you encounter any issues or have suggestions for improvements, please feel free to [open an issue](https://github.com/Avnet/meta-rzboard/issues), or leave comments below!
