The following tutorials show how to use Mesh2HRTF. If you are new to Mesh2HRTF it is recommended that you go through all of the tutorials before starting your own projects. There are five basic tutorials

[**Scattering from a rigid sphere**](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#scattering-from-a-rigid-sphere)

[**Radiation from an active vibrating element in a rigid sphere**](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#radiation-from-an-active-vibrating-element-in-a-rigid-sphere)

[**Simulations with non-rigid boundary conditions**](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#simulations-with-non-rigid-boundary-conditions)

[**HRTF tutorial**](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#hrtf-tutorial)

[**Scripting Mesh2HRTF**](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#scripting-mesh2hrtf)

<div id="rig-title"></div>

# Scattering from a rigid sphere

This tutorial covers the scattering from a rigid sphere due to a point source that radiates sound.

### Pre-processing

- Open [Blender](http://www.blender.org).
- Delete the box, to have an empty space (Leave the camera and the light. They are needed for saving images of your project).
<img src="https://user-images.githubusercontent.com/58219902/179222066-93b73636-8564-40f1-ab09-3def601ddec7.png" width="80%">

- Add an ico-sphere mesh (`Add -> Mesh -> Ico Sphere`).
<img src="https://user-images.githubusercontent.com/58219902/179222310-1aaa238f-aed9-4308-aed2-10e71f57a9ec.png" width="50%">

- In the *Add Ico Sphere* window at the bottom left, adjust the mesh settings to make sure the edge lengths are sufficiently small:
    + `Subdivisions: 6`
    + `Radius: 0.1 m`
    + `Location: X 0, Y 0, Z 0`
    + `Rotation: X 0°, Y 0°, Z 0°`
<img src="https://user-images.githubusercontent.com/58219902/179222642-f3dcea3d-29d0-45fe-9b43-63ce12679846.png" width="40%">

- Rename the *Icosphere* object to "Reference" (case-sensitive!).
<img src="https://user-images.githubusercontent.com/58219902/179223139-beb19233-ff08-44d5-85da-0d8163baf485.png" width="40%">

- If you are working on the *Radiation* tutorial, [go back](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#pre-processing-1).
- Add a point light that will give the position of the point source used in the numerical calculations (`Add -> Light -> Point`).
<img src="https://user-images.githubusercontent.com/58219902/179223442-e7ab730d-9fee-40d8-8fd1-40641cad79e4.png" width="50%">

- In the *Add Light* window at the bottom left, adjust the position:
    + `Location: X 0 m, Y 0.2 m, Z 0 m`
<img src="https://user-images.githubusercontent.com/58219902/179224644-310e71d4-6f45-4d7b-a00d-ea4ba381bec9.png" width="40%">

- Rename the *Point* object to "Point source" (case-sensitive!).
<img src="https://user-images.githubusercontent.com/58219902/179224846-dfd693ac-c90c-47df-817c-ee91968f1fb6.png" width="40%">

- If you are currently doing the 'Non-rigid boundary conditions' tutorial, [go back](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#pre-processing-2).
- If you are currently doing the 'Scripting Blender with Python' tutorial, [go back](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Scripting).

### Project export

Once the Mesh2HRTF project is prepared in Blender it has to be exported for the numerical calculation.
If you are currently doing the 'Scripting Blender' tutorial, [go back](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Scripting).

- Open the Mesh2HRTF Export Menu (`File -> Export -> Mesh2HRTF`). (If you cannot find the export option, go to the [[Installation]] section and follow the 'Mesh2Input' section.)
<img src="https://user-images.githubusercontent.com/58219902/179226171-6f20a33a-c78e-4c99-a36c-bae403285ab1.png" width="50%">

- Choose or create an export folder, e.g., */Users/JDoe/Simulations/RigidSpherePointSource*.

**CAUTION**: Before you click on `Export Mesh2HRTF` you have to adjust the following settings accordingly!

- The file name field at the bottom of the window must be empty, remove any default text such as "untitled".
- Adjust the export settings:
    + `Title: Scattering from a rigid sphere by a point source`
    + `BEM Method: ML-FMM BEM`
    + `Source Type: Point source`
    + `Pictures: False`
    + `Reference: False`
    + `Compute HRIRs: False`
    + `Unit: m`  
    + `c: 343.18`
    + `rho: 1.1839`
    + `Evaluation Grids Name: PlaneHorizontal`
    + `Materials Path(s): None`
    + `Min. frequency: 1000`
    + `Max. frequency: 16000`
    + `Frequencies: Step size`
    + `Value: 1000`

<img src="https://user-images.githubusercontent.com/58219902/179226340-6f4fcc2f-0615-4687-b824-50634a033a18.png" width="80%">

- Press `Export Mesh2HRTF`.

- A detailed description of all export parameters can be found [here](Mesh2HRTF_Export_Parameters).
- A detailed description of the project folder structure that is created by the export can be found [here](Mesh2HRTF_Project_Folder).
- More information on how to inspect and generate Evaluation grids can be found [here](Sampling_grids).
- For errors connected to the Object mesh created in the Blender scene, check [[Preparing_the_mesh]].

- If you are working on the 'Radiation' tutorial, [go back](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#project-export-1).
- If you are currently doing the 'Non-rigid boundary conditions' tutorial, [go back](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#project-export-2).
- If you are currently doing the 'HRTF' tutorial, [go back](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#project-export-3).

### Numerical calculation

In the folder */Users/JDoe/Simulations/RigidSpherePointSource/NumCalc/source_1* run the command `NumCalc` from a terminal. This will calculate the sound field for all frequencies using a single thread and might take a while.

-  Adding `>NumCalc.txt` to the command creates an additional log file.
-  Adding `2>NumCalcErr.txt` to the command creates an additional error log file, i.e. `NumCalc >NumCalc.txt 2>NumCalcErr.txt`.

**Note:** NumCalc can be parallelized to speed up the calculations. See [[NumCalc]] for more information.

**Note:** NumCalc saves the raw data in text files. For a detailed description of the created files, see [[Mesh2HRTF_Project_Folder]]

### Post-processing
- If you are doing the post-processing for the first time, follow the [installation](Installation) steps for Output2HRTF
- When all calculations are done go *output2hrtf* from the [Mesh2HRTF API](https://mesh2hrtf.readthedocs.io). e.g. using iPython
~~~
ipython
import mesh2hrtf as m2h
m2h.output2hrtf('path/to/YourProjectFolder')
~~~
- The following files are created in *YourProjectFolder/Output2HRTF*:
    -  *HRTF_EvaluationGridName.sofa*: the sound pressure at the evaluation grid nodes in the SOFA file format. For example use [sofar](https://sofar.readthedocs.io/en/stable/examples.html) to read data inside SOFA files and see [sofaconventions](https://sofaconventions.org) for more information on the SOFA file format.
    -   *HRIR_EvaluationGridName.sofa*: the impulse responses in at the evaluation grid nodes in the SOFA file format
    -   *ObjectMesh_Reference.npz* - the pressure on the 3D mesh as numpy arrays.
    -  *report_source_X.csv* - a log file for each source simulated in*NumCalc/source_x*, containing information about convergence and computation time for each frequency step. If known issues occurred, there will be a file *report_issues.txt*.

- To generate VTK files for visualization in Paraview, you need to run *output2vtk* from the [Mesh2HRTF API](https://mesh2hrtf.readthedocs.io) in a next step.
- The following files are created in *YourProjectFolder/Output2HRTF/Reference_vtk*:
    - *frequency_step_frequency index.vtk* - SPL values on  the object mesh for each frequency that was simulated in VTK format

- If you want to process or delete data from multiple Mesh2HRTF projects, you can use the functions `outputs2hrtfs` and `remove_outputs` from the [Mesh2HRTF API](https://mesh2hrtf.readthedocs.io).

- If you are currently doing the 'Non-rigid boundary conditions' tutorial, [go back](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#numerical-calculation-and-post-processing-1).
- If you are working on the 'HRTF' tutorial, [go back](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#numerical-calculation-and-post-processing-2).   

<div id="rig-visu"></div>

### Visualization

- Start [Paraview](http://www.paraview.org).
- Load the VTK-files. They are located in */Output2HRTF/Reference_vtk* within your project folder.
- When you click on `Apply` the visualization should look like this:

<img src="https://user-images.githubusercontent.com/58219902/179231584-3c841e7d-1f3c-4ad4-a7cb-fbb73d57c4ac.png" width="50%">

<div id="vib-title"></div>







# Radiation from an active vibrating element in a rigid sphere

This tutorial covers the usage of material definitions on a rigid sphere to define a volume velocity sound source (think of it as an vibrating element in the mesh) and calculate the resulting sound pressure distribution on the sphere.

### Pre-processing

- Prepare a Blender project and add an ico-sphere mesh as in [the first tutorial](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#pre-processing).
- Switch *Viewport Shading* to *Material Preview Mode*.
<img src="https://user-images.githubusercontent.com/58219902/179249230-a140bee2-2f38-47ba-9e8d-d50b1a4d0b51.png" width="50%">

- Select the ico-sphere and go to the *Materials* panel.
<img src="https://user-images.githubusercontent.com/58219902/179249338-94995e05-634a-49b1-9b54-742b18a7905e.png" width="50%">

- Add three materials ("Skin", "Left ear", "Right ear" - warning: case-sensitive!). For each:
    + Add a *Material Slot*.
    + Add a new *Material*.
    + Name it accordingly.
    + Assign a *Base Color* in the *Surface* section of the *Materials* panel.
<img src="https://user-images.githubusercontent.com/58219902/179249523-1e0d096b-44dd-4fd0-831e-f3c1938185a1.png" width="60%">

The complete materials list looks like this:
<img src="https://user-images.githubusercontent.com/58219902/179249674-f2b3d839-b33d-441e-9882-e06d4d29717a.png" width="80%">

- Switch the top panel to *Edit mode* (`3D View: Object Mode -> Edit mode` or `Tab`).
<img src="https://user-images.githubusercontent.com/58219902/179249798-6c65d62b-d79d-4170-8a32-dea6293dffb8.png" width="40%">

- Define all elements as *Skin* and one single element as *Left ear*:
    + Select all elements (press 'A').
<img src="https://user-images.githubusercontent.com/58219902/179249942-8f7de791-cf71-4cfa-b938-f9f2843d252c.png" width="80%">

    + Assign the material *Skin* to all (should already be the case by default if you defined that material first).
    + If you are currently doing the 'Non-rigid boundary conditions' tutorial, [go back](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#pre-processing-2).
    + Switch to *Face Select*.
<img src="https://user-images.githubusercontent.com/58219902/179250085-507423c8-e07d-4c66-8b46-0459a6bf4df9.png" width="60%">

    + If you are currently doing the 'HRTF' tutorial, [go back](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#pre-processing-3).
    +  Select a single element.
<img src="https://user-images.githubusercontent.com/58219902/179250224-33a5cee6-8c45-4590-b90c-1aab44aa310c.png" width="80%">

    + Assign the material *Left ear* to this element.
<img src="https://user-images.githubusercontent.com/58219902/179250310-dca6edef-9669-47b5-a5ff-8d4fb65c53da.png" width="80%">


### Project export

- Follow the steps in [the first tutorial](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#project-export), but using the following export settings:
    + `Title: Radiation from an active vibrating element in a sphere`
    + `BEM Method: ML-FMM BEM`
    + `Source Type: Left ear`
    + `Pictures: False`
    + `Reference: False`
    + `Compute HRIRs: False`
    + `Unit: m`  
    + `c: 343.18`
    + `rho: 1.1839`
    + `Evaluation Grids Name: ARI`
    + `Materials Path(s): None`
    + `Min. frequency: 1000`
    + `Max. frequency: 16000`
    + `Frequencies: Step size`
    + `Value: 1000`

<img src="https://user-images.githubusercontent.com/58219902/179250495-957b7e9c-e6cf-4e7e-b32c-789871d11823.png" width="80%">


<div id="vib-num-calc"></div>
<div id="vib-post-proc"></div>

### Numerical Calculation and Post-Processing

- Follow the steps in [the first tutorial](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#numerical-calculation) and [the first tutorial](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#post-processing).

<div id="vib-visu"></div>

### Visualization

- Start [Paraview](http://www.paraview.org).
- Load the VTK-files. They are located in */Output2HRTF/Reference_vtk* within your project folder.
- When you click on `Apply` the visualization should look like this:
<img src="https://user-images.githubusercontent.com/58219902/179250629-0d566efb-ad09-4821-bf1b-dd00981bdbe2.png" width="50%">









<div id="soft-title"></div>

# Simulations with non-rigid boundary conditions
This tutorial introduces the use of materials to define admittance boundary conditions.

### Pre-processing

- Follow the steps in [the first tutorial](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#pre-processing) to create an Icosphere and a Light Point source in Blender (remember to name them correctly!)
    + except the Light has the following coordinates:`Location: X 0 m, Y 0.5 m, Z 0 m`
<img src="https://user-images.githubusercontent.com/58219902/179251575-ed9baa2b-0d73-485a-88df-9ef9135830ec.png" width="30%">

- Similar to the Material definition of [the second tutorial](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#pre-processing-1)
    + Add a material named "ExampleAdmittance" (case-sensitive!).
    + Assign it to the entire Ico Sphere.
[[img src=boundary_02_material.png width="30%"]]
<img src="https://user-images.githubusercontent.com/58219902/179251945-8d2eaf5e-e7d6-42fc-af8d-aba08430c44c.png" width="30%">
 
This workflow can be used to assign arbitrary materials to a mesh and material data can be written with the function `write_boundary_condition` from the [Mesh2HRTF API](Mesh2HRTF_API).

### Project export

- Follow the steps in [the first tutorial](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#project-export), but using the following export settings:
    + `Title: Non-rigid boundary conditions`
    + `BEM Method: ML-FMM BEM`
    + `Source Type: Point source`
    + `Pictures: False`
    + `Reference: False`
    + `Compute HRIRs: False`
    + `Unit: m`  
    + `c: 343.18`
    + `rho: 1.1839`
    + `Evaluation Grids Name: PlaneHorizontal`
    + `Materials Path(s): None`
    + `Min. frequency: 2000`
    + `Max. frequency: 2001`
    + `Frequencies: Step size`
    + `Value: 1`

<img src="https://user-images.githubusercontent.com/58219902/179252418-e4775319-334a-47de-8428-5ae2748cf38a.png" width="80%">

### Numerical Calculation and Post-Processing

- Follow the steps in [the first tutorial](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#numerical-calculation) and [the first tutorial](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#post-processing).

<div id="soft-visu"></div>

### Visualization

- Start [Paraview](http://www.paraview.org).
- Load the VTK-files. They are located in */Output2HRTF/Reference_vtk* within your project folder.
- When you click on `Apply` the visualization should look like this:
<img src="https://user-images.githubusercontent.com/58219902/179252566-81545f58-e649-4cf8-b60b-f3a0e0324182.png" width="50%">





<div id="hrtf-title"></div>

# HRTF tutorial
This tutorial covers the calculation of a head-related transfer function based on a head-shaped mesh and a volume velocity sources at the blocked ear channel entrances. 

### Pre-processing
- Open this [blender project](https://pyfar.org/wp-content/uploads/mesh2hrtf_files/unix_tutorials_hrtf.blend).
<img src="https://user-images.githubusercontent.com/58219902/179254850-d614aad1-d3d8-4692-b2d1-d8d3bc18d6d7.png" width="40%">


- Check if *Rotation* and *Location* are all set to `0` and *Scale*  set to `1`.
<img src="https://user-images.githubusercontent.com/58219902/179299018-68c11888-5e74-4215-8ff6-d48e316158d1.png" width="30%">

- Check whether the ear canal is placed on the y-axis (or Frankfurt Plane).
<img src="https://user-images.githubusercontent.com/58219902/179299028-d4a4aa12-44b4-448a-a351-a65194a34b2e.png" width="60%">

- Rename the object to "Reference".
<img src="https://user-images.githubusercontent.com/58219902/179299174-4c21eff4-277e-4691-ac7e-d97b9c596b36.png" width="30%">

- Add three materials, switch to *Edit mode*, assign the *Skin* material to all elements and switch to *Face Select* as in [the second tutorial](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#pre-processing-1).

- Assign the materials *Left ear* and *Right ear* to elements within the ear canal. These will represent the microphones.
<img src="https://user-images.githubusercontent.com/58219902/179299194-ca4e475b-d0e4-4b43-8888-8f13ecc27696.png" width="80%">
<img src="https://user-images.githubusercontent.com/58219902/179299208-9bcd821f-5794-44fb-b04f-4a22e272e383.png" width="80%">

- Switch back to *Object Mode* (`3D View: Edit mode -> Object Mode` or `Tab`).

### Project export

- Follow the steps in [the first tutorial](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#project-export), but using the following export settings:
    + `Title: Uniform HRTF Calculation`
    + `BEM Method: ML-FMM BEM`
    + `Source Type: Both ears`
    + `Pictures: False`
    +  `Reference: True`
    + `Compute HRIRs: True`
    + `c: 343.18`
    + `rho: 1.1839`
    + `Unit: mm`
    + `Evaluation Grids: ARI`
    + `Materials Path(s): None`
    + `Min. frequency: 100`
    + `Max. frequency: 16000`
    + `Frequencies: Step size`
    + `Value: 100`

<img src="https://user-images.githubusercontent.com/58219902/179299421-74c88d79-8737-4e26-b0d1-50853ab198c8.png" width="80%">

### Numerical Calculation and Post-Processing

- Follow the steps in [the first tutorial](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#numerical-calculation) and [the first tutorial](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#post-processing).
- You can now use the `inspect_sofa_files` function in the [Mesh2HRTF API (only available in Python)](Mesh2HRTF API) to plot HRTFs for different angles.
- An example script to run would be:

```Python
import mesh2hrtf

folder = '/path/to/your/project/folder'
mesh2hrtf.inspect_sofa_files(folder, pattern=None, atol=0.1, plot=None, savedir=None)
```

- this generates the following .pdf plot in the */Output2HRTF* subfolder of your project:

<img src="https://user-images.githubusercontent.com/58219902/179299686-dfd1d1c4-123f-4815-8398-b6fa0907b507.png" width="95%">
<img src="https://user-images.githubusercontent.com/58219902/179299694-2afdd641-da7d-4824-9963-1d2e0b234619.png" width="60%">

**Alternative: Post-processing in MATLAB**
- Navigate to the */Output2HRTF* folder in your project folder in Matlab.
- Now  you can use the SOFA Matlab API to plot the HRTF using these instructions:

```
your_variable = SOFAload('HRTF_ARI.sofa');
SOFAplotHRTF(your_variable, 'mode');
```

The following image shows the energy time curve in the horzontal pane (`mode = EtcHorizontal`):

<img src="https://user-images.githubusercontent.com/58219902/179300015-d756d5e7-fb4e-4f24-9deb-202cf256efb9.png" width="50%">


**WARNING: Using 'HRTF_ARI.sofa' with `SOFAplotHRTF` and `SOFAconvertConventions` results in time reversed HRIRs (as above). We recommend to use the `Compute HRIRs` option during the project export in Blender and directly pass 'HRIR_ARI.sofa' to these functions.**
