Direct methods often suffer from low computational speed and consistency problems where established feature-based methods succeed well. Semi-direct VO (SVO) uses direct methods to track and triangulate pixels that are characterized by high image gradients but relies on proven feature-based methods for joint optimization of structure and motion [4]. The bundle adjustment problem in feature based methods is resolved here through three aspects to get good accuracy using BA and sparse feature correspondence .

1. Minimal feature drift while supporting long feature tracks 

2.huge number of similar features spread in a single plane 

3. mapping new features too ld landmark called loop closures.

Figure Explaination : The approach involves parallel threads for motion tracking and mapping. Motion tracking is divided into 3 steps : Sparse image alignment, relaxation and refinement.Sparse image alignment calculates the intensity difference of features that is related to the location of same 3D points. The next step relaxes the geometric constraint to get sub-pixel feature correspondence. The reprojection error is fine tuned by bundle adjustment. New depth filters are taken when a new keyframe is selected. When the filter’s uncertainty is very small, a new 3D point is put into the map and used for motion tracking estimation.

The algorithm is bootstrapped to obtain the pose of the first two keyframes and the initial map using the 5-point relative pose algorithm from (D. Nister. An efficient solution to the five-point relative pose problem. IEEE Trans. Pattern Anal. MachineIntell., 26(6):756–777, 2004) 

A patch size of 4×4 pixels is used for sparse image alignment and the estimation is stopped after convergence for 3 levels which is good enough and also saves processing time. 