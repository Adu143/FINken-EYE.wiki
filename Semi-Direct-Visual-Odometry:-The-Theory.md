
Forster et al. proposed semi-direct VO (SVO). Although the tracking is done by feature point matching, the mapping is done by the direct method. In contrast to feature-based methods, camera motion is estimated by minimizing photometric errors surrounding feature points. 

We chose this method for 2 main reasons. 

1. It is very light when compared to LSD-SLAM or ORB-SLAM and demands less computational requirements. 

2. While other algorithms worked better on the benchmark datasets, SVO works accurately for live camera feed 
at a consistent level. More about SVO and its theoritical aspects are described in the subsequent section.

### Visual Odometry 

Odometry is to estimate the sequential changes of sensor positions over time using sensors such as wheel encoder to acquire relative sensor movement. Visual odometry is the techinque that uses camera instead of sensors.

                                    vSLAM = VO + global map optimization 

Global map optimization in the mapping stage is the main difference between the two methods. In the Visual Odometry, the geometric consistency of a map is considered only in a small portion of a map or only relative camera motion is computed without mapping. While the global geometric consistency of a map is normally considered in vSLAM. Therefore, to build a geometrically consistent map, the global optimization is performed in the recent vSLAM algorithms.

Direct methods often suffer from low computational speed and consistency problems where established feature-based methods succeed well. Semi-direct VO (SVO) uses direct methods to track and triangulate pixels that are characterized by high image gradients but relies on proven feature-based methods for joint optimization of structure and motion [4]. The bundle adjustment problem in feature based methods is resolved here through three aspects to get good accuracy using BA and sparse feature correspondence .

1. Minimal feature drift while supporting long feature tracks 

2. Huge number of similar features spread in a single plane 

3. Mapping new features too ld landmark called loop closures.

![SVO Algorithm Flowchart] (![SVO Algorithm flowchart](https://image.slidesharecdn.com/finken-eyesvoslaminfinken-180215103829/95/finken-eye-visual-slambased-position-estimation-8-638.jpg?cb=1518692477)
Figure Explaination : The approach involves parallel threads for motion tracking and mapping. Motion tracking is divided into 3 steps : Sparse image alignment, relaxation and refinement.Sparse image alignment calculates the intensity difference of features that is related to the location of same 3D points. The next step relaxes the geometric constraint to get sub-pixel feature correspondence. The reprojection error is fine tuned by bundle adjustment. New depth filters are taken when a new keyframe is selected. When the filter’s uncertainty is very small, a new 3D point is put into the map and used for motion tracking estimation.

The algorithm is bootstrapped to obtain the pose of the first two keyframes and the initial map using the 5-point relative pose algorithm from (D. Nister. An efficient solution to the five-point relative pose problem. IEEE Trans. Pattern Anal. MachineIntell., 26(6):756–777, 2004) 

A patch size of 4×4 pixels is used for sparse image alignment and the estimation is stopped after convergence for 3 levels which is good enough and also saves processing time. Sparse image alignment algorithm is used to estimate frame to frame motion by minimizing the photometric error of features lying on corners and edges. A robust recursive Bayesian depth estimation is used to calculate the corresponding 3D points. 

While the depth at sparse feature locations in the image is assumed, the mapping thread estimates this depth for
newly detected features. Therefore, we assume that the camera poses are known from the motion estimation thread.
The depth at a single pixel is estimated from multiple observations by means of a recursive Bayesian depth filter. New depth filters are initialized at intensity corners and along gradient edges when the number of tracked features falls below some threshold and, therefore, a keyframe is selected. Every depth filter is associated to a reference keyframe r, where the initial depth uncertainty is initialized with a large value. 