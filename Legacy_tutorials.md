## Scattering from a rigid sphere by a point source

### Pre-processing

- Open [Blender](http://www.blender.org)
- Delete any objects, to have an empty space
- Add an ico-sphere mesh (`3D View: Add -> Mesh -> Ico Sphere`)[[img src=Tutorial_1a.png width="100%"]]
- Adjust the mesh settings
    + `Subdivisions: 6`
    + `Size: 100`
    + `Location: 0, 0, 0`
    + `Rotation: 0, 0, 0`[[img src=Tutorial_1b.png width="100%"]]
- Rename the ico-sphere object to "Reference"[[img src=Tutorial_1c.png width="100%"]]
- Export files for the numerical calculation (`Info: File -> Export -> NumCalc (.inp)`)
  If you cannot find the export option, go to the '[Mesh2Input](https://sourceforge.net/p/mesh2hrtf/wiki/Mesh2Input_0.4.0/)' Section and just follow the 'Installation' section
  [[img src=Tutorial_1d.png width="100%"]]

- Choose or create an export folder, e.g., `/Users/JDoe/Simulations/RigidSpherePointSource`

**CAUTION**: Before you click on 'Export Mesh2HRTF' you have to adjust the following settings accordingly!

- Adjust the export settings
    + `Title: Scattering from a rigid sphere by a point source`
    + `Ear: none`
    + `Pictures: False`
    + `Point Source: 0 0.2 0`
    + `Reciprocity: False`
    + `c: 343.18`
    + `rho: 1.1839`
    + `Unit: mm`
    + `Ev.Grid1: HPlane`
    + `Ev.Grid2: none`
    + `Ev.Grid3: none`
    + `Ev.Grid4: none`
    + `Ev.Grid5: none`
    + `NF-Calc.: False`
    + `Freq step: 1000`
    + `Freq max: 16000`
    + `Freq.-dep.: False`
    + `Method: ML-FMM BEM`
    + `CPU (first): depends on your setup`
    + `CPU (last): depends on your setup`
    + `Num. of used cores: depends on your setup` ![alternate text](https://sourceforge.net/p/mesh2hrtf/wiki/Tutorials/attachment/Tutorial_1e.png)
    +  [[img src=Tutorial_1e.png width="100%"]]

### Numerical Calculation

**Using the scripts at ARI**
- Start the numerical calculation by using the *startNumCalc* script, e.g., by entering `startNumCalc /Users/JDoe/Simulations/RigidSpherePointSource` into the terminal on Mac OS X

**Using the scripts elsewhere (you personal computer)**
-  Copy the contents of the NumCalc source-folder (Makefile, NC_Main,...) into each CPU_Core folder (NumCalc\CPU_1_Core_1,...)
-  Execute the Makefile and run the NumCalc script in  each subdirectory

### Post-processing

- When all calculation processes are done, run *Output2HRTF* in [Matlab](http://www.mathworks.com/matlab)
   If the script can't be executed or errors occur, check if you have done the Installation of  the '[Output2HRTF](https://sourceforge.net/p/mesh2hrtf/wiki/Output2HRTF_0.4.0/)'  section correctly
   

- Create VTK-files for visualization in [Paraview](http://www.paraview.org) by executing the following Matlab script:
   Make sure that you added the directory EvalTools\Source in the source files to your Matlab path. Otherwise there might be an error!

        :::matlab
        if ~exist('Visualization','dir')
            mkdir('Visualization');
        end
        if exist('ObjectMesh.mat','file')
            load('ObjectMesh.mat')
            if ~exist(['Visualization' filesep 'ObjectMesh'],'dir')
                mkdir(['Visualization' filesep 'ObjectMesh'])
            end
            EvalTools_export2VTK(['Visualization' filesep 'ObjectMesh' filesep],nodes{1}(:,2:end),elements{1}(:,2:end),20*log10(abs(element_data{1})/0.00002),'amp')
        end

- Start [Paraview](http://www.paraview.org)
- Load the VTK-files
  They are located in `Visualization\ObjectMesh` within your project folder

When you click on 'Apply' the visualization should look like this:

[[img src=Scattering.png width="50%"]]





## Radiation from an active vibrating element in a rigid sphere

### Pre-processing

- Open [Blender](http://www.blender.org)
- Delete any objects, to have an empty space
- Add an ico-sphere mesh (`3D View: Add -> Mesh -> Ico Sphere`)[[img src=Tutorial_1a.png width="100%"]]
- Adjust the mesh settings
    + `Subdivisions: 6`
    + `Size: 100`
    + `Location: 0, 0, 0`
    + `Rotation: 0, 0, 0`[[img src=Tutorial_1b.png width="100%"]]
- Rename the ico-sphere object to "Reference"[[img src=Tutorial_1c.png width="100%"]]
- Go to the materials panel
- Add three materials (`Skin`,`Left ear`,`Right ear`)[[img src=Tutorial_2a.png width="100%"]]
- Switch to edit-mode (`3D View: Object Mode -> Edit mode`)[[img src=Tutorial_2b.png width="100%"]]
- Select all elements (press 'A')
- Assign the material `Skin` to all [[img src=Tutorial_2c.png width="100%"]]
- Select a single element
- Assign the material `Left ear` to this element[[img src=Tutorial_2d.png width="100%"]]
- Export files for the numerical calculation (`Info: File -> Export -> NumCalc (.inp)`)
  If you cannot find the export option, go to the '[Mesh2Input](https://sourceforge.net/p/mesh2hrtf/wiki/Mesh2Input_0.4.0/)' Section and just follow the 'Installation' section

- Choose or create an export folder, e.g., `/Users/JDoe/Simulations/RigidSphereVibratingElement`

  **CAUTION**: Before you click on 'Export Mesh2HRTF' you have to adjust the following settings accordingly!

- Adjust the export settings
    + `Title: Radiation from a active vibrating element in a sphere`
    + `Ear: left`
    + `Pictures: False`
    + `Point Source: 0 101 0`
    + `Reciprocity: True`
    + `c: 343.18`
    + `rho: 1.1839`
    + `Unit: mm`
    + `Ev.Grid1: ARI`
    + `Ev.Grid2: none`
    + `Ev.Grid3: none`
    + `Ev.Grid4: none`
    + `Ev.Grid5: none`
    + `NF-Calc.: False`
    + `Freq step: 1000`
    + `Freq max: 16000`
    + `Freq.-dep.: False`
    + `Method: ML-FMM BEM`
    + `CPU (first): depends on your setup`
    + `CPU (last): depends on your setup`
    + `Num. of used cores: depends on your setup`[[img src=Tutorial_2e.png width="100%"]]

### Numerical Calculation

**Using the scripts at ARI**
- Start the numerical calculation by using the *startNumCalc* script, e.g., by entering `startNumCalc /Users/JDoe/Simulations/RigidSpherePointSource` into the terminal on Mac OS X

**Using the scripts elsewhere (you personal computer)**
-  Copy the contents of the NumCalc source-folder (Makefile, NC_Main,...) into each CPU_Core folder (NumCalc\CPU_1_Core_1,...)
-  Execute the Makefile and run the NumCalc script in  each subdirectory

### Post-processing

- When all calculation processes are done, run *Output2HRTF* in [Matlab](http://www.mathworks.com/matlab)

If the script can't be executed or errors occur, check if you have done the Installation of the '[Output2HRTF](https://sourceforge.net/p/mesh2hrtf/wiki/Output2HRTF_0.4.0/)'  section correctly


- Create VTK-files for visualization in [Paraview](http://www.paraview.org) by executing the following Matlab script:
   Make sure that you added the directory EvalTools\Source in the source files to your Matlab path. Otherwise there might be an error!

        :::matlab
        if ~exist('Visualization','dir')
            mkdir('Visualization');
        end
        if exist('ObjectMesh.mat','file')
            load('ObjectMesh.mat')
            if ~exist(['Visualization' filesep 'ObjectMesh'],'dir')
                mkdir(['Visualization' filesep 'ObjectMesh'])
            end
            EvalTools_export2VTK(['Visualization' filesep 'ObjectMesh' filesep],nodes{1}(:,2:end),elements{1}(:,2:end),20*log10(abs(element_data{1})/0.00002),'amp')
        end

- Start [Paraview](http://www.paraview.org)
- Load the VTK-files
  They are located in `Visualization\ObjectMesh` within your project folder

When you click on 'Apply' the visualization should look like this:

[[img src=Radiation.png width="50%"]]

## HRTF Calculations
### Uniform Calculation (all elements have the same size):

- Open Blender
- Either open the .blend file or import the .stl, .obj, oder .ply files  (`File -> Open` or `File -> Import -> ply`)
   For the tutorial we use this [.blend file mesh](https://sourceforge.net/p/mesh2hrtf/wiki/Tutorials/attachment/3d_Model_uniform.blend) from Ziegelwanger et al (2015). Cite this paper when using this mesh.
- Check if Rotation, Location and Scale are all set to `0`
- Check wether the ear canal is placed on the y-axis (or Frankfurt Plane)
- Rename the object to "Reference"
- Go to the materials panel
- Add three materials (`Skin`,`Left ear`,`Right ear`)
- Switch to edit-mode (`3D View: Object Mode -> Edit mode`)
- Select all elements (press 'A')
- Assign the material `Skin` to all
- Assign the material `Left ear` and `Right ear` to elements within the ear canal. These will represent the microphones

- Export files for the numerical calculation (`Info: File -> Export -> NumCalc (.inp)`)
  If you cannot find the export option, go to the '[Mesh2Input](https://sourceforge.net/p/mesh2hrtf/wiki/Mesh2Input_0.4.0/)' Section and just follow the 'Installation' section

- Choose or create an export folder, e.g., `/Users/JDoe/Simulations/UniformHRTFCalculation`

  **CAUTION**: Before you click on 'Export Mesh2HRTF' you have to adjust the following settings accordingly!

- Adjust the export settings
    + `Title: Uniform HRTF Calculation`
    + `Ear: both`
    + `Pictures: False`
    + `Point Source: 0 101 0`
    + `Reciprocity: True`
    + `c: 343.18`
    + `rho: 1.1839`
    + `Unit: mm`
    + `Ev.Grid1: ARI`
    + `Ev.Grid2: none`
    + `Ev.Grid3: none`
    + `Ev.Grid4: none`
    + `Ev.Grid5: none`
    + `NF-Calc.: False`
    + `Freq step: 100`
    + `Freq max: 16000`
    + `Freq.-dep.: False`
    + `Method: ML-FMM BEM`
    + `CPU (first): depends on your setup`
    + `CPU (last): depends on your setup`
    + `Num. of used cores: depends on your setup`

### Numerical Calculation

**Using the scripts at ARI**
- Start the numerical calculation by using the *startNumCalc* script, e.g., by entering `startNumCalc /Users/JDoe/Simulations/UniformHRTFCalculation` into the terminal on Mac OS X

**Using the scripts elsewhere (you personal computer)**
-  Copy the contents of the NumCalc source-folder (Makefile, NC_Main,...) into each CPU_Core folder (NumCalc\CPU_1_Core_1,...)
-  Execute the Makefile and run the NumCalc script in  each subdirectory

### Post-processing

- When all calculation processes are done, run *Output2HRTF* in [Matlab](http://www.mathworks.com/matlab)

If the script can't be executed or errors occur, check if you have done the Installation of the '[Output2HRTF](https://sourceforge.net/p/mesh2hrtf/wiki/Output2HRTF_0.4.0/)'  section correctly

- Now  you can use the SOFA Matlab API toolbox ( '[Output2HRTF](https://sourceforge.net/p/mesh2hrtf/wiki/Output2HRTF_0.4.0/)') to plot your HRTF using these instructions:
    a) your_variable = SOFAload('EvaluationGrid.sofa');
    b) SOFAplotHRTF(your_variable, 'mode');
            you can choose from the following modes to display the HRTF:
            
            - 'EtcHorizontal'  energy-time curve in the horizontal plane (+/- 5 deg)
            - 'EtcMedian'      energy-time curve in the median plane (+/- 2 deg)
            - 'MagHorizontal'  magnitude spectra in the horizontal plane (+/- 5 deg)
            - 'MagMedian'      magnitude spectra in the median plane (+/- 2 deg)
            - 'magspectrum'    single magnitude spectrum for direction DIR in COLOR
 
The following image shows the energy time curve in the horzontal pane (mode = `EtcHorizontal`):

[[img src=EtcHorizontal.jpg width="50%"]]

### Non-Uniform Calculation:

- Open Blender
- Either open the .blend file or import the .stl, .obj, oder .ply files  (`File -> Open` or `File -> Import -> ply`)
   For the tutorial we use this [.blend file mesh](https://sourceforge.net/p/mesh2hrtf/wiki/Tutorials/attachment/3d_Model_nonuniform.blend) from Ziegelwanger et al (2015). Cite this paper when using this mesh.
- Check if Rotation, Location and Scale are all set to `0`
- Check wether the ear canal is placed on the y-axis (or Frankfurt Plane)
- Rename the object either to "L20000" or "R20000"
- Go to the materials panel
- Add three materials (`Skin`,`Left ear`,`Right ear`)
- Switch to edit-mode (`3D View: Object Mode -> Edit mode`)
- Select all elements (press 'A')
- Assign the material `Skin` to all
- Assign the material `Left ear` or`Right ear` (depending which mesh you have) to elements within the ear canal. These will represent the microphones

- Export files for the numerical calculation (`Info: File -> Export -> NumCalc (.inp)`)
  If you cannot find the export option, go to the '[Mesh2Input](https://sourceforge.net/p/mesh2hrtf/wiki/Mesh2Input_0.4.0/)' Section and just follow the 'Installation' section

- Choose or create an export folder, e.g., `/Users/JDoe/Simulations/NonUniformHRTFCalculation`

  **CAUTION**: Before you click on 'Export Mesh2HRTF' you have to adjust the following settings accordingly!

- Adjust the export settings
    + `Title: Nonuniform HRTF Calculation`
    + `Ear: both`
    + `Pictures: False`
    + `Point Source: 0 101 0`
    + `Reciprocity: True`
    + `c: 343.18`
    + `rho: 1.1839`
    + `Unit: mm`
    + `Ev.Grid1: ARI`
    + `Ev.Grid2: none`
    + `Ev.Grid3: none`
    + `Ev.Grid4: none`
    + `Ev.Grid5: none`
    + `NF-Calc.: False`
    + `Freq step: 100`
    + `Freq max: 16000`
    + `Freq.-dep.: True`
    + `Method: ML-FMM BEM`
    + `CPU (first): depends on your setup`
    + `CPU (last): depends on your setup`
    + `Num. of used cores: depends on your setup`

### Numerical Calculation

**Using the scripts at ARI**
- Start the numerical calculation by using the *startNumCalc* script, e.g., by entering `startNumCalc /Users/JDoe/Simulations/NonUniformHRTFCalculation` into the terminal on Mac OS X

**Using the scripts elsewhere (you personal computer)**
-  Copy the contents of the NumCalc source-folder (Makefile, NC_Main,...) into each CPU_Core folder (NumCalc\CPU_1_Core_1,...)
-  Execute the Makefile and run the NumCalc script in  each subdirectory

### Post-processing

- When all calculation processes are done, run *Output2HRTF* in [Matlab](http://www.mathworks.com/matlab)

If the script can't be executed or errors occur, check if you have done the Installation of the '[Output2HRTF](https://sourceforge.net/p/mesh2hrtf/wiki/Output2HRTF_0.4.0/)'  section correctly

- Now  you can use the SOFA Matlab API toolbox ( '[Output2HRTF](https://sourceforge.net/p/mesh2hrtf/wiki/Output2HRTF_0.4.0/)') to plot your HRTF using these instructions:
    a) your_variable = SOFAload('EvaluationGrid.sofa');
    b) SOFAplotHRTF(your_variable, 'mode');
            you can choose from the following modes to display the HRTF:
            
            - 'EtcHorizontal'  energy-time curve in the horizontal plane (+/- 5 deg)
            - 'EtcMedian'      energy-time curve in the median plane (+/- 2 deg)
            - 'MagHorizontal'  magnitude spectra in the horizontal plane (+/- 5 deg)
            - 'MagMedian'      magnitude spectra in the median plane (+/- 2 deg)
            - 'magspectrum'    single magnitude spectrum for direction DIR in COLOR
 
The following image shows the energy time curve in the horzontal pane for the right ear (mode = `EtcHorizontal`):

[[img src=EtcHorizontal_2.jpg width="50%"]]

###References

Ziegelwanger, H., Majdak, P., Kreuzer, W. (2015): 
Numerical calculation of listener-specific head-related transfer functions and sound localization: Microphone model and mesh discretization, in: The Journal of the Acoustical Society of America
