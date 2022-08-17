All parts of Mesh2HRTF can be scripted to speed up or document the work-flow. Scripting the NumCalc calculations and the post-processing is straight forward using the [Mesh2HRTF API](Mesh2HRTF_API). The following thus only details how the Blender export can be scripted.

There are two possibilities for this:
1. Call blender from the command using
`blender --background yourBlenderProject.blend --python yourPythonScript.py`.
This will open the Blender file *yourBlenderProject* and run the Python script *yourPythonScript* inside Blender in the background, i.e., without starting the Blender GUI.
2. Execute Python Code from within Blender.

In both cases the [Blender Python API](https://docs.blender.org/api/current/index.html) can be used to automate everything that was done manually in the [[Tutorials]]: Importing meshes, creating and assigning materials, exporting Mesh2HRTF projects, installing or removing Blender AddOns, and more. Because it is more illustrative, we show how to export a Mesh2HRTF project using the second way.

### Scripting Blender
- Open Blender (We are using [the first tutorial](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Unix_Tutorials#scattering-from-a-rigid-sphere) as an example project here.)
- Open a new text editor window:
    + Move the cursor to the bottom right corner of the main *3D Viewport* window.
    + It becomes a Plus shape.
<img src="https://user-images.githubusercontent.com/58219902/179304589-209f0dda-289e-43c5-9542-81779b5b8511.png" width="50%">

    + Click and pull to the left, opening a second *3D Viewport* window.
<img src="https://user-images.githubusercontent.com/58219902/179304638-336b8f5b-6bda-4aa5-a9b7-fa66f86c211e.png" width="80%">

    + In the settings at the top, change this to *Text Editor*.
<img src="https://user-images.githubusercontent.com/58219902/179304678-154fd9d1-037a-4bce-9dc7-5bb2050904ee.png" width="50%">

- Now your screen should look something like this:
<img src="https://user-images.githubusercontent.com/58219902/179304717-eb7ad689-aa44-4ac6-922f-a77bd37944f6.png" width="80%">

- Press `New` at the top of the text editor to open an empty text console.

### Export
Now, instead of using the export window, you can copy and adjust the following script into the text editor.
```Python
import bpy  # this imports the Blender Python API that is available from within Blender

# save Mesh2HRTF project ----------------------------------
bpy.ops.mesh2input.inp(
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
<img src="https://user-images.githubusercontent.com/58219902/179304774-f0992c31-78b9-4fb7-8467-ab4b7a61b766.png" width="80%">

Press the `"Play"` button at the top of the text editor to execute the script. This alternative method triggers the exact same export routine described in first tutorial.

**Note:** The variables *speedOfSound* and *densityOfMedium* are string representations of the numbers. This was done in order to avoid rounding errors due to limited precision in Blender.

### Enabling Python Tooltips

Python tooltips are a quick way to find the required Python commands to script an action in Blender.

- Python Tooltips are enabled in the settings menue (`Edit -> Preferences -> Interface -> Display`).
<img src="https://user-images.githubusercontent.com/58219902/179304745-64c79911-f250-4312-ac6b-f3b91d540772.png" width="50%">

- Once enabled, the Python command will be displayed for each scriptable element when hovering the cursor over it. For example like this:
<img src="https://user-images.githubusercontent.com/58219902/179304764-9207a1c1-cfec-44d4-8ee3-54d749d80e58.png" width="30%">)