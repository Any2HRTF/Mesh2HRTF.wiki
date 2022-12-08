# Mesh2HRTF Workflow

Mesh2HRTF works in three steps:
1. **Mesh2Input**: Prepare the project with the 3D mesh and parameters for numerical calculations. Most of the preparation can be done with [Blender](https://blender.org).
2. **NumCalc**: Run the numerical calculation, which processes the input and generates the ouput data.
3. **Output2HRTF**: Post-process the output data and save them as HRTFs and HRIRs by means of [SOFA files](https://sofaconventions.org). Most of the post-processing can be done with the [Mesh2HRTF API](Mesh2HRTF_API).

# Getting started

[Installation](Installation) - set up Mesh2HRTF on your system

[Tutorials](Tutorials) - try the Mesh2HRTF workflow

[Scripting](Scripting) - speed up your workflow with scripting

[Mesh2HRTF Tools](Mesh2HRTF_Tools) - discover useful Tools to ease the workflow

[Most common errors](Most_common_errors) - avoid the most frequently encountered issues

# Understanding Mesh2HRTF

[Mesh2HRTF Project Folder](Mesh2HRTF_Project_Folder) - understand the files and directories of the project folder

[Prepare the Project Folder in Blender](Mesh2HRTF_Export_Parameters) - understand Project-Folder Export Add-on for Blender

[Mesh2HRTF Structure](Mesh2HRTF_Source_Code) - understand the files and folders of Mesh2HRTF

# In Depth Knowledge
[Evaluation grids](Evaluation_grids) - defined source positions at which the HRTFs are calculated

[Mesh grading](Mesh_grading) - re-meshing to speed up the numerical HRTF calculation

[Mesh preparation](Preparing_the_mesh) - requirements for the numerical HRTF calculation

[NumCalc](NumCalc) - the numerical core of Mesh2HRTF

[Output File Structure](Output_File_Structure) - structure of the NumCalc output files

[Structure of NC.inp](Structure_of_NC.inp) - structure of the NumCalc input file