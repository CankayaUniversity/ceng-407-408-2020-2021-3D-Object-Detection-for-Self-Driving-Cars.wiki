| Furkan Han KEÇELİ, Burak ÇOLAKOĞLU <br> Department of Computer Engineering, Cankaya University Dec 04, 2020 <br> Version 1.1 |
| --- |
## Table of Contents <br/>
* [1. Introduction](#1-introduction)
  * [1.1 Purpose](#11-purpose)
  * [1.2 Scope](#12-scope)
  * [1.3 Glossary](#13-glossary)
  * [1.4 Overview](#14-overview)
  * [1.5 Reference](#15-reference)
* [2. Overall Description](#2-overall-description)
  * [2.1 Product Perspective](#21-product-perspective)
    * [2.1.1 System Interfaces](#211-system-interfaces)
    * [2.1.2 User Interfaces](#212-user-interfaces)
    * [2.1.3 Hardware Interfaces](#213-hardware-interfaces)
    * [2.1.4 Software Interfaces](#214-software-interfaces)
    * [2.1.5 Communication Interfaces](#215-communication-interfaces)
    * [2.1.6 Memory Interfaces](#216-memory-interfaces)
  * [2.2 Product Functions](#22-product-functions)
  * [2.3 User Characteristics](#23-user-characteristics)
  * [2.4 Constraints](#24-constraints)
  * [2.5 Assumptions and Dependencies](#25-assumptions-and-dependencies)
* [3. Requirement Specification](#3-requirement-specification)
  * [3.1 External Interface Requirements](#31-external-interface-requirements)
    * [3.1.1 User Interfaces](#311-user-interfaces)
    * [3.1.2 Hardware Interfaces](#312-hardware-interfaces)
    * [3.1.3 Software Interfaces](#313-software-interfaces)
    * [3.1.4 Communication Interfaces](#314-Communication-interfaces)
  * [3.2 Functional Requirements](#32-functional-requirements)
    * [3.2.1 Get Semantic Map](#321-get-semantic-map)
    * [3.2.2 Exploratory Data Analysis](#322-exploratory-data-analysis)
    * [3.2.3 Build Model](#323-build-model)
    * [3.2.4 Evaluation](#324-evaluation)
  * [3.3 Performance Requirements](#33-performance-requirements)
    * [3.3.1 Response Time](#331-response-time)
    * [3.3.2 Error Handling](#332-error-handling)
    * [3.3.3 Workload](#333-workload)
  * [3.4 Software Quality Attributes](#34-software-quality-attributes)
  * [3.5 Other Requirements](#35-other-requirements)

<br>

# 1. Introduction

Object detection is one of the computer vision and image processing-based techniques that locates and identifies objects in image or video data in its environment. Point cloud is a data point in 3D space. Each point has X, Y, and Z coordinates. Identifying 3D objects by using LiDAR is challenging because of the complexity of the point clouds. 3D object detection methods provide in-depth information for autonomous driving tasks using LiDAR-based and camera-based approaches. This research project aims to challenge large-scale LiDAR and camera data, in order to fast and high accuracy perception of autonomous vehicles

## 1.1 Purpose

The purpose of this document is to provide all software requirements for the 3D Object Detection for Self-Driving cars research project. This documentation includes the project requirements and Software Requirements Specification for the 3D Object Detection task.    

## 1.2 Scope

In this research project, we aim to focus on Perception and Prediction improvements which are primary concepts for object detection for autonomous vehicles. 

We are expecting to identify the following objects during runtime: 

* Moving vehicles(Cars, Trucks) 
* Parked vehicles(Cars, Trucks) 
* Pedestrians 
* Cyclist

## 1.3 Glossary
<br>

| Term  | Definition |
| ------------- | ------------- |
| AV  | Autonomous Vehicles  |
| LiDAR  | Light Detection and Ranging  |
| DL | Deep Learning   |
| CNN | Convolutional Neural Network  |
| PCD  | Point Cloud Data  |
| AWS | Amazon Web Services   |
| GCP  | Google Cloud Platform  |
| VPN  | Virtual Private Network  |
| GPU  | Graphics Processing Unit  |
| SDK  | Software Development Kit  |

## 1.4 Overview
 
The documents are divided into 3 main chapters:
* First chapter explains LiDAR, Camera, point cloud data, and perception in the introduction level.

* Second chapter focused on Product perspective and function, User characteristics,s and operating environment of the system.
 
* Third chapter explains technical behavior of the hardware interface, functional requirements, and software requirements. 


## 1.5 Reference

* IEEE Std 830™-1998(R2009) Recommended Practice for Software Requirements Specifications.

# 2. Overall Description

This chapter consists of the main aspect of Perception and Prediction of the Autonomous Vehicles.

## 2.1 Product Perspective

### 2.1.1 System Interfaces

This project will be modeling and preprocessed under the Jupyter Lab/Notebook interface by using DL frameworks and processing libraries. Spark Computing Cluster lab or other cloud platforms such as AWS, GCP, etc. will be used as a development environment.

### 2.1.2 User Interfaces

Since the project isn’t planning to put up an interface for the end-user, There will not be specific interfaces for users. 

### 2.1.3 Hardware Interfaces

For the training and preprocessed LiDAR and camera data in the server, cutting-edge GPU, high capacity RAM and VRAM would be better.

### 2.1.4 Software Interfaces

Python will be used as the main programming language in the development phase of the project.
Lyft Dataset SDK which is based on a version of the nuScenes devkit will be used for data transformation and manipulation.

### 2.1.5 Communication Interfaces

Since, we plan as a first option to work in Spark Computing Cluster lab, an active internet connection for both developers and server is needed. Communication will be provided via the FortiClient VPN network application between our computers and the cluster server. If we decide to work in online cloud platforms, we also need an internet connection during the development.

### 2.1.6 Memory Interfaces

One of the biggest constraints are computational power and memory constraint for training large-scale LiDAR and camera data if all of the data will be using.

## 2.2 Product Functions

* <b>Dynamic Object Detection:</b> The ego-vehicle system detects dynamic objects(on-road) while mobilizing on the highway and streets. Distinguishes type of the object such as 4 wheelers(cars, trucks) or 2 wheelers(motorbikes, bicycles) or pedestrians.

* <b>Static Object Detection:</b> The ego-vehicle system detects static objects while mobilizing on the highway and streets. Distinguishes type of the object such as Road and Lane markings(on-road), Curbs(off-traffic), Traffic lights(off-road) and Road signs(off-road).

### 2.2.1 Memory Interfaces

| Constrain  | Description |
| ------------- | ------------- |
| Performance  | Performance is a very important requirement we need when processing data. Because we use a large dataset to increase accuracy.  |
| Accuracy  | Accuracy is another important requirement. When processing this data, the objects must be recognized correctly.  |

## 2.3 User Characteristics

If a normal user wants to test its own sequence image or video data which contain dynamic or static traffic objects, can use the Jupyter Lab/Notebook interface with necessary libraries and imports. 

Users can test unique data with our pre-trained data file which doesn’t require training again whole large-scale data. 

## 2.4 Constraints

The system is designed to detect objects reliably and faster which is a vital process for self-driving cars to make a decision for the next movement. 

If the system isn't able to identify objects in milliseconds, it should give a message about the system identification condition.

## 2.5 Assumptions and Dependencies

It is assumed that the objects which occur frequently in the dataset, should be clearly identified in the environment of the ego vehicle.

# 3. Requirement Specification

## 3.1 External Interface Requirements

### 3.1.1 User Interfaces

There are no user interfaces since there will be no application or website to be developed.

### 3.1.2 Hardware Interfaces

Cutting-edge GPU is required if it will be developed in a local lab. Preferably, 5800+ Cuda core GPU would be fine. 8000+ better.

Since the dataset is more than 100 GB, preferably, 64 GB or more amount of RAM is needed.

1 TB + of the mass storage device is needed.

### 3.1.3 Software Interfaces

Kaggle API will be used to download the Lyft dataset. 

### 3.1.4 Communication Interfaces

There are no external communication interfaces needed.

## 3.2 Functional Requirements

The system will start immediately when the sequence of images or video data flows as input.

The system will be able to identify new unseen collected ego-vehicle data.

### 3.2.1 Get Semantic Map

LiDAR data will be used for transformations. Since LiDAR is capable of scanning in a 3D environment, it is provided to create geometric maps. For the ego vehicle, LiDAR data will collect such information like road surface, environment feature, etc.

### 3.2.2 Exploratory Data Analysis

EDA will be provided to understand the main aspects and characteristics by visualizing the dataset. It is also provided to detect outliers. So that, we will be able to ignore outlier and noise data.

### 3.2.3 Build model

Build model will be a function that will contain an algorithmic and architecture approach to the LiDAR and Camera captions after observing semantic map and EDA results. Prediction and training phases will be developed here.

### 3.2.4 Evaluation

The training and prediction result will be evaluated in this section. We will evaluate the outcome of the different gradient-based optimizer algorithms by visualizing them in the 2D graph.

## 3.3 Performance Requirements

### 3.3.1 Response Time

The system will work with real-life data. Response time to identifying shouldn't exceed 300 msec.

### 3.3.2 Error Handling

When the system fails to predict in a given response time, it should give an alert message to the interface.

### 3.3.3 Workload

The system should be able to handle identifying given input while the ego-vehicle operates on the way.

## 3.4 Software Quality Attributes

| Term  | Definition |
| ------------- | ------------- |
| Functionality  | System designed to identify the objects.  |
| Reliability  | System should operate 99,9% in runtime.  |
| Robustness | System should successfully identify traffic objects which will be trained with training data.  |
| Portability | System should work Ubuntu 16.04 or later OS version.  |
| Efficiency  | Source codes of the system should be clear and operate efficiently.  |

## 3.5 Other Requirements

No other requirements needed.
