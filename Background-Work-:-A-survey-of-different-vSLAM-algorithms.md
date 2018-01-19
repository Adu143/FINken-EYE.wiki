There are different vSLAM algorithms based on feature extraction, direct methods and for different camera types like monocular, stereo and so on.

**vSLAM** 
The different elements of vSLAM are
1. Initialisation 
2. Tracking
3. Mapping 
4. Relocalisation 
5. Global Optimisation

To start vSLAM, it is necessary to define a certain coordinate system for camera pose estimation and 3D reconstruction in an unknown environment. Therefore, in the initialization, the global coordinate system should first be defined, and a part of the environment is reconstructed as an initial map in the global coordinate system. After the initialization, tracking and mapping are performed to continuously estimate camera poses. In the tracking, the reconstructed map is tracked in the image to estimate the camera pose of the image with respect to the map. In order to do this, 2D–3D correspondences between the image and the map are first obtained from feature matching or feature tracking in the image. Then, the camera pose is computed from the correspondences by solving the Perspective-n-Point (PnP) problem. 

The relocalization is required when the tracking is failed due to fast camera motion or some disturbances. In this case, it is necessary to compute the camera pose with respect to the map again. Therefore, this process is called “relocalization.” This feature addresses the 'kidnapped robot' problems usually common in robotic systems.

The map generally includes accumulative estimation error according to the distance of camera movement. In order to suppress the error, the global map optimization is normally performed. In this process, the map is refined by considering the consistency of whole map information. When a map is revisited such that a starting region is captured again after some camera movement, reference information that represents the accumulative error from the beginning to the present can be computed. Then, a loop constraint from the reference information is used as a constraint to suppress the error in the global optimization.

Different vSLAM algorithms employ different ways to achieve the above listed elements of the framework.And these different methods are responsible for varied performance, advantages and limitations.


**Visual Odometry** : Odometry is to estimate the sequential changes of sensor positions over time using sensors such as wheel encoder to acquire relative sensor movement. Visual odometry is the techinque that uses camera instead of sensors. 

                          **vSLAM = VO + global map optimization**

The main difference between these two techniques is global map optimization in the mapping. In the VO, the geometric consistency of a map is considered only in a small portion of a map or only relative camera motion is computed without mapping. On the other hand, in the vSLAM, the global geometric consistency of a map is normally considered. Therefore, to build a geometrically consistent map, the global optimization is performed in the recent vSLAM algorithms.

### Feature Based Methods : MonoSLAM & PTAM
#### MonoSLAM 
Map initialization is done by using a known object.
Camera motion and 3D positions of feature points are estimated using EKF.

**Problem** : In large environments, the size of a state vector becomes large because the number of feature points is large. In this case, it is difficult to achieve real-time computation.

#### PTAM 

In PTAM, the tracking and mapping are split into different threads and are executed in parallel. Main features of PTAM are 

Map initialization is done by the five-point algorithm [28].

Camera poses are estimated from matched feature points between map points and the input image.

3D positions of feature points are estimated by triangulation, and estimated 3D positions are optimized by BA.

The tracking process is recovered by a randomized tree-based searching

PTAM uses BA based approach which is better than EKF based approach of MonoSLAM because it can simply handle more number of points.

Direct Methods : DTAM, LSD and SVO 

DTAM : The tracking is done by comparing the input image with synthetic view images generated from the reconstructed map. This is simply equivalent to registration between an image and the 3D model of a map and is efficiently implemented on GPU in DTAM. DTAM is composed of the following three components.

    Map initialization is done by the stereo measurement.

    Camera motion is estimated by synthetic view generation from the reconstructed map.

    Depth information is estimated for every pixels by using multi-baseline stereo, and then, it is optimized by considering space continuity.

LSD : In this method, reconstruction targets are limited to areas which have intensity gradient compared to DTAM which reconstructs full areas. This means that it ignores textureless areas because it is difficult to estimate accurate depth information from images. In the mapping, random values are first set as initial depth values for each pixels, and then, these values are optimized based on photometric consistency. Since this method does not consider the geometric consistency of the whole map, this method is called visual odometry.

LSD-SLAM is composed of the following four components.

    Random values are set as an initial depth value for each pixel.

    Camera motion is estimated by synthetic view generation from the reconstructed map.

    Reconstructed areas are limited to high-intensity gradient areas.

    7 DoF pose-graph optimization is employed to obtain geometrically consistent map.

SVO : Forster et al. proposed semi-direct VO (SVO) [51]. Although the tracking is done by feature point matching, the mapping is done by the direct method. In contrast to feature-based methods, camera motion is estimated by minimizing photometric errors surrounding feature points. 

Stereo vs Monocular Cameras
By using RGB-D cameras, 3D structure of the environment with its texture information can be obtained directly. In addition, in contrast to monocular vSLAM algorithms, the scale of the coordinate system is known because 3D structure can be acquired in the metric space.


Comparison Table : 


Parameters that affect performance :
Rotation 
Map Initialisation
Estimating intrinsic camera parameters
Rolling shutter distortion
Scale Ambiguity


***

***
