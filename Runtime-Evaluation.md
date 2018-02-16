# Parameters that affect vSLAM performance 

There are certain parameters that when optimized give the best performance for a given environment. Having these parameters properly calibrated is very essential fora vSLAM system to get the best out of it. 

We list down a few parameters and take a look at their impact.

• **Rotation** : Disparities are not captured when the pure rotational motion happens.To solve this, either different projection models should be used or 3D point representation should be changed based on the type of camera motion. This is not a problem with stereo cameras.

• **Map Initialization** : A wide baseline is essential for accurate estimation. There-fore markers and known objects are used sometimes to get initial camera poses based on reference objects.

• **Estimating intrinsic camera parameters** : Camera parameters should be optimized for the environments and lighting adjustments and fed through a calibration file. Only a proper calibrated camera system can give efficient and reliable results.

• **Rolling shutter distortion** : An interpolation based approach is used to measurethe rolling shutter camera pose. Commercial cameras use rolling shutter since it is cheap but might cause distortion.•Scale Ambiguity : Monocular cameras may have the demerit of scale measurement errors which is not found with stereo cameras. Direct method vSLAMs often negate the effects of irregular scaling of monocular cameras.