Welcome to the plane-based-registration wiki!

The registration framework's overall archeticure is shown in the picture below:
![overall.png](https://i.loli.net/2021/06/27/2yQHz8pdveiYcn4.png)

The code of major components of the system is available in code_planeExtractor.zip and code_registration.zip

A functional version to register LiDAR point clouds is available in Point_cloud_registration.zip. Follow the instructions of the readme.txt file contained in the zip file.

SLAM_pairwise.zip regBimModel.zip and regHololensModel.zip contains the program used to conduct the experiments described in the paper. Should one desires to perform similar experiments, follow the instructions in each readme.txt file. Due to size limit, the LiDAR point clouds are not uploaded here. You can skip the plane extraction step and use the files contained in Data_sample_PlaneSet.zip, which contains the representative plane sets of all 1187 LiDAR point clouds.

The whole thing is programmed in C programming language with no dependency on 3rd party library. The programs are designed for Windows 64-bit, some of the complicated functions might require GCC. (Not the basic point cloud registration, that one is already compiled and require no modification).

A LiDAR simulator is provided in LiDAR simulator.zip. Instructions are inside the readme.txt in that .zip file.
A plane extractor for surface-based 3D models utilizing the LiDAR simulator is in Plane_extraction_from_3D_model.zip.