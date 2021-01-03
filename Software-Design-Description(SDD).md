| Furkan Han KEÇELİ, Burak ÇOLAKOĞLU <br> Department of Computer Engineering, Cankaya University Dec 25, 2020 <br> Version 1.1 |
| --- |
## Table of Contents <br/>
* [1. Introduction](#1-introduction)
  * [1.1 Purpose](#11-purpose)
  * [1.2 Project Scope](#12-project-scope)
  * [1.3 Glossary](#13-glossary)
  * [1.4 Overview](#14-overview)
  * [1.5 Motivation](#15-motivation)
* [2. Architecture Design](#2-architecture-design)
  * [2.1 Problem Description](#21-problem-description)
  * [2.2 Technologies Used](#22-technologies-used)
  * [2.3 Architecture Design](#23-architecture-design)
    * [2.3.1 Activity Diagram](#231-activity-diagram)
    * [2.3.2 Dataflow Diagram](#232-dataflow-diagram)
    * [2.3.3 Architecture Design](#233-architecture-design)
      * [2.3.3.1 Route Trajectory](#2331-route-trajectory)
      * [2.3.3.2 Identifying Objects](#2332-identifying-objects)
   * [2.4 Dataset](#24-dataset)
     * [2.4.1 File Formats](#241-file-formats)
* [3. References](#3-references)
<br>

# 1. Introduction

Purpose of this Software Design Document is to provide a brief overview of the function of the Object Detection for Self-Driving Cars and the purpose of the development, its scope, and references to the development context.

## 1.1 Purpose

Self-driving cars will be indispensable for people to transport. However, these cars need to get to know their surroundings before they go on a ride. Object detection plays a big role here. Our aim is to investigate how we can improve object detection and use it more effectively by using CNN and similar algorithms.    

## 1.2 Project Scope

In this project, we aim to develop an object detection algorithm in various objects such as pedestrians, bicycles, parked vehicles and moving vehicles in the environment. 

## 1.3 Glossary
<br>

| Term  | Definition |
| ------------- | ------------- |
| Self-Driving Car  | A full autonomous car that doesn’t need a driver assistance. |
| SDD  |  The report that provides an overview of system's design.  |
| DL | Deep Learning   |
| CNN | Convolutional Neural Network, that applied to analyze visual imagery with the way of Deep Neural Network.  |
| Deep Neural Network  | A neural network built to simulate the activity of the human brain. A Deep Neural Network is a neural network with more than two layers.  |
| AWS | Amazon Web Services   |
| LiDAR | Light Detection and Ranging  |
| GCP  | Google Cloud Platform  |
| VPN  | Virtual Private Network  |
| GPU  | Graphics Processing Unit  |
| BEV  | Bird Eye View  |

## 1.4 Overview
 
The documents are divided into 3 main chapters:
*  First chapter is an introduction about the project. It contains purpose, scope of the project, Terminologies and their definitions and motivation.

* Second chapter is architecture design. It includes description of the problem, technologies used and Architecture design.
 
* Third chapter includes a list of the resources that we used in this project. 


## 1.5 Motivation

Technology is improving and people's workforce is getting smaller and smaller. The wheel is one of the greatest inventions in human history. We used this wheel to get us from one point to another. However, we have started to produce self-driving cars in recent years. Self-driving vehicles, which are not more common in the world, need improvement. We want to have a hand in this technology movement by helping to improve object detection in self-driving vehicles, which are the transport vehicles of the future. This is the source of our motivation.# 2. Overall Description

# 2. Architecture Design

## 2.1 Problem Description

Object detection is very vital in self-driving cars. A small mistake in object detection can have big consequences. That is why self-driving cars need to detect the objects around them accurately. We use a large dataset for this, but processing this dataset is very problematic and slow in terms of hardware. To speed up this slow process, it is necessary to use an optimized algorithm.

## 2.2 Technologies Used
* Sensors such as Monocular LIDAR, Solid State LIDAR, Monocular Camera and Stereo Camera.
* Dataset as Lyft Dataset
* Kaggle API to download Lyft Dataset.
* Jupyter Notebook by using DL frameworks and processing libraries.

## 2.3 Architecture Design

### 2.3.1 Activity Diagram
<br></br>

<p align="left">
  <img width="331" height="800" src="https://user-images.githubusercontent.com/31503875/103443775-756d9d00-4c73-11eb-96bf-521002d80cd2.png"><br>
Figure 1. Activity diagram. </br>
</p>
<br></br>

In the activity diagram above, the object recognition process in autonomous vehicles is shown in a simple way. The important step here is the function marked in red. Correct perception of the relevant object is one of the main objectives of this project. Examples of relevant objects are pedestrians, bicycles, parked vehicles and moving vehicles. After receiving the data from the Lyft dataset, we divide the data we receive from the cameras and sensors into frames, take one of these frames and perform an object detection algorithm on that frame. If our object detection algorithm detects any relevant object, we come to the part where the tool will choose what to do with that relevant object. If our object detection algorithm does not detect any relevant objects, we continue with the other frames.

<p align="left">
  <img width="331" height="800" src="https://user-images.githubusercontent.com/31503875/103443609-16f3ef00-4c72-11eb-8696-eace9da20480.png"><br>
Figure 2. Activity diagram. </br>
</p>
<br></br>

Inside the object detection part in Figure 1, we apply the flowchart steps in Figure 2 above. In this flowchart after we take the input image we make a bound box prediction on the picture if the Objectness score is less than 0.5 we ignore the bounding boxes. If objectness score is more than 0.5 then we identify the class confidence then we apply the non-maximum suppression and finally we bound the boxes with object detection. So our relevant objects like pedestrians, bicycles, parking vehicles and moving vehicles will be bound boxed.

### 2.3.2 Dataflow Diagram
<br></br>

<p align="left">
  <img width="431" height="800" src="https://user-images.githubusercontent.com/41232184/103142479-a9e1d600-4714-11eb-800e-a74ccf7d1bbe.jpeg"><br>
Figure 3. Dataflow diagram. </br>
</p>
<br></br>

The above class diagram shows the main architecture of the CNN with Faster R-CNN backend. Blue box represents CNN based networks like ResNets, VGG16 etc. Red box represent adjustment of the regions and boxes into objects. Green box represents decision making which generates class labels and bounding box coordinates. The blue part of the diagram shows how we compute the image Feature Map with Based Networks (Typically on ImageNet) like Pretrained VGG16, ResNets, ZF, etc. Then we move to the redbox which includes the Region Proposal Network which we can call RPN. RPN is a separate network that runs on Feature Maps which came from the Pretrained Network. Region Proposal Network ranks anchors (anchors are fixed-size rectangles or boxes) and proposes those region boxes that most likely contain objects. After that to create bound boxes we fed these Regions of Interests into a layer in ROI Pooling. ROI Pooling layer generates vectors with fixed size from Feature Maps. Then we start to create bound boxes on the green side of the diagram.

### 2.3.3 Architecture Design

#### 2.3.3.1 Route Trajectory
<b>Summary:</b> Raw image data contain objects in its environment along the way.

<b>Actor:</b> None.

<b>Precondition:</b> Image data should be flow sequentially in order to properly work of the detection system.

<b>Exception:</b>
* Some of the captured images could be noisy due to bad weather conditions.
* The lack of light in the environment. The photos to be taken from the camera can only show objects illuminated by the light from the car headlight and cannot detect other objects.

<b>Post Conditions:</b> Camera and the LIDAR need to work well.

<b>Priority:</b> Medium

#### 2.3.3.2 Identifying Objects

<b>Summary:</b> The system will try to recognize objects.
 
<b>Actor:</b> None.
 
<b>Precondition:</b> The trained image csv data must be located in the working directory. 
 
<b>Exception:</b> 
* Lack of any relevant objects on the road, such as pedestrians, bicycles, parked vehicles and moving vehicles.
* Being in the blind spot of relevant objects can hinder the detection of those objects.

<b>Post Conditions:</b> Camera and the LIDAR need to work well.

<b>Priority:</b> High

## 2.4 Dataset

The Lyft data set contains a total of 85GB of data. These data were split between test and training sets. This dataset gave us data from test vehicles taken with cameras and a 3-Dimensional point cloud. These data were taken from 10 vehicles. Each of these vehicles had seven fixed cameras and one LIDAR detector on the roof. There were also 2 more small detectors under each vehicle's headlights. These vehicles traveled around Palo Alto, California, taking photos, creating this 85GB data set. Within this dataset, there are 55,000 human-tagged 3D relevant objects. Examples of these relevant objects are pedestrians, bicycles, parked vehicles and moving vehicles. 

### 2.4.1 File Formats

Picture formats are .jpeg files that are a commonly used method of lossy compression for digital images. 
LIDAR formats are .bin files that contain a series of spatial x spatial x time cubes for each pulse with some platform ephemeris data mixed in. 

<br></br>

<p align="center">
  <img width="800" height="431" src="https://user-images.githubusercontent.com/31503875/103443875-10ff0d80-4c74-11eb-85da-8efea8c11e79.jpeg"><br>
Figure 4. Rendered image of environment. </br>
</p>
<br></br>

<br></br>

<p align="center">
  <img width="800" height="431" src="https://user-images.githubusercontent.com/31503875/103443877-13616780-4c74-11eb-9d0c-69bc49d3e90f.jpeg"><br>
Figure 5. LIDAR points that transformed into the BEV. </br>
</p>
<br></br>

# 3. References

* [1] "CankayaUniversity/ceng-407-408-2020-2021-3D-Object-Detection-for-Self-Driving-Cars", GitHub, 2020. . https://github.com/CankayaUniversity/ceng-407-408-2020-2021-3D-Object-Detection-for-Self-Driving-Cars
* [2] https://medium.com/@aidlp20180201/building-your-own-object-detector-model-using-fasterrcnn-in-dlp-3e1bc5ada64b
* [3] http://wrap.warwick.ac.uk/114314/1/WRAP-survey-3D-object-detection-methods-autonomous-driving-applications-Arnold-2019.pdf
* [4] Arnold, E., Al-Jarrah, O. Y., Dianati, M., Fallah, S., Oxtoby, D., & Mouzakitis, A. (2019). A survey on 3d object detection methods for autonomous driving applications. IEEE Transactions on Intelligent Transportation Systems, 20(10), 3782-3795.
* [5] https://pythonawesome.com/stereo-r-cnn-based-3d-object-detection-for-autonomous-driving/
* [6] https://www.kaggle.com/c/3d-object-detection-for-autonomous-vehicles/
* [7] https://towardsdatascience.com/3d-object-detection-for-autonomous-vehicles-b5f480e40856
