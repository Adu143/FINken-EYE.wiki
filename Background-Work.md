# SLAM

In robotic mapping and navigation, simultaneous localization and mapping (SLAM) is the computational problem of constructing or updating a map of an unknown environment while simultaneously keeping track of an agent's location within it.

# Classification of Visual SLAM techniques

There are different vSLAM algorithms based on feature extraction, direct methods and for different camera types like monocular, stereo and so on. This section describes the various methods and approaches used to achieve vSLAM. This also serves as a survey for comparision among different methods so that the user can choose based on the application he is aiming to use vSLAM in and performance requirements and compromises that he/she may have to do.

### Feature Based Methods
#### 1. MonoSLAM 
MonoSLAM is considered as a representative method in filter-based vSLAM algorithms. In MonoSLAM, camera motion and 3D structure of an unknown environment are simultaneously estimated using an extended Kalman filter (EKF).MonoSLAM is composed of the following components. 
* Map initialization is done by using a known object.
* Camera motion and 3D positions of feature points are estimated using EKF.

**Problem** : In large environments, the size of a state vector becomes large because the number of feature points is large. In this case, it is difficult to achieve real-time computation.

#### 2. PTAM 

In PTAM, the tracking and mapping are split into different threads and are executed in parallel. Main features of PTAM are 

* Map initialization is done by the five-point algorithm.
* Camera poses are estimated from matched feature points between map points and the input image.
* 3D positions of feature points are estimated by triangulation, and estimated 3D positions are optimized by BA.The tracking process is recovered by a randomized tree-based searching

PTAM uses BA based approach which is better than EKF based approach of MonoSLAM because it can simply handle more number of points.

#### 3. ORB SLAM
Developed by Raul Mur-Artal et. al, ORB-SLAM is a real-time SLAM library for Monocular, Stereo and RGB-D cameras that computes the camera trajectory and a sparse 3D reconstruction (in the stereo and RGB-D case with true scale). It is able to detect loops and relocalize the camera in real time. In ORB-SLAM, same features are used for all tasks: tracking, mapping, relocalization  and  loop  closing. 
 
### Direct Methods : DTAM, LSD and SVO 

#### 1. DTAM 

The tracking is done by comparing the input image with synthetic view images generated from the reconstructed map. This is simply equivalent to registration between an image and the 3D model of a map and is efficiently implemented on GPU in DTAM. DTAM is composed of the following three components.

* Map initialization is done by the stereo measurement.
* Camera motion is estimated by synthetic view generation from the reconstructed map.
* Depth information is estimated for every pixels by using multi-baseline stereo, and then, it is optimized by considering space continuity.

#### 2. LSD 

In this method, reconstruction targets are limited to areas which have intensity gradient compared to DTAM which reconstructs full areas. This means that it ignores textureless areas because it is difficult to estimate accurate depth information from images. In the mapping, random values are first set as initial depth values for each pixels, and then, these values are optimized based on photometric consistency. Since this method does not consider the geometric consistency of the whole map, this method is called visual odometry.

LSD-SLAM is composed of the following four components.

* Random values are set as an initial depth value for each pixel.
* Camera motion is estimated by synthetic view generation from the reconstructed map.
* Reconstructed areas are limited to high-intensity gradient areas.
* 7 DoF pose-graph optimization is employed to obtain geometrically consistent map.

### 3. SVO 
Forster et al. proposed semi-direct VO (SVO). Although the tracking is done by feature point matching, the mapping is done by the direct method. In contrast to feature-based methods, camera motion is estimated by minimizing photometric errors surrounding feature points. 

### Stereo vs Monocular Cameras
By using RGB-D cameras, 3D structure of the environment with its texture information can be obtained directly. In addition, in contrast to monocular vSLAM algorithms, the scale of the coordinate system is known because 3D structure can be acquired in the metric space.

### Comparison Table : 


### Parameters that affect performance :

* Rotation 
* Map Initialisation
* Estimating intrinsic camera parameters
* Rolling shutter distortion
* Scale Ambiguity
