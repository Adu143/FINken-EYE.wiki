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


***

***
