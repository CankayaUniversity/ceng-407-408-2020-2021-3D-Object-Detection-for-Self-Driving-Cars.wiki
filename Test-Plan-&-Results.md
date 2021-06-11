| Furkan Han KEÇELİ, Burak ÇOLAKOĞLU <br> Department of Computer Engineering, Cankaya University Apr 16, 2021 <br> Version 1.0 |
| --- |
## Table of Contents <br/>
* [1. Introduction](#1-introduction)
  * [1.1 Version](#11-version)
  * [1.2 Overview](#12-overview)
  * [1.3 Scope](#13-scope)
  * [1.4 Terminology](#14-terminology)
* [2. Features To Be Tested](#2-features-to-be-tested)
  * [2.1 Exploratory Data Analysis](#21-exploratory-data-analysis)
  * [2.2 Data Transformation](#22-data-transformation)
  * [2.3 Model Building](#23-model-building)
  * [2.4 Evaluation](#24-evaluation)
* [3. Features Not To Be Tested](#3-features-not-to-be-tested)
* [4. Test Results](#4-test-results)
* [5. Item Pass Fail Criteria](#5-item-pass-fail-criteria)
  * [5.1 Exit Criteria](#51-exit-criteria)
* [6. REFERENCES](#6-references)
<be>

# 1. Introduction
## 1.1 Version
<br>

| Version No  | Description of Changes  | Date  |
| ------------- | ------------- | ------------- |
| 1.0  | First Version  | Apr 16, 2021 |

## 1.2 Overview
This document is the test plan for the 3D Object Detection for Self-Driving Cars project. In this document, we will test the functions and methods whether they are working properly or not.
Also, we will test the object detection score if it's giving a high precision result or not.

## 1.3 Scope
This document encapsulates the test plan of the 3D Object Detection for Self-Driving
Cars.

## 1.4 Terminology

<br>

| Acronym  | Definition  |
| ------------- | ------------- |
| EDA  | Exploratory Data Analysis  |
| DT  | Data Transformation  |
| CNN  | Convolutional Neural Network  |
| LiDAR  | Light Detection and Ranging  |
| U-NET  | Convolutional Network Architecture for fast and precise segmentation of images  |
| Adam  | Adaptive Moment Estimation  |
| RAdam  | Rectified Adam  |
| IoU  | Intersection Over Union  |
| mAP  | Mean Average Precision  |
| BEV  | Bird Eye View  | 

# 2. Features To Be Tested
## 2.1 Exploratory Data Analysis
We analyzed LiDAR cameras scanned objects x, y, and z coordinates via
seaborn and matplotlib libraries and determined the scanning range of the LiDAR during the routing.
We observed that most of the objects are automobiles. Seaborn’s distplot
visualizing method also prove within a particular length, width, and height
range.

## 2.2 Data Transformation
Affine transformation methods have been used in both 2D and 3D. In 2D
data, we have used to bounding boxing target objects during the routing.
In 3D, affine transformations are one of the stages for defining the
certain positions of the objects. 3D point cloud provides accurate
reflection and depth.

## 2.3 Model Building
U-Net and Voxelnet architectures with fully connected CNN used for
semantic segmentation. The objects are predicted pixel by pixel and
feeding to BEV. Morphological operations applied to fit boxes.
Fast R-CNN mainly used for 2D modeling.

## 2.4 Evaluation
Thresholding and morphological operations are the steps for evaluating with IoU and mAP. Monitoring loss function in each epoch
with different optimization algorithms like Adam, RAdam will be
considered.

# 3. Features Not To Be Tested
Since it is a research project, we will not go over the improving
loading/reversing time and time complexity of the learning architectures,
because of the limited deadline.

# 4. Test Results
| Feature | Description | Date of Run | Result | Explanation |
| ------- | ----------- | ----------- | ------ | ----------- |
| 2.1 | Exploratory Data Analysis | 27.05.2021 | Pass | EDA has done on 2D/3D Data |
| 2.2 | Data Transformation | 27.05.2021 | Pass | Data Transformation has implemented on 2D/3D Data|
| 2.3 | Model Building| 04.06.2021 | Pass | Model has been built |
| 2.4 | Evaluation | 04.06.2021 | Pass | Evaluation results passed into model |

# 5. Item Pass Fail Criteria
## 5.1 Exit Criteria
| Criteria | Status |
| -------- | ------ |
| 100% of the source code should be executed. | Met |
| %95 of the thresholding will be passed into semantic segmenting. | Met |
| %95 of the IoU will pass into objects. | Met |

# 6. REFERENCES
* [1] https://github.com/CankayaUniversity/ceng-407-408-2020-2021-3D-Object-Detection-for-Self-Driving-Cars/wiki/Software-Requirement-Specification(SRS)
* [2] https://github.com/CankayaUniversity/ceng-407-408-2020-2021-3D-Object-Detection-for-Self-Driving-Cars/wiki/Software-Design-Description(SDD)
* [3] https://cengproject.cankaya.edu.tr/templates/