# A survey of different vSLAM algorithms

There are different vSLAM algorithms based on feature extraction, direct methods and for different camera types like monocular, stereo and so on. This section describes the various methods and approaches used to achieve vSLAM. This also serves as a survey for comparision among different methods so that the user can choose based on the application he is aiming to use vSLAM in and performance requirements and compromises that he/she may have to do.

## Feature Based Methods
### 1. MonoSLAM 

MonoSLAM is considered as a representative method in filter-based vSLAMalgorithms. In MonoSLAM, camera motion and 3D structure of an unknown environment are simultaneously estimated using an extended Kalman filter(EKF) [2]. MonoSLAM is composed of the following components.

• Map initialization is done by using a known object.

• Camera motion and 3D positions of feature points are estimated using EKF.

#### Problem  
In large environments, the size of a state vector becomes large because the number of feature points is large. In this case, it is difficult to achieve real-time computation that is cost-effective.

### 2. PTAM 
In PTAM, the tracking and mapping are split into different threads and are executed in parallel. Main features of PTAM are

• Map initialization is done by the five-point algorithm.

• Camera poses are estimated from matched feature points between map points and the input image.

• 3D positions of feature points are estimated by triangulation, and estimated 3D positions are optimized by BA.The tracking process is recovered by a randomized tree-based searching 

• PTAM uses Bundle Adjustment based approach which is better than EKF based approach of MonoSLAM because it can simply handle more number of points. [5]

### 3. ORB SLAM

Developed by Raul Mur-Artal et. al, ORB-SLAM is a real-time SLAM library for Monocular, Stereo and RGB-D cameras that computes the camera trajectory and a sparse 3D reconstruction (in the stereo and RGB-D case with true scale)[3]. It can detect loops and re-localize the camera in real time. The advantage of ORB-SLAM is that the same features are used for all tasks: tracking,mapping, re-localization and loop closing. ORB SLAM is based on PTAM,currently considered as the best algorithm for vSLAM which is based on feature extraction. Like PTAM, ORB SLAM also depends on BA for the backend process and along with a strong network configuration of keyframes and points it produces accurate results.

The demerit of ORB SLAM is that since it is based on feature based extraction,to create a dense map of an environment, it requires relatively higher number of features than, direct method based SLAM algorithms like LSD-SLAM. The accuracy of the system can be improved by including more points which arenot seen with enough parallax. Therefore, the ORB-SLAM sparse map can bean excellent initial guess and skeleton, on top of which a dense and accurate map of the scene can be built.For our setup, the ORB SLAM fared very well with the TUM RGB Dataset while with the live camera for the indoor enviroments, we faced huge lags andsystem performance issues. 

## Direct Methods

### 1. DTAM

This method is similar to PTAM except that it involves direct method for tracking features instead of EKF based filters. The tracking is done by comparing the input image with synthetic view images generated from the reconstructed map. This is simply equivalent to registration between an image and the 3D model of a map and is efficiently implemented on GPU in DTAM [2]. DTAM is composed of the following three components.

• Map initialization is done by the stereo measurement.•Camera motion is estimated by synthetic view generation from the reconstructed map.

• Depth information is estimated for every pixels by using multi-baseline stereo, and then, it is optimized by considering space continuity.[6]

We did not try this algorithm since we found LSD-SLAM to be better when it comes to direct approaches.

### 2. LSD Large Scale Direct SLAM

In this method, reconstruction targets are limited to areas which have intensity gradient compared to DTAM which reconstructs full areas. This means that it ignores texture less areas because it is difficult to estimate accurate depth information from images. In the mapping, random values are first set as initial depth values for each pixels, and then, these values are optimized based on photometric consistency. Since this method does not consider the geometric consistency of the whole map, this method is called visual odometry. LSD-SLAM is composed of the following four components.

• Random values are set as an initial depth value for each pixel.

• Camera motion is estimated by synthetic view generation from the reconstructed map.

• Reconstructed areas are limited to high-intensity gradient areas.

• 7 DoF pose-graph optimization is employed to obtain geometrically consistent map.Apart from the pure odometries, LSD SLAM maintains and tracks on a globalmap of the environment, which contains a pose-graph of keyframes with corre-sponding probabilistic semi-dense depth maps. 

This is the most accurate SLAM algorithm based on direct method but for the odroid hardware, this algorithm was a heavy baggage both in terms of compilation and real time runs. However,on the laptops LSD-SLAM worked better and proved to be more reliable and consistent for RGB dataset.

### 3. SVO Semi-Visual Odometry 

Forster et al. proposed semi-direct VO (SVO). Although the tracking is done by feature point matching, the mapping is done by the direct method. In contrast to feature-based methods, camera motion is estimated by minimizing photometric errors surrounding feature points. 

We chose this method for 2 main reasons. 

1. It is very light when compared to LSD-SLAM or ORB-SLAM and demands less computational requirements. 

2. While other algorithms worked better on the benchmark datasets, SVO works accurately for live camera feed 
at a consistent level. More about SVO and its theoritical aspects are described in the subsequent section.

### Visual Odometry 

Odometry is to estimate the sequential changes of sensor positions over time using sensors such as wheel encoder to acquire relative sensor movement. Visual odometry is the techinque that uses camera instead of sensors.

                                    vSLAM = VO + global map optimization 

Global map optimization in the mapping stage is the main difference between the two methods. In the Visual Odometry, the geometric consistency of a map is considered only in a small portion of a map or only relative camera motion is computed without mapping. While the global geometric consistency of a map is normally considered in vSLAM. Therefore, to build a geometrically consistent map, the global optimization is performed in the recent vSLAM algorithms.

### Stereo vs Monocular Cameras 

By using RGB-D cameras, 3D structure of the environment with its texture information can be obtained directly. In addition, in contrast to monocular vSLAM algorithms, the scale of the coordinate system is known because 3D structure can be acquired in the metric space. 