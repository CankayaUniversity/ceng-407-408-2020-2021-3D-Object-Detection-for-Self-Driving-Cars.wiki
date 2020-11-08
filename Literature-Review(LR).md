| Furkan Han KEÇELİ, Burak ÇOLAKOĞLU <br> Department of Computer Engineering, Cankaya University Nov 06, 2020 <br> Version 1.0 |
| --- |
## Table of Contents <br/>
* [Abstract](#abstract)
* [1. Introduction](#1-introduction)
* [2. Requirements for Perception](#2-requirements-for-perception)
  * [2.1 What is perception?](#21-what-is-perception)
  * [2.2 Goals for perception](#22-goals-for-perception)
  * [2.3 Challenges to perception](#23-challenges-to-perception)
    * [2.3.1 Possible solution to perception challenges](#231-possible-solution-to-perception-challenges)
  * [2.4 Sensors for perception](#24-sensors-for-perception)
* [3. Previous Works](#3-previous-works)
  * [3.1 Deep SCNN-based Real-time Object Detection for Self-driving Vehicles Using LiDAR Temporal Data](#31-deep-scnn-based-real-time-object-detection-for-self-driving-vehicles-using-lidar-temporal-data)
    * [3.1.1 Conclusion and Dataset](#311-conclusion-and-dataset)
  * [3.2 Multi-column Deep Neural Networks for Image Classification](#32-multi-column-deep-neural-networks-for-image-classification)
    * [3.2.1 Conclusion and Dataset](#321-conclusion-and-dataset)
  * [3.3 SVGA-Net: Sparse Voxel-Graph Attention Network for 3D Object Detection from Point Clouds](#33-svga-net-sparse-voxel-graph-attention-network-for-3d-object-detection-from-point-clouds)
    * [3.3.1 Conclusion and Dataset](#331-conclusion-and-dataset)
* [4. 3D Object Detection for Self-Driving Cars](#4-3d-object-detection-for-self-driving-cars)
  * [4.1 Dataset](#41-dataset)
  * [4.2 Tools and Libraries](#42-tools-and-libraries)
* [5. REFERENCES](#5-references)

## Abstract
***

   A self-driving car, also known as an autonomous vehicle (AV) requires an accurate perception of its surrounding environment to operate reliably. Object detection is a fundamental function of the perception system, which has been tackled by several works, most of them using 2D detection methods. However, the 2D methods do not provide depth information, which is required for driving tasks, such as path planning, collision avoidance, and so on. Alternatively, the 3D object detection methods introduce a third dimension that reveals more detailed object’s size and location information[1].
Autonomous Vehicles are equipped with exteroceptive sensors such as Camera, LIDAR, RADAR and SONAR to measure or detect a property of the environment, or changes to a property over time. Exteroceptive sensors produce large amounts of raw-data during the moving of the ego vehicle. 
<br></br>
<br></br>
This project aims to build optimize algorithms based on a large-scale dataset. The project’s dataset features the raw sensor camera inputs as perceived by a fleet of multiple, high-end, autonomous vehicles in a restricted geographic area.

# 1. Introduction
***

This section will introduce the taxonomy for self-driving cars also known as an autonomous vehicle (AV) that defines what are AVs and how to perform driving automation.
<br></br>
<br></br>
An autonomous car is a vehicle capable of operating driving tasks and perform necessary functions itself without human involvement. It is most often used as an ego-vehicle term. Meaning the self-vehicle which refers to the vehicle being controlled autonomously. Ego vehicles driving tasks can be defined in three sub-tasks: Perception(or perceiving the environment), Motion Planning(planning how to reach from point A to point B) and Vehicle Control(controlling the vehicle). These three sub-tasks are main driving functions and must be performed continuously while ego vehicles are on the way. The standards for the purpose of driving tasks are constantly evolving for driving automation, we will consider the suggestion of the Society of Automotive Engineers which has been examined in 2014.Lateral Control which refers to performing steering actions like turning left, right, going forward and so on. Longitudinal Control, controlling braking and accelerating actions of the ego-vehicle along the roadway. Object and Event Detection and Response(OEDR) is a vital ability to detect events and objects to affect driving tasks immediately and react to its current environment appropriately. OEDR consists of a large portion of Autonomous Driving. Planning is another important aspect of driving. Planning primarily involved by long term and short term plans to travel to a desired destination and perform manoeuvres. Finally, there are miscellaneous tasks that drivers do during driving. Actions include interacting with other car drivers, signaling, hand waving and so on. <br></br>

<p align="center">
  <img width="800" height="431" src="https://user-images.githubusercontent.com/31503875/98483123-f6ca2580-2216-11eb-8f50-70d608da0501.png"><br>
Figure 1. Representing the case of autonomous driving. </br>
</p>
<br></br>

Autonomous Vehicles consisted of 5 different automation levels from zero to five. <br></br>

**Level 0- No Automation:**
There is no driving automation. Everything is done by the driver. <br></br>

**Level 1- Driving Assistance:**
We are in Level 1 autonomy, if the autonomous system assists the driver for performing either longitudinal or lateral tasks. Adaptive Cruise Control is a good example of the Level 1. <br></br>

<p align="center">
  <img width="1000" height="562" src="https://user-images.githubusercontent.com/31503875/98483348-9936d880-2218-11eb-8f28-a7ee9ac1ea54.png"><br>
Figure 2. Showing Level 1 automation. </br>
</p>
<br></br>

**Level 2- Partial Driving Automation:**
In Level 2, autonomous system perform both control tasks, longitudinal and lateral tasks. General Motors Super Cruise and Nissan’s Pro Pilot Assist features are good examples of Level 2 automation. Still, the driver monitoring the system is required. 

<p align="center">
  <img width="1000" height="562" src="https://user-images.githubusercontent.com/31503875/98484504-fd5d9a80-2220-11eb-9a8d-5bd5d339ac26.png"><br>
Figure 3. Showing Level 2 automation. </br>
</p>
<br></br>

**Level 3- Conditional Driving Automation:**
In Level 3 also known as an Level of Conditional Automation, ego system can perform OEDR in addition to control tasks. However, control must be taken by the driver in the case of any failure of the ego system. Main difference between level two and level three, driver does not need to pay attention in some of the situations. Ego vehicles can alert the driver at this level. Also, it is not always possible to know for the autonomy system when the failure will happen. Audi Luxury Sedan an example of level three, which can navigate unmonitored in slow traffic.

<p align="center">
  <img width="1000" height="562" src="https://user-images.githubusercontent.com/31503875/98484545-5af1e700-2221-11eb-932b-c21f20d5c359.png"><br>
Figure 4. Showing Level 3 automation. </br>
</p>
<br></br>

**Level 4- High Driving Automation:**
At Level 4, the ego system is capable of reaching minimum risk conditions. The driver doesn’t need to intervene in the case of an emergency. The Ego system can handle emergencies itself but may still consider giving control to the driver to avoid pulling over to the side of the road unnecessarily. Passengers can do some other stuff like checking phones or watching movies. System is able to handle emergencies and capable of keeping passengers safe. Waymo, the parent company of Google, has deployed for public transport in this level in fall of 2018.

<p align="center">
  <img width="1000" height="562" src="https://user-images.githubusercontent.com/31503875/98484573-9096d000-2221-11eb-945f-5979dadb5488.png"><br>
Figure 5. Showing Level 4 automation. </br>
</p>
<br></br>

**Level 5- Full Driving Automation:**
In Level 5, the system is fully autonomous and ODD is unlimited. The Ego system can operate under all conditions. There is no steering and pedals. All driving tasks operating by the autonomous system. There is any examples for level five yet.

<p align="center">
  <img width="1000" height="562" src="https://user-images.githubusercontent.com/31503875/98484589-c2a83200-2221-11eb-9723-6adfab577a7b.png"><br>
Figure 6. Showing Level 5 automation. </br>
</p>
<br></br>

With the increase of the popularity Self-driving Cars and availability of big data and the cutting-edge technologies of computing hardwares, investments and launching startup companies are increasing. 
<br></br>

**TRI-AD:**
Toyota Research Institute - Advanced Development also known as TRI-AD is a partnership between Toyota, Aisin, Denso established in March 2018. The company's mission is to "Become a world-class software & technology company and build the safest car in the world”. TRI-AD is a bridge to leverage the cutting-edge research in AI for automated driving created by TRI into real products that can have a substantial positive impact on mobility for the world[2].
<br></br>

**Argo AI:**
Argo AI is a technology platform company working with leading automakers to deliver a fully integrated self-driving system that makes getting around cities safe, easy, and enjoyable for all[3].
<br></br>

**Tesla Autopilot:**
Tesla is one of the famous companies in the field Autonomous Driving. They are planning to become the first company to realize Level 5 automation to the world.
<br></br>

<p align="center">
  <img width="867" height="467" src="https://user-images.githubusercontent.com/31503875/98484670-3b0ef300-2222-11eb-987f-8d830a23f095.png"><br>
Figure 7. Representing Automation Levels. </br>
</p>
<br></br>

<br></br><br></br>

# 2. Requirements for Perception
***
<br></br>

## 2.1 What is perception?
***

We have to be able to identify what objects around us and what it is; a bus, a car, a pedestrian etc. It is not easy for computer systems to detect patterns quickly as humans do. 
<br></br>

## 2.2 Goals for perception
***

We have to be able to identify what objects around us and what it is; a bus, a car, a pedestrian etc. It is not easy for computer systems to detect patterns quickly as humans do. 

<br></br>

<p align="left">
  <img width="1000" height="562" src="https://user-images.githubusercontent.com/31503875/98485162-62b38a80-2225-11eb-9926-abf2c1063c6f.png">
</p>
<p align="center">
Figure 8. Showing static objects in real life. </br>
</p>
<br></br>

Second is dynamic elements. We need to identify other vehicles on the road such as for wheelers like trucks, cars, buses, and so on. 

<br></br>

<p align="left">
  <img width="1000" height="562" src="https://user-images.githubusercontent.com/31503875/98485200-a60df900-2225-11eb-84b8-a59748bcabe9.png">
</p>
<p align="center">
Figure 9. Showing dynamic objects in real life. </br>
</p>
<br></br>

## 2.3 Challenges to perception
***

There are some challenges in perception tasks. First challenge is performing robust perception. Detection and segmentation can be solved with modern machine learning algorithms and methods, but there is still academic and industrial research to improve the performance and reliability to achieve human level.

### 2.3.1 Possible solution to perception challenges
***

Access to large datasets is critical to come over with robustness problems. Segmentation and detection models would be performed better and robustly with more training data.

## 2.4 Sensors for perception
***
Our dataset has been collected by 10 host cars. Each of the host cars has seven cameras and one LIDAR sensor. So, we will just discuss Camera and LIDAR sensors.
Cameras are an essential exteroceptive sensor and widely using in autonomous driving. Some of the group say that cameras are the only required one for self-driving. But the state of the art performance is not enough alone.

<p align="center">
  <img width="1000" height="562" src="https://user-images.githubusercontent.com/31503875/98485473-a9a27f80-2227-11eb-8a17-fd8a9f766859.png"><br>
Figure 10. Measure metrics of the Camera. </br>
</p>
<br></br>

LIDAR sensors fire one or more rotating laser beams at a high frequency, and use the time-of-flight principle to measure distances. This allows them, especially the multi-layered units, to capture a high-resolution point cloud of the environment. This information can be used for object detection, as well as mapping an environ- ment (the Google car does this for example). LIDARs can even be used to detect road marking due to their much higher reflectivity compared to the asphalt. LIDARs typically have a very good range and angular reso- lution. However, the laser beam is affected by weather and lighting conditions. Furthermore, a LIDAR requires at least two returns to identify an object, which means the effective detection range decreases with object size. In terms of cost, LIDARs are generally a lot more expensive than RADAR units. LIDARs also tend to produce large amounts of data, which results in heavy processing needs[4].

<p align="center">
  <img width="1000" height="562" src="https://user-images.githubusercontent.com/31503875/98485505-f38b6580-2227-11eb-90df-cbda9d1ca05c.png"><br>
Figure 11. Measure metrics of the LIDAR. </br>
</p>
<br></br>

<p align="center">
  <img width="1000" height="562" src="https://user-images.githubusercontent.com/31503875/98485556-5bda4700-2228-11eb-93a5-95c399b81439.png"><br>
Figure 12. Orange boxes representing exteroceptive sensors. Pink’s representing proprioceptive sensors. </br>
</p>
<br></br>

# 3. Previous Works
***

## 3.1 Deep SCNN-based Real-time Object Detection for Self-driving Vehicles Using LiDAR Temporal Data
***

In this paper, researchers apply a new network called Spiking Neural Network(SNN) in order to high energy consumption of the CNN-based approaches. But as they said, SNN is a promising candidate because it has orders-of-magnitude lower energy consumption than CNN. The studying of SNN has been limited in small networks only[5].

### 3.1.1 Conclusion and Dataset
***
Researchers use KITTI 3D point cloud dataset by considering the energy consumption[6] of real-time object detection, although low energy consumption is a critical requirement for many practical applications such as autonomous vehicles[5].<br></br>

In Conclusion, CNN energy consumption is a great concern for practical vehicular applications. This paper is the first to report the development of an SCNN-based YOLOv2 architecture for real-time object detection over the KITTI 3D pointcloud dataset considering the energy consumption. Experimental results over the KITTI dataset demonstrated that our proposed network reached the state-of-the-art accuracy in the bird’s-eye view and full 3D detection.

## 3.2 Multi-column Deep Neural Networks for Image Classification
***

In this paper, researchers applied Small (often minimal) receptive fields of convolutional winner take-all neurons to yield large network depth, resulting in roughly as many sparsely connected neural layers as found in mammals between retina and visual cortex. Only winner neurons are trained. Several deep neural columns become experts on inputs preprocessed in different ways; their predictions are averaged[7].

### 3.2.1 Conclusion and Dataset
***

Researchers use MNIST, NIST SD 19, Chinese Characters, Traffic Signs, CIFAR 10 and  NORB dataset. They reported that this is the first time human-competitive results are reported on widely used computer vision benchmarks. Single DNN already are sufficient to obtain new state-of-the-art results; combining them into MCDNNs yields further dramatic performance boosts.

<p align="center">
  <img width="490" height="252" src="https://user-images.githubusercontent.com/31503875/98485687-313cbe00-2229-11eb-8537-dee46d79d63c.png"><br>
Figure 13. Results and relative improvements on different datasets. </br>
</p>
<br></br>

## 3.3 SVGA-Net: Sparse Voxel-Graph Attention Network for 3D Object Detection from Point Clouds
***
In this paper, researchers says the volumetric representations and the projection methods in previous works fail to establish the relationships between the local point sets. With this SVGA-Net, a novel end-to-end trainable network which mainly contains voxel-graph module and sparse-to-dense regression module to achieve comparable 3D detection tasks from raw LIDAR data[8].

### 3.3.1 Conclusion and Dataset
***
Researchers use KITTI 3D detection dataset. They reported that they have proposed a novel sparse voxel-graph attention network(SVGA-Net) for 3D Object Detection from raw Point Clouds.

<p align="center">
  <img width="1581" height="438" src="https://user-images.githubusercontent.com/31503875/98485723-8a0c5680-2229-11eb-9af0-c16e3f7a7d6c.png"><br>
Figure 14. Qualitative 3D detection results of SVGA-Net on the KITTI test set. The detected objects are shown with green 3D bounding boxes and the relative labels. The upper row in each image is the 3D object detection result projected onto the RGB image and the bottom is the result in the corresponding point clouds. </br>
</p>
<br></br>

# 4. 3D Object Detection for Self-Driving Cars
***

## 4.1 Dataset
***
We choose a dataset from the Lyft company. It is a total of 117 GB. The data split between training and testing. Dataset includes camera images and 3D point cloud. Dataset has been collected by Lyft ego vehicles which is a number of 10 cars. Each ego vehicles equipped with seven cameras and one LIDAR sensor. There are pre-labelled 55,000 3D annotations on objects. 
LIDAR sensors shoot lasers 360 degrees in order to identify patterns and get 3D spatial geometric information. LIDAR produces PCD with 216,000 points at 10 Hz.

## 4.2 Tools and Libraries
***
We decided to use Python language for training and visualize the dataset clearly. We plan to use our school CUDA  labs or Google Cloud Platform(GCD) for training and pre-processing of the dataset. For mislabelled data, we are planning to use CVAT and Scalabel which are browser based tools to annotate the data. Bash the command processor will be used to run python script over the remote server. 

# 5. REFERENCES
***
[1] A Survey on 3D Object Detection Methods for Autonomous Driving Applications: https://ieeexplore.ieee.org/document/8621614<br>
[2] Toyota Research Institute - Advanced Development(About)<br>
https://www.tri-ad.global/about/index<br>
[3] Argo AI: We're building self-driving technology you can trust.<br>
https://www.argo.ai/purpose/<br>
[4] Sensing requirements for an automated vehicle for highway and rural environments<br>
https://repository.tudelft.nl/islandora/object/uuid:2ae44ea2-e5e9-455c-8481-8284f8494e4e<br>
[5] Deep SCNN-based Real-time Object Detection for Self-driving Vehicles Using LiDAR Temporal Data<br>
https://arxiv.org/abs/1912.07906<br>
[6] Geiger, A., Lenz, P., Urtasun, R. (2012) “Are we ready for autonomous driving? the KITTI vision benchmark suite,” Proceedings of the IEEE conference on computer vision and pattern recognition (CVPR), 128.<br>
https://journals.sagepub.com/doi/full/10.1177/0278364913491297<br>
[7] Multi-column Deep Neural Networks for Image Classification<br>
https://arxiv.org/abs/1202.2745<br>
[8] SVGA-Net: Sparse Voxel-Graph Attention Network for 3D Object Detection from Point Clouds<br>
https://arxiv.org/abs/2006.04043<br>
