The following tutorials show how to use Mesh2HRTF. If you are new to Mesh2HRTF it is recommended that you go through all of the tutorials before starting your own projects. 

<div id="rig-title"></div>

## Scattering from a rigid sphere

This tutorial covers the scattering from a rigid sphere due to a point source that radiates sound.

<div id="rig-pre-proc"></div>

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

- If you are working on the *Radiation* tutorial, [go back](#vib-pre-proc).
- Add a point light that will give the position of the point source used in the numerical calculations (`Add -> Light -> Point`).
<img src="https://user-images.githubusercontent.com/58219902/179223442-e7ab730d-9fee-40d8-8fd1-40641cad79e4.png" width="50%">

- In the *Add Light* window at the bottom left, adjust the position:
    + `Location: X 0 m, Y 0.2 m, Z 0 m`
<img src="https://user-images.githubusercontent.com/58219902/179224644-310e71d4-6f45-4d7b-a00d-ea4ba381bec9.png" width="40%">

- Rename the *Point* object to "Point source" (case-sensitive!).
<img src="https://user-images.githubusercontent.com/58219902/179224846-dfd693ac-c90c-47df-817c-ee91968f1fb6.png" width="40%">

- If you are currently doing the 'Non-rigid boundary conditions' tutorial, [go back](#soft-pre-proc).
- If you are currently doing the 'Scripting Blender with Python' tutorial, [go back](#script-title).

<div id="rig-proj-exp"></div>

### Project export

Once the Mesh2HRTF project is prepared in Blender it has to be exported for the numerical calculation.
If you are currently doing the 'Scripting Blender' tutorial, [go back](#script-title).

- Open the Mesh2HRTF Export Menu (`File -> Export -> Mesh2HRTF`). (If you cannot find the export option, go to the [Installation] section and follow the 'Mesh2Input' section.)
[[img src=tutorial01_08_gotoexportmenu_cropped.png  width="50%"]]
<img src="" width="50%">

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

[[img src=tutorial01_09_exportmenu.png width="80%"]]
<img src="" width="50%">

- Press `Export Mesh2HRTF`.


- A detailed description of all export parameters can be found [here](Mesh2HRTF Export Parameters).
- A detailed description of the project folder structure that is created by the export can be found [here](Mesh2HRTF Project Folder).
- More information on how to inspect and generate Evaluation grids can be found [here](Sampling grids).
- For errors connected to the Object mesh created in the Blender scene, check [Preparing the mesh].




- If you are working on the 'Radiation' tutorial, [go back](#vib-proj-exp).
- If you are currently doing the 'Non-rigid boundary conditions' tutorial, [go back](#soft-proj-exp).
- If you are currently doing the 'HRTF' tutorial, [go back](#hrtf-proj-exp).

<div id="rig-num-calc"></div>
###Numerical calculation

In the folder */Users/JDoe/Simulations/RigidSpherePointSource/NumCalc/source_1* run the command `NumCalc` from a terminal. This will calculate the sound field for all frequencies using a single thread and might take a while.

-  Adding `>NumCalc.txt` to the command creates an additional log file.
-  Adding `2>NumCalcErr.txt` to the command creates an additional error log file, i.e. `NumCalc >NumCalc.txt 2>NumCalcErr.txt`.

**Note:** NumCalc can be parallelized to speed up the calculations and there scripts  for automatically running one or multiple Mesh2HRTF projects. See [NumCalc] for more information

**Note:** NumCalc saves the raw data in text files. For a detailed description of the created files, see [Mesh2HRTF Project Folder]

<div id="rig-post-proc"></div>
### Post-processing
- If you are doing the post-processing for the first time, follow the installation steps for [Output2HRTF]
- When all calculations are done go to your Mesh2HRTF project folder and run `python Output2HRTF.py` in a terminal. This executes *output_to_hrtf* from the *mesh2hrtf* [Python package](https://mesh2hrtf.readthedocs.io).
- The following files are created in *YourProjectFolder/Output2HRTF*:
    -  *HRTF_**evalgrid name** .sofa* - the sound pressure at the evaluation grid nodes in the SOFA file format. For example use [sofar](https://sofar.readthedocs.io/en/stable/examples.html) to read data inside SOFA files and see [sofaconventions](https://sofaconventions.org) for more information on the SOFA file format.
    -   *HRIR_**evalgrid name** .sofa* - the impulse responses in at the evaluation grid nodes in the SOFA file format
    -   *ObjectMesh_Reference.npz* - the pressure on the 3D mesh as numpy arrays.
    -  *report_source_X.csv* - a log file for each source simulated in*NumCalc/source_X*, containing information about convergence and computation time for each frequency step. If known issues occurred, there will be a file *report_issues.txt* .

- To generate VTK files for visualization in Paraview, you need to run *export_to_vtk* from the *mesh2hrtf* [Python package](https://mesh2hrtf.readthedocs.io) in a next step.
- The following files are created in *YourProjectFolder/Output2HRTF/Reference_vtk*:
    - *frequency_step_**frequency index**.vtk* - SPL values on  the object mesh for each frequency that was simulated in VTK format

- If you want to process or delete data from multiple Mesh2HRTF projects, you can use the functions `outputs_to_hrtfs` and `remove_outputs` from the [Python API](https://mesh2hrtf.readthedocs.io).

- If you are currently doing the 'Non-rigid boundary conditions' tutorial, [go back](#soft-post-proc).
- If you are working on the 'HRTF' tutorial, [go back](#hrtf-post-proc).   

**Alternative: Octave/Matlab Post-processing**
- When all calculation processes are done, start Octave or Matlab.
- If you are doing the post-processing for first time, follow the installation steps for [Output2HRTF]
- Navigate to your project folder (*/Users/JDoe/Simulations/RigidSpherePointSource*).  

- Run `Output2HRTF`. The following files are created in *YourProjectFolder/Output2HRTF*:
    + *computationTime.mat* - struct containing computation times for each ear, CPU and core
    + *ObjectMesh_**name**.mat* - mesh file for each object mesh
    + *HRTF_**evalgrid name** .sofa* - pressure transfer functions and impulse responses in SOFA format for each evaluation grid

- The repository also contains a script `Output2HRTF_RunAll.m` located in *mesh2hrtf-git/mesh2hrtf/Output2HRTF/Source*. It allows you to run `Output2HRTF` in every *NumCalc* subfolder of your project if you ran calculations on multiple CPUs/cores. It also comes with an option of deleting the raw simulation data after processing, as it can be rather storage-intensive depending on your simulation.
   
- If you are currently doing the 'Non-rigid boundary conditions' tutorial, [go back](#soft-post-proc).
- If you are working on the 'HRTF' tutorial, [go back](#hrtf-post-proc).   
   
- Run `Output2VTK` to create VTK-files for visualization. (Make sure that you added the directory *mesh2hrtf/PostProcessing/VisualizationForParaView(Matlab)* in the source files to your Matlab path. Otherwise there might be an error!)
- The following files are created in *YourProjectFolder/Visualization/ObjectMesh*:
    + *amp_**frequency index**.vtk* - SPL values on  the object mesh for each frequency that was simulated in VTK format

<div id="rig-visu"></div>
### Visualization

- Start [Paraview](http://www.paraview.org).
- Load the VTK-files. They are located in */Output2HRTF/Reference_vtk* within your project folder.
- When you click on `Apply` the visualization should look like this:
[[img src=tutorial01_11_paraview.png width="50%"]]
<img src="" width="50%">

<div id="vib-title"></div>
##Radiation from an active vibrating element in a rigid sphere
This tutorial covers the usage of material definitions on a rigid sphere to define a volume velocity sound source (think of it as an vibrating element in the mesh) and calculate the resulting sound pressure distribution on the sphere.


<div id="vib-pre-proc"></div>

### [Pre-processing](#vib-pre-proc)

- Prepare a Blender project and add an ico-sphere mesh as in [the first tutorial](#rig-pre-proc).
- Switch *Viewport Shading* to *Material Preview Mode*.
[[img src=tutorial02_05_materialpreviewmode_cropped.png   width="50%"]]
<img src="" width="50%">

- Select the ico-sphere and go to the *Materials* panel.
[[img src=tutorial02_01_materialspanel_cropped.png   width="30%"]]
<img src="" width="50%">

- Add three materials ("Skin", "Left ear", "Right ear" - warning: case-sensitive!). For each:
    + Add a *Material Slot*.
    + Add a new *Material*.
    + Name it accordingly.
    + Assign a *Base Color* in the *Surface* section of the *Materials* panel.
[[img src=tutorial02_02_03_04_06_combined_cropped.png   width="60%"]]
<img src="" width="50%">

The complete materials list looks like this:
[[img src=tutorial02_08_completematerials.png  width="80%"]]
<img src="" width="50%">

- Switch the top panel to *Edit mode* (`3D View: Object Mode -> Edit mode` or `Tab`).
[[img src=tutorial02_09_editmode_cropped.png   width="40%"]]
<img src="" width="50%">

- Define all elements as *Skin* and one single element as *Left ear*:
    + Select all elements (press 'A').
[[img src=tutorial02_10_pressA.png   width="80%"]]
<img src="" width="50%">
    + Assign the material *Skin* to all (should already be the case by default if you defined that material first).
    + If you are currently doing the 'Non-rigid boundary conditions' tutorial, [go back](#soft-pre-proc).
    + Switch to *Face Select*.
[[img src=tutorial02_11_faceselect_cropped.png   width="60%"]]
<img src="" width="50%">

    + If you are currently doing the 'HRTF' tutorial, [go back](#hrtf-pre-proc-middle).
    +  Select a single element.
[[img src=tutorial02_12_selectelement.png   width="80%"]]    
<img src="" width="50%">

    + Assign the material *Left ear* to this element.
[[img src=tutorial02_13_assignleftear.png   width="80%"]]   
<img src="" width="50%"> 

<div id="vib-proj-exp"></div>

### Project export

- Follow the steps in [the first tutorial](#rig-proj-exp), but using the following export settings:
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


[[img src=tutorial02_14_exportmenu.png width="80%"]]
<img src="" width="50%">

<div id="vib-num-calc"></div>
<div id="vib-post-proc"></div>

### Numerical Calculation and Post-Processing

- Follow the steps in [the first tutorial](#rig-num-calc) and [the first tutorial](#rig-post-proc).

<div id="vib-visu"></div>

### Visualization

- Start [Paraview](http://www.paraview.org).
- Load the VTK-files. They are located in */Output2HRTF/Reference_vtk* within your project folder.
- When you click on `Apply` the visualization should look like this:
[[img src=tutorial02_15_paraview.png width="50%"]]
<img src="" width="50%">

<div id="soft-title"></div>

## Simulations with non-rigid boundary conditions
This tutorial introduces the use of materials to define admittance boundary conditions.

<div id="soft-pre-proc"></div>

### Pre-processing

- Follow the steps in [the first tutorial](#rig-pre-proc) to create an Icosphere and a Light Point source in Blender (remember to name them correctly!)
 <!--   + except the Light has the following coordinates:`Location: X 0 m, Y 0.5 m, Z 0 m`
[[img src=boundary_01_addlight.png width="30%"]] -->
<img src="" width="50%">

- Similar to the Material definition of [the second tutorial](#vib-pre-proc)
    + Add a material named "ExampleAdmittance" (case-sensitive!).
[[img src=boundary_02_material.png width="30%"]]
<img src="" width="50%">

    + Assign it to the entire Ico Sphere.
 
This workflow can be used to assign arbitrary materials to a mesh and material data can be written with the function `write_boundary_condition` from the [Python API](https://mesh2hrtf.readthedocs.io).
    
<div id="soft-proj-exp"></div>

### Project export

- Follow the steps in [the first tutorial](#rig-proj-exp), but using the following export settings:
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


[[img src=boundary_03_export.png width="80%"]]
<img src="" width="50%">

<div id="soft-num-calc"></div>
<div id="soft-post-proc"></div>

### Numerical Calculation and Post-Processing

- Follow the steps in [the first tutorial](#rig-num-calc) and [the first tutorial](#rig-post-proc).

<div id="soft-visu"></div>

### Visualization

- Start [Paraview](http://www.paraview.org).
- Load the VTK-files. They are located in */Output2HRTF/Reference_vtk* within your project folder.
- When you click on `Apply` the visualization should look like this:
[[img src=boundary_04_paraview.png width="50%"]]
<img src="" width="50%">

<div id="hrtf-title"></div>
## HRTF tutorial
This tutorial covers the calculation of a head-related transfer function based on a head-shaped mesh and a volume velocity sources at the blocked ear channel entrances. 

<div id="hrtf-pre-proc"></div>

### Pre-processing
- Open [Blender](http://www.blender.org).
- Either open the *.blend* file or import the *.stl*, *.obj*, or *.ply* files  (`File -> Open` or `File -> Import -> ply`).  For the tutorial we use this [.blend file mesh](https://sourceforge.net/p/mesh2hrtf/wiki/Tutorials/attachment/3d_Model_uniform.blend).
[[img src=tutorial03_01_loadmesh.png width="40%"]]
<img src="" width="50%">

- Check if *Rotation* and *Location* are all set to `0` and *Scale*  set to `1`.
[[img src=tutorial03_02_locationrotation.png width="30%"]]
<img src="" width="50%">

- Check whether the ear canal is placed on the y-axis (or Frankfurt Plane).
[[img src=tutorial03_03_earcanalonaxis.png width="60%"]]
<img src="" width="50%">

- Rename the object to "Reference".
[[img src=tutorial03_04_renamereference.png width="30%"]]
<img src="" width="50%">

- Add three materials, switch to *Edit mode*, assign the *Skin* material to all elements and switch to *Face Select* as in [the second tutorial](#vib-pre-proc).
<div id="hrtf-pre-proc-middle"></div>
- Assign the materials *Left ear* and *Right ear* to elements within the ear canal. These will represent the microphones.
[[img src=tutorial03_07_rightear.png width="80%"]]
<img src="" width="50%">

[[img src=tutorial03_08_leftear.png width="80%"]]
<img src="" width="50%">

- Switch back to *Object Mode* (`3D View: Edit mode -> Object Mode` or `Tab`).

<div id="hrtf-proj-exp"></div>

### Project export

- Follow the steps in [the first tutorial](#rig-proj-exp), but using the following export settings:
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
[[img src=tutorial03_16_exportmenu.png width="80%"]]
<img src="" width="50%">

<div id="hrtf-num-calc"></div>
<div id="hrtf-post-proc"></div>

### Numerical Calculation and Post-Processing

- Follow the steps in [the first tutorial](#rig-num-calc) and [the first tutorial](#rig-post-proc).
- You can now use the `inspect_sofa_files` function in the [Mesh2HRTF Python API](https://mesh2hrtf.readthedocs.io/en/latest/mesh2hrtf.html) to plot HRTFs for different angles.
- An example script to run would be:

```Python
import mesh2hrtf

folder = '/path/to/your/project/folder'

mesh2hrtf.inspect_sofa_files(folder, pattern=None, atol=0.1, plot=None, savedir=None)
```
- this generates the following .pdf plot in the */Output2HRTF* subfolder of your project:
[[img src=tutorial03_17_2dplots.png width="95%"]]
<img src="" width="50%">

[[img src=tutorial03_18_3dplots.png width="30%"]]
<img src="" width="50%">

**Alternative: Post-processing in MATLAB**
- Navigate to the */Output2HRTF* folder in your project folder in Matlab.
- Now  you can use the SOFA Matlab API toolbox ( '[Output2HRTF]') to plot your HRTF using these instructions:

    a) `your_variable = SOFAload('HRTF_ARI.sofa');`
    b) `SOFAplotHRTF(your_variable, 'mode');`
            `'mode'` being chosen from the following to display the HRTF:
            
            - 'EtcHorizontal'  energy-time curve in the horizontal plane (+/- 5 deg)
            - 'EtcMedian'      energy-time curve in the median plane (+/- 2 deg)
            - 'MagHorizontal'  magnitude spectra in the horizontal plane (+/- 5 deg)
            - 'MagMedian'      magnitude spectra in the median plane (+/- 2 deg)
            - 'magspectrum'    single magnitude spectrum for direction DIR in COLOR
 
The following image shows the energy time curve in the horzontal pane (mode = `EtcHorizontal`):

[[img src=tutorial03_19_sofaplot.png width="50%"]]
<img src="" width="50%">

**WARNING: Using 'HRTF_ARI.sofa' with `SOFAplotHRTF` and `SOFAconvertConventions` results in time reversed HRIRs. We recommend to use the `Compute HRIRs` option during the project export in Blender and directly pass 'HRIR_ARI.sofa' to these functions.**

<div id="script-title"></div>

## Scriptability of Blender and Export

Additionally to the GUI-based use of Blender for preparing the Mesh2HRTF simulations, there is the option of scripting both the export and the generation of the geometries with Blender's built-in Python IDE.

###Set-up
- Open Blender. (Using  [the first tutorial](#rig-title) as an example project here.)
- Open a new text editor window:
    + Move the cursor to the bottom right corner of the main *3D Viewport* window.
    + It becomes a Plus shape.
[[img src=scripting_01_newwindow_cropped.png width="50%"]]
<img src="" width="50%">

    + Click and pull to the left, opening a second *3D Viewport* window.
[[img src=scripting_02_newwindow.png width="80%"]]
<img src="" width="50%">

    + In the settings at the top, change this to *Text Editor*.
[[img src=scripting_03_texteditor_cropped.png width="50%"]]
<img src="" width="50%">

- Now your screen should look something like this:
[[img src=scripting_04_texteditor.png width="80%"]]
<img src="" width="50%">

- Press `New` at the top of the text editor to open an empty text console.
- Optionally, enable Python Tooltips (`Edit -> Preferences -> Interface -> Display`).
[[img src=scripting_05_tooltips.png width="50%"]]
<img src="" width="50%">

- This way a Python command will be displayed for each scriptable element when hovering the cursor over it. For example like this:
[[img src=scripting_06_tooltips_cropped.png width="30%"]]
<img src="" width="50%">

### Export
Now, instead of using the export window, you can copy and adjust the following script into the text editor.
```Python
import bpy  # this imports the Blender Python API that is available from within Blender

# save Mesh2HRTF project ----------------------------------
bpy.ops.export_mesh2hrtf.inp(
    title="Scattering from a rigid sphere by a point source",
    method="ML-FMM BEM",
    sourceType = "Point source",
    filepath="/path/to/project_folder",              # this is the folder where the Mesh2HRTF project is saved
    programPath="/path/to/mesh2hrtf-git/mesh2hrtf",  # change this to the location of Mesh2HRTF
    pictures=False,
    reference=False,
    computeHRIRs=False,
    unit="m",
    speedOfSound="343.18",                           # this is passed as a string
    densityOfMedium="1.1839",                        # this is passed as a string
    evaluationGrids="Default",
    materialSearchPaths='None',
    minFrequency=1000,
    maxFrequency=16000,
    frequencyVectorType="Step size",
    frequencyVectorValue=1000)
```
[[img src=scripting_07_export.png width="80%"]]
<img src="" width="50%">

Press the `"Play"` button at the top of the text editor to execute the script. This alternative method triggers the exact same export routine described in  [the first tutorial](#rig-proj-exp) .

Please note! The variables *speedOfSound* and *densityOfMedium* are string representations of the numbers. This was done in order to avoid rounding errors due to limited precision in Blender. The strings are written into the *NC.inp* text file where they are then correctly used for the numerical calculation.

### Other
Apart from the Export Mesh2HRTF routine, you can script almost any other operation in Blender and in this way hard code your pre-processing steps. For instance you could loop over several iterations with small changes in your setup or export parameters easily. For more information on scripting Blender, [refer to the Blender documentation](https://docs.blender.org/api/current/index.html).