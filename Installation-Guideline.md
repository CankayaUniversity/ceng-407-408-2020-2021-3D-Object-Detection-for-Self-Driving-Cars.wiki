Welcome to the installation guide for the 3D Object Detection for Self Driving Cars.

Unfortunately installing necessary packages and dependencies are tough because of the necessary CMake, binary, and Cuda packages. Just missing one of the packages or dependency could cause to not properly run related codes, training models or 3D visualization tool.  

## Install

### 1. Clone code

```bash
git clone https://github.com/CankayaUniversity/ceng-407-408-2020-2021-3D-Object-Detection-for-Self-Driving-Cars.git
cd ./ceng-407-408-2020-2021-3D-Object-Detection-for-Self-Driving-Cars.git/second
```

### 2. Install dependence python packages
We highly recommend using the Anaconda package manager in order to handle packages in a friendly way.

```bash
conda create -n second python=3.6 -y
conda activate second
conda install pip pytorch=1.0 torchvision=0.2.2 -c pytorch -y
pip install -r requirements.txt
```

Follow instructions in [spconv](https://github.com/hankeceli/spconv) to install spconv and install cmake>=3.13.2

- ```mkdir -p thirdparty && cd $_```
- Use ```git clone https://github.com/hankeceli/spconv --recursive && cd spconv``` to clone the repository.
- Install boost headers to your system and include path, one way is using ```sudo apt-get install libboost-all-dev```
- Download CMake >= 3.13.2, then add CMake executables to PATH.
- Ensure you have installed pytorch 1.0+ in your environment, then run ```python setup.py bdist_wheel```
- Run ```pip install dist/*``` to install generated whl file.
- ```cd ../..```

If you want to train with fp16 mixed precision, you need to install [apex](https://github.com/NVIDIA/apex).

### 3. add ceng-407-408-2020-2021-3D-Object-Detection-for-Self-Driving-Cars/ to PYTHONPATH
- Run ```gedit ~/.bashrc``` into terminal.
- Copy and paste```export PYTHONPATH=/path/to/ceng-407-408-2020-2021-3D-Object-Detection-for-Self-Driving-Cars:$PYTHONPATH``` in the bottom of the bashrc file(Don't forget to switch /path/to by your .bashrc directory).

### 4. Download and prepare Lyft Perception Dataset

You can download Lyft's Perception Dataset from [here](https://self-driving.lyft.com/level5/perception/).

Dataset format:
```plain
└── LYFT_TRAINVAL_DATASET_ROOT
       ├── lidar         <-- lidar files
       ├── maps          <-- unused
       ├── images        <-- unused(It has used in 2D detection.)
       ├── data          <-- metadata and annotations
       └── v1.0-trainval <-- softlink to `3d-data`
```

Create a soft link to ```./3d-data/lyft``` directory.

```
!ln -s /path/to/lyft/train_images images
!ln -s /path/to/lyft/train_maps maps
!ln -s /path/to/lyft/train_lidar lidar
```

Some paths have to configure in order to work around properly. Below one is the example which locates under ```second/configs``` folder

```bash
train_input_reader: {
  ...
  database_sampler {
    database_info_path: "/path/to/dataset_dbinfos_train.pkl"
    ...
  }
  dataset: {
    dataset_class_name: "DATASET_NAME"
    kitti_info_path: "/path/to/dataset_infos_train.pkl"
    kitti_root_path: "DATASET_ROOT"
  }
}
```

### Pretrained models
You can download pre-trained models in [google drive](https://drive.google.com/file/d/1vHyKvL4tv3hT7OxL2lbAQXn4eoKP6uGh/view?usp=sharing).

## 3D Visualizing (mayavi based)
Please install followings:
- [mayavi](https://github.com/enthought/mayavi#installation)
- [Lyft dataset SDK](https://github.com/lyft/nuscenes-devkit/)

![snapshot](https://user-images.githubusercontent.com/31503875/119744748-52978b80-be95-11eb-9361-913a50b43883.png)
