#Installation instructions

Download the latest version of Mesh2HRTF from [SourceForge](http://sourceforge.net/projects/mesh2hrtf/files)

##Mesh2Input

Requirements: [Blender](http://www.blender.org) (all versions 2.7x, not compatible with versions 2.8x)

- Open *export_mesh2hrtf.py*
- Change the content of the variable `programPath` to the absolute path of the Mesh2HRTF folder (line 247 and line 346)
- Start [Blender](http://www.blender.org)
- Go to `Preferences -> add-ons` and install *export_mesh2hrtf.py*

## NumCalc

- Add *NumCalc* to your program path
- Open *startNumCalc*
- Adjust the script to your setup
- Add *startNumCalc* to your program path

## Output2HRTF

Requirements: [Matlab](http://www.mathworks.com/matlab), [SOFA-API](http://www.sofacoustics.org)

- Add the folder *Output2HRTF* to your matlab path

## EvalTools

Requirements: [Matlab](http://www.mathworks.com/matlab), [Paraview](http://www.mathworks.com/matlab)

- Add the folder *EvalTools* to your matlab path