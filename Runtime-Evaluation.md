# Parameters that affect vSLAM performance 

There are certain parameters that when optimized give the best performance for a given environment. Having these parameters properly calibrated is very essential fora vSLAM system to get the best out of it. 

We list down a few parameters and take a look at their impact.

• **Rotation** : Disparities are not captured when the pure rotational motion happens.To solve this, either different projection models should be used or 3D point representation should be changed based on the type of camera motion. This is not a problem with stereo cameras.

• **Map Initialization** : A wide baseline is essential for accurate estimation. There-fore markers and known objects are used sometimes to get initial camera poses based on reference objects.

• **Estimating intrinsic camera parameters** : Camera parameters should be optimized for the environments and lighting adjustments and fed through a calibration file. Only a proper calibrated camera system can give efficient and reliable results.

• **Rolling shutter distortion** : An interpolation based approach is used to measurethe rolling shutter camera pose. Commercial cameras use rolling shutter since it is cheap but might cause distortion.•Scale Ambiguity : Monocular cameras may have the demerit of scale measurement errors which is not found with stereo cameras. Direct method vSLAMs often negate the effects of irregular scaling of monocular cameras.

![Screen Capture of SVO on RViz](https://i.imgur.com/KeptYYM.jpg)

We evaluated SVO against other vSLAM algorithms based on 3 main parameters

1. Efficiency : Since there is no feature extraction, SVO extracts features only from selected keyframes on a parallel thread. Therefore it results in High Frame rate and thereby better performance. Sparse Image Alignment algorithm reduces the computation time significantly. Once extracted, a direct method is used to track features from frame to frame with sub-pixel precision. Apart from well localized corner features, the proposed approach allows tracking any pixel with non-zero intensity gradient.

2. Accuracy : There are two run configurations based on the utility of the application. If Accurate configurations are used, we observe that there will be a slight delay in processing (2.5ms). Fast configuration  which are suitable for micro-aerial vehicles performs only refinement step for the latest camera pose thereby allowing higher frame rates. 

3. Robustness : SVO performs better when higher frame rates are used in contrast to other algorithms. (between 40-60 frames per second) A further advantage of SVO is that the algorithm starts directly with an optimization. Data association in sparse image alignment is directly given by the geometry of the problem and therefore, no RANSAC is required as it is typical in feature-based approaches.  