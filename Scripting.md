All parts of Mesh2HRTF can be scripted to speed up or document the work-flow. Scripting the NumCalc calculations and the post-processing is straight forward using the [Mesh2HRTF API](Mesh2HRTF_API). The following thus only details how the Blender export can be scripted.

There are two possibilities for this:
1. Call blender from the command using
`blender --background yourBlenderProject.blend --python yourPythonScript.py`.
This will open the Blender file *yourBlenderProject* and run the Python script *yourPythonScript* inside Blender in the background, i.e., without starting the Blender GUI.
2. Execute Python Code from within Blender.

In both cases the [Blender Python API](https://docs.blender.org/api/current/index.html) can be used to automate everything that was done manually in the [[Tutorials]]: Importing meshes, creating and assigning materials, exporting Mesh2HRTF projects, installing or removing Blender AddOns, and more. Because it is more illustrative, we show how to export a Mesh2HRTF project using the second way.

## Scripting Blender
- Open Blender
- Open a new text editor window:
    + Move the cursor to the bottom right corner of the main *3D Viewport* window.
    + It becomes a Plus shape.
<img src="https://user-images.githubusercontent.com/58219902/179304589-209f0dda-289e-43c5-9542-81779b5b8511.png" width="50%">

    + Click and pull to the left, opening a second *3D Viewport* window.

<img src="https://user-images.githubusercontent.com/58219902/185203244-0c85abeb-14e3-4227-a4fe-fad48aa55531.png" width="80%">

    + In the settings at the top, change this to _Text Editor_.

<img src="https://user-images.githubusercontent.com/58219902/185203437-e9ebef66-d587-4a17-a79d-f4cfd0f65a10.png" width="50%">

- Now your screen should look something like this:

<img src="https://user-images.githubusercontent.com/58219902/185204506-303652e5-919e-4ba3-94cc-a7e287303950.png" width="80%">

- Scripted versions of the tutorials are contained in the Mesh2HRTF git repository in the folder Mesh2Input/Tutorials. The Python files can be dragged into Blender's tesxt editor. Here, we use the file for the first tutorial `rigid_sphere_scattering.py`

<img src="https://user-images.githubusercontent.com/58219902/185204969-56e02351-aee2-4dd6-9a13-cd084b155b66.png" width="80%">

- The script deletes the default cube that is visible, when opening Blender, creates the _Reference_ and _Point source_ objects, and generates the project folder.

- Before running the script, adjust the `file_path` and `program_path` to your needs

- To run the script, press the `"Play"` button at the top of the text editor. Once this is done, the Meh2HRTF project folder should have been generated at the specified location.

**Note:** The variables *speedOfSound* and *densityOfMedium* of mesh2input are string representations of the numbers. This was done in order to avoid rounding errors due to limited precision in Blender.

## Enabling Python Tooltips

Python tooltips are a quick way to find the required Python commands to script an action in Blender.

- Python Tooltips are enabled in the settings menue (`Edit -> Preferences -> Interface -> Display`).
<img src="https://user-images.githubusercontent.com/58219902/179304745-64c79911-f250-4312-ac6b-f3b91d540772.png" width="50%">

- Once enabled, the Python command will be displayed for each scriptable element when hovering the cursor over it. For example like this:

<img src="https://user-images.githubusercontent.com/58219902/179304764-9207a1c1-cfec-44d4-8ee3-54d749d80e58.png" width="30%">)