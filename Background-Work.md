# SLAM

SLAM is simultaneous localization and mapping, a method for estimating sensormotion and restructuring structure in an unknown environment. SLAM which usescameras instead of sensors is referred as vSLAM. vSLAM is a hot topic of researchin the field of computer vision, augmented reality and robotics in the recent years.To achieve full autonomy,a robot must possess the ability to explore its environmentwithout user-intervention, build a reliable map, and localize itself in the map [1].vSLAM based applications are used in 3D modelling, AR based visualization andautonomous vehicles(UAV) in robotics.

# Classification of Visual SLAM techniques

The distinctive components of vSLAM are :
• Initialisation
• Tracking
• Mapping 
• Relocalisation
• Global map optimisation

    To start vSLAM, it is vital to define a certain coordinate system for camera pose estimation and 3D reconstruction in previously unknown environment.Therefore,in the initialization, the global coordinate system should first be defined, and apart of the environment is reconstructed as an initial map in the global coordinate system [2]. Followed by initialization, camera pose is estimated by continuous tracking and mapping. Tracking involves reconstructing the map in the image to estimate the camera pose of the image with respect to the map. To achieve this, 2D–3D associations between the image and the map are first made from feature matching from the image. Camera pose is then computed from the correspondences by solving the Perspective-n-Point (PnP) problem. 

The re-localization is useful when the tracking is failed due to fast camera motion or disturbances[2]. In this case, it is necessary to compute the camera pose with respect to the map again. This process is called “re-localization.” This feature addresses the’kidnapped robot’ problems usually common in robotic systems.

The map generally includes accumulative estimation error according to the distance of camera movement. In order to suppress the error, the global map optimization is normally performed. In this process, the map is refined by considering the consistency of whole map information. When a map is revisited such that a starting region is 3
captured again after some camera movement, reference information that represents the accumulative error from the beginning to the present can be computed [2]. Then,a loop constraint from the reference information is used as a constraint to suppress the error in the global optimization.

Different vSLAM algorithms employ different ways to achieve the above listed elements of the framework. And these different methods are responsible for varied performance, advantages and limitations.

#2.2 Parameters that affect vSLAM performance. 

There are certain parameters that when optimized give the best performance for a given environment. Having these parameters properly calibrated is very essential fora vSLAM system to get the best out of it. We list down a few parameters and take a look at their impact.•Rotation : Disparities are not captured when the pure rotational motion happens.To solve this, either different projection models should be used or 3D point representation should be changed based on the type of camera motion. This is not a problem with stereo cameras.

•Map Initialisation : A wide baseline is essential for accurate estimation. There-fore markers and known objects are used sometimes to get initial camera poses based on reference objects.

•Estimating intrinsic camera parameters : Camera parameters should be optimized for the environments and lighting adjustments and fed through a calibration file. Only a proper calibrated camera system can give efficient and reliable results.

•Rolling shutter distortion : An interpolation based approach is used to measurethe rolling shutter camera pose. Commercial cameras use rolling shutter since it is cheap but might cause distortion.•Scale Ambiguity : Monocular cameras may have the demerit of scale measurement errors which is not found with stereo cameras. Direct method vSLAMs often negate the effects of irregular scaling of monocular cameras.
