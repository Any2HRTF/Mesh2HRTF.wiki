Here is an instruction for compiling OpenFlipper with the MeshGrading plugin  (The plugin cannot be installed as binary package)

- Install all the dependencies and libraries from OpenFlipper website, https://www.graphics.rwth-aachen.de/media/openflipper_static/Daily-Builds/Doc/Free/Developer/buildingOpenFlipper.html
- Download the latest version of OpenFlipper (not the binary package in their website)
    $ git clone --recursive https://graphics.rwth-aachen.de:9000/OpenFlipper-Free/OpenFlipper-Free.git
- Copy the MeshGrading folder (PreProcessing/MeshGrading(OpenFlipper)) into OpenFlipper-Free and then better change the folder name to Plugin-MeshGrading
- Create the QT project according to OpenFlipper and all the plugin tools.
- Then we can start to build from the source using the terminal:

$ cd OpenFlipper-Free
$ qmake -project
$ cd ../
$ mkdir build
$ cd build
$ cmake -DCMAKE_BUILD_TYPE=Release ../OpenFlipper-Free
$ make -j8

After the building, you can open the OpenFlipper from the folder (build/Build/) and then use MeshGrading. Enjoy.

[back](https://sourceforge.net/p/mesh2hrtf/wiki/Pre-Processing/)