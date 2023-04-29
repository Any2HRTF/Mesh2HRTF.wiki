# Complete Beginner’s tutorial for Mesh2HRTF v1

**How to create professional quality individual HRTF using only free software, a computer and a smartphone.**


------------------------------------------------------------  | Part of the the [Complete Beginner’s tutorial](Basic_HRTF_tutorial) | ------------------------------------------------------------
---------- | ---------- | ---------- 
Start here.      | last updated in 2023-04-29 | Next >>> [Installation of Mesh2HRTF](Installation_2)      

* * *

The Tutorial Introduction:

[![vid1](https://user-images.githubusercontent.com/17532214/180887172-7d98f86d-f4b7-43df-90b3-88cdc260616e.png)](https://www.youtube.com/watch?v=ccw8SMG_kqw&list=PL_ltVAvBZpIJQLVxkglhIaGA_NNoirEk2&index=2)


* * * 

1. [Introduction](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Basic_HRTF_tutorial#introduction)
2. [Main Tutorial Contents](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Basic_HRTF_tutorial#main-tutorial-contents)
3. [Additional HRTF help (SOFA Application notes)](https://github.com/Any2HRTF/Mesh2HRTF/wiki/Basic_HRTF_tutorial#additional-hrtf-help)

## Introduction

This tutorial contains a complete beginner’s workflow from nothing to an accurately [simulated individual HRTF (Head Related Transfer Function)](https://youtu.be/3jsYseFc3kw). The result is - industry standard “HRIR.[sofa](https://www.sofaconventions.org)” and "HRTF.[sofa](https://www.sofaconventions.org)" files that can be used for example to:

* Listen to accurate **[immersive/surround sound over headphones](https://sourceforge.net/p/mesh2hrtf-tools/wiki/virtual_surround_with_headtracking_tutorial/)** that also supports **full 3D head-tracking** - yaw, pitch, and roll. (Mesh2HRTF provides far more accurate and reliable results than consumer-level immersive or virtual surround products.)
	
* Get key information for the **optimal headphone target curve** for a specific person.

* Simulate any number of sound locations (virtual speakers) **[for computer gaming, music listening, movie watching](https://sourceforge.net/p/mesh2hrtf-tools/wiki/Everyday_use_of_SOFA_HRTF/), virtual reality (VR), AR, ambisonics (HOA)**, music/sound production, audio research, critical listening, binaural monitoring, and more.


For researchers and expert users there is also the main Mesh2HRTF [Tutorial](Unix_Tutorials). In contrast, this tutorial does not assume any prior knowledge and provides just one example workflow how Mesh2HRTF can be used to simulate HRTF. Mesh2HRTF can simulate [not only HRTFs](Unix_Tutorials) and when Mesh2HRTF is used for audio research, some of the statements in this beginner's tutorial may not apply at all.


### Mesh2HRTF workflow requirements

1. A simulation computer (Linux, Mac or Windows) with at least **16GB of RAM**. Recommended 32GB or even more system memory (RAM). 
	
2. Accurate 3D mesh of individual’s ears and head shape (OR try [example 3D mesh](https://sourceforge.net/p/hrtf-examples/code/ci/master/tree/Kemar_for_Mesh2HRTF/) that is a ready for testing Mesh2HRTF). Such 3D scan can be acquired by:
	
      1. Using FaceID camera and ~10 USD app on most recent Apple iPhone models (process is [described in detail in this tutorial](Basic_tutorial_3d_scanning)). 
		
      2. Using a dedicated 3D scanner (note, that not all professional 3D scanners are suitable for this application and even the best 3D scanners can produce poor results if operator is not careful at the task).
		
      3. Any other method that gives sufficient quality 3D details of the ear shape. (more details in the tutorial)
		
2. Free, open-source Mesh2HRTF software package that contains: 
	
      1. standalone solver “NumCalc” which actually calculates HRTF from the given 3D mesh,
		
      2. Extra modules for other open-source software that is necessary for Mesh2HRTF (for Blender and Python, plus some optional modules for other software).
		
3. Some additional free or open-source software for cleaning-up 3D Mesh and testing/listening to the resulting [SOFA](https://www.sofaconventions.org) file .

### Additional notes

* These instructions are primarily **focused on Windows **(but should work great for Linux / Mac as well), but the preffered platforms of the Mesh2HRTF project team are Linux and Mac. Therefore **use of Mesh2HRTF on Linux or Mac is encouraged** and you can find all necessary instructions for Linux / Mac in this Wiki.

* The **written tutorial may contain improvements and corrections that are not reflected in the videos**. 
	
* Each step of the workflow can be performed on different computers and different operating systems. Only the simulation step requires large amounts of RAM. 
	
* The main calculations can take many hours or even days – depending on how high resolution of simulation is used. But it is possible to interrupt simulations and resume them at any point (to free up computer when needed). Also it is possible to distribute each simulation over at least 2 computers to reduce simulation time (with any operating system combinations.
	
* This tutorial uses only open-source or free software with exception of 3D scanning part – there you may need to buy one phone app or find another 3D scanning solution.

### Important updates to this tutorial

This list provides a very high-level change log - **relevant only for users who have previously followed this tutorial** and want to see what has changed since.

* 2023-04-29 - Updated links to the Release version of Mesh2HRTF. Minor changes only. 
* 2022-09-05 - Tutorial & code **fully updated to v1.0 release** - tutorial is safe to use with the latest Develop branch of code. Note, due to major changes, it is necessary to re-download and re-install both Python and Blender code to use Mesh2HRTF.
* 2022-07-01 - Mesh2HRTF project started [major changes](https://github.com/Any2HRTF/Mesh2HRTF/issues/25) in the codebase that were not compatible with this tutorial at that point (no longer relevant since 2022-09-05).
* 2022-06-06 - Finished the video tutorials - 11 videos for the basic HRTF tutorial.
* 2022-05-16 - Important fixes to the Python post-processing have been uploaded. Please re-download both Mesh2HRTF code from GitHub and Mesh2hrtf-tools ( “finalize_hrtf_simulation.py” should be version 2.05 or higher). Note that If you already have working simulated HRTF, then there is no need to re-process anything.
* 2022-04-14 - new Mesh2HRTF code revision is now hosted on GitHub - all download links updated and the *new code requires re-installation* of Mesh2HRTF.
* 2022-03-28 - finished the whole basic written tutorial.
* 2022-03-02 - published the 1st page of this tutorial (initial text was started back in 2021-08).
* 2022-02-20 - published the 1st Mesh2HRTF video.

* * *


## Main Tutorial Contents

### [Installation](Installation_2)
How to install Mesh2HRTF. [Link](Installation_2)

[<img src="https://user-images.githubusercontent.com/17532214/180887500-cecfea82-1182-4545-beb9-b49abd8c4188.png" width="25%">](https://www.youtube.com/watch?v=ASuyI_cPwZA&list=PL_ltVAvBZpIJQLVxkglhIaGA_NNoirEk2&index=3)


### [3D scanning](Basic_tutorial_3d_scanning)
How to 3D scan the ears and head for Mesh2HRTF. [Link](Basic_tutorial_3d_scanning)

> Note: **[Example 3D mesh is available](https://sourceforge.net/p/hrtf-examples/code/ci/master/tree/Kemar_for_Mesh2HRTF/)** for simulation. If you would like to test Mesh2HRTF without 3D scanning - download the [example high-quality 3D scan of a Kemar dummy](https://sourceforge.net/p/hrtf-examples/code/ci/master/tree/Kemar_for_Mesh2HRTF/) and jump straight to: https://youtu.be/wRvSooD0n0E?t=641 .

[<img src="https://user-images.githubusercontent.com/17532214/180888821-77f85f23-82f4-4eb8-ab45-2191633c0691.png" width="25%">](https://www.youtube.com/watch?v=LUjAlIk_m3k&list=PL_ltVAvBZpIJQLVxkglhIaGA_NNoirEk2&index=4)
[<img src="https://user-images.githubusercontent.com/17532214/180888835-cf887e9b-141d-4dd2-9bc6-c586cf4fad8f.png" width="25%">](https://www.youtube.com/watch?v=a4g9xtLeP28&list=PL_ltVAvBZpIJQLVxkglhIaGA_NNoirEk2&index=5)

### [3D mesh clean-up and merging](Basic_3D_Mesh_cleanup_and_merging)
How to process the raw scanned data into a complete 3D model for Mesh2HRTF. [Link](Basic_3D_Mesh_cleanup_and_merging)

[<img src="https://user-images.githubusercontent.com/17532214/180889006-797393fc-22ef-4a62-a288-99c5a82e6fb3.png" width="25%">](https://www.youtube.com/watch?v=gFnll34w8xo&list=PL_ltVAvBZpIJQLVxkglhIaGA_NNoirEk2&index=6)
[<img src="https://user-images.githubusercontent.com/17532214/180889018-0c326381-22db-4e4b-8a86-df623bfa7643.png" width="25%">](https://www.youtube.com/watch?v=S42MQ1kG7y0&list=PL_ltVAvBZpIJQLVxkglhIaGA_NNoirEk2&index=7)


### [3D mesh optimization](Basic_3D_optimization_and_ReMeshing)
How to re-mesh (grade) the 3D data for the simulation. [Link](Basic_3D_optimization_and_ReMeshing)

[<img src="https://user-images.githubusercontent.com/17532214/180889101-795120ca-7b6e-448d-84e3-32896f27b7a9.png" width="25%">](https://www.youtube.com/watch?v=wRvSooD0n0E&list=PL_ltVAvBZpIJQLVxkglhIaGA_NNoirEk2&index=8)


### [Project Export](Basic_Project_export)
How to generate the simulation input data and choose the right settings. [Link](Basic_Project_export)

[<img src="https://user-images.githubusercontent.com/17532214/180889297-456c09e5-721c-45a6-ac98-c2bea387f794.png" width="25%">](https://www.youtube.com/watch?v=8wJaid5T0GQ&list=PL_ltVAvBZpIJQLVxkglhIaGA_NNoirEk2&index=9)


### [The HRTF Simulation](Basic_HRTF_NumCalc_Simulation)
How to run the simulation (which can load one or more computers for many hours). [Link](Basic_HRTF_NumCalc_Simulation)

[<img src="https://user-images.githubusercontent.com/17532214/180889337-933fd176-0339-43eb-a8f9-0561822aba53.png" width="25%">](https://www.youtube.com/watch?v=AVcPBrZ0rLQ&list=PL_ltVAvBZpIJQLVxkglhIaGA_NNoirEk2&index=10)


### [SOFA file export](Basic_HRTF_post_processing)
How to run post-processing to generate the HRTF and HRIR .sofa files out of the raw simulation results. [Link](Basic_HRTF_post_processing)

[<img src="https://user-images.githubusercontent.com/17532214/180889360-8e2878fe-5118-4d63-996e-97b0386dec00.png" width="25%">](https://www.youtube.com/watch?v=-DRuF0DOtbs&list=PL_ltVAvBZpIJQLVxkglhIaGA_NNoirEk2&index=11)


**After this step you will have your individual HRTF.**

* * * 

## Additional HRTF help
These **"[SOFA Application notes](https://sourceforge.net/p/mesh2hrtf-tools/wiki/Home/)"** provide additional guidance how to test .sofa HRIR files and listen to the results in some common scenarios.

### #1 – [General HRTF usage advice](https://sourceforge.net/p/mesh2hrtf-tools/wiki/Application_notes_1_General_HRTF_usage_advice/)
Short primer on the possibilities and limitations of individual HRTFs. [Link](https://sourceforge.net/p/mesh2hrtf-tools/wiki/Application_notes_1_General_HRTF_usage_advice/)

### #2 – Quick listening test & DAW setup
To quickly listen to some audio using individual HRTF .sofa file - Try [Reaper DAW](https://www.reaper.fm) (or any suitable VST host) and apply [SPARTA Binauraliser](https://github.com/leomccormack/SPARTA/releases) VST plugin ([see this screenshot](https://sourceforge.net/p/mesh2hrtf-tools/wiki/wiki_files_2/attachment/HeSuVi%20-%20Reaper%20p2.png))to hear all audio through the individual HRTF .sofa file (with optional headtracking). For more details how to configure SPARTA Binauraliser, check [this tutorial](https://sourceforge.net/p/mesh2hrtf-tools/wiki/virtual_surround_with_headtracking_tutorial/#sparta-binauraliser). Detailed step-by-step tutorial does not exist, but it is actually very simple to set up.

### #3 – [Everyday use of SOFA HRTF](https://sourceforge.net/p/mesh2hrtf-tools/wiki/Everyday_use_of_SOFA_HRTF/)
Overview of how to make use of HRTF for all audio content on a Windows PC (music listening, surround sound from video, immersive content production, gaming). [Link](https://sourceforge.net/p/mesh2hrtf-tools/wiki/Everyday_use_of_SOFA_HRTF/)

### #4 – [Individual virtual surround sound with headtracking on a PC](https://sourceforge.net/p/mesh2hrtf-tools/wiki/virtual_surround_with_headtracking_tutorial/)

[![HRTF Usage](https://user-images.githubusercontent.com/17532214/212534915-e9af0a40-b2d0-4fa6-96f1-f540ede23e95.png)](https://www.youtube.com/watch?v=ccw8SMG_kqw&list=PL_ltVAvBZpIJQLVxkglhIaGA_NNoirEk2&index=2)

Tutorial how to achieve system-wide binauralized 7.1 sound over headphones with optional headtracking that uses any SOFA HRTF and optional [individual headphone calibration](https://sourceforge.net/p/mesh2hrtf-tools/wiki/Earful_tutorial/). [Link](https://sourceforge.net/p/mesh2hrtf-tools/wiki/virtual_surround_with_headtracking_tutorial/)

### #5 – [Advanced headphone Equalization](https://sourceforge.net/p/mesh2hrtf-tools/wiki/Everyday_use_of_SOFA_HRTF/#eq-headphone-equalization)
(**Work in progress**) How to fine-tune and equalize individual HRTFs for the best results. 
*Tip* - check the Genelec Aural ID [user manual](https://www.genelec.com/aural-id#resources) for an example of one purely manual method to equalize the HRTF. [Link](https://sourceforge.net/p/mesh2hrtf-tools/wiki/Everyday_use_of_SOFA_HRTF/#eq-headphone-equalization)

*NOTE* - Mesh2HRTF outputs **flat HRTFs** - the expected frequency response from headphones at the in-ear microphone position is completely flat. Therefore additional headphone equalization is required - preferably headphone & listener specific EQ or at least generic inverse "diffuse field" equalization. 

### #6 – [Use Mesh2HRTF results in HeSuVi](https://sourceforge.net/p/mesh2hrtf-tools/wiki/Everyday_use_of_SOFA_HRTF/#hesuvi)
SOFA files from Mesh2HRTF can be easily converted to HeSuVi format to be directly used and compared to most commercial virtual surround solutions. [Link](https://sourceforge.net/p/mesh2hrtf-tools/wiki/Everyday_use_of_SOFA_HRTF/#hesuvi)

* * *
Next tutorial step >>> [Installation of Mesh2HRTF](Installation_2) 