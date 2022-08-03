Mesh grading refers to Mesh2HRTF specific remeshing algorithms for a head (and torso) mesh that can be used to speed up the numerical calculations if simulating HRTFs for a single ear. In this case, the elements sizes at the ear for which no HRTFs are calculated increased resulting in a mesh with fewer elements.


## Hybrid mesh grading using the Polygon Mesh Processing (PMP)
The remeshing is done based on the distance to the ear and the local mesh curvature. The code can be found in the [Mesh2Input folder](https://github.com/Any2HRTF/Mesh2HRTF/tree/master/mesh2hrtf/Mesh2Input/MeshManipulation) and details on the method are found in the paper [Curvature-adaptive mesh grading for numerical approximation of head-related transfer functions](https://www.researchgate.net/profile/Fabian-Brinkmann/publication/356264260_Curvature-adaptive_mesh_grading_for_numerical_approximation_of_head-related_transfer_functions/links/6193d2533068c54fa5f144db/Curvature-adaptive-mesh-grading-for-numerical-approximation-of-head-related-transfer-functions.pdf).

## Distance based mesh grading
In this case the remeshing is done only based on the distance to the ear. The above method slightly outperforms this initial remeshing approach and the remeshing is considerably faster. Here is how to use distance based mesh grading:

- Install all the dependencies and libraries from [OpenFlipper website](https://www.graphics.rwth-aachen.de/media/openflipper_static/Daily-Builds/Doc/Free/Developer/buildingOpenFlipper.html).
- Download the latest version of OpenFlipper (not the binary package in their website)
    $ git clone --recursive https://graphics.rwth-aachen.de:9000/OpenFlipper-Free/OpenFlipper-Free.git
- Copy the folder *PreProcessing/MeshGrading/DistanceBased* from the [Any2HRTF Pre-processing repository](https://github.com/Any2HRTF/PreProcessing/tree/main/MeshGrading/DistanceBased) into OpenFlipper-Free and then better change the folder name to Plugin-MeshGrading.
- Create the QT project according to OpenFlipper and all the plugin tools.
- Then you can start to build from the source using the terminal:

$ cd OpenFlipper-Free
$ qmake -project
$ cd ../
$ mkdir build
$ cd build
$ cmake -DCMAKE_BUILD_TYPE=Release ../OpenFlipper-Free
$ make -j8

After the building, you can open the OpenFlipper from the folder (build/Build/) and then use MeshGrading. Enjoy.