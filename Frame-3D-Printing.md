
# Frame 3D printing (You may skip this step if you have the frame already printed)
We have a frame designed for 3D printing and the .stl files are available in this repository with the file names 'robot_frame.stl' and 'robot_frame_top_plate.stl'  (see figure 2). You should download this and import it into makerbot print to print in the lab 3D printer. A printed frame is shown in figure 3. You may also have to scrape off additional bridge material on the frame.
<p align="center">
<img src="https://github.com/herolab-uga/heroswarm_v1/blob/master/images/Picture2.png" width="300" height = "300">
<img src="https://github.com/herolab-uga/heroswarm_v1/blob/master/images/Picture3.jpg" width="300" height = "300">
</p>


## Steps for 3D printing
**Setting up the 3D printer**
The first step is to get the 3D printer ready. To start, select 'Filament' option on the 3D printer and select load filament. You should see the filament heating up. Meanwhile, make sure that the tip of the filament is cut (the thick portion) as shown in the figure below. This is to ensure, that the filament doesn't get stuck in the extruder.

<p align="center">
<img src="https://github.com/herolab-uga/heroswarm_v1/blob/master/images/tip.jpg" width="300" height = "300">
<img src="https://github.com/herolab-uga/heroswarm_v1/blob/master/images/tip1.jpg" width="300" height = "300">
</p>


Once, the extruder is heated, you should see prompt to insert the filament in the extruder. Keep pushing the filament till you get a feeling of filament being pulled in. You should also see the filament extruding as shown below.

<p align="center">
<img src="https://github.com/herolab-uga/heroswarm_v1/blob/master/images/filamentload.jpg" width="300" height = "300">
<img src="https://github.com/herolab-uga/heroswarm_v1/blob/master/images/filamentExtrude.jpg" width="300" height = "300">
</p>

**Selecting files for printing**
Download the .stl files mentioned previously from the repository. Open makerbotprint software and import the .stl files into the frame. You can replicate multiple objects in the same frame. Ensure that the printer is added and is ready.


Place the object and re-orient it as shown in the picture. Orientation is crucial here as the amount of material consumed and the time taken vary with how the object is orient in the space. You can check that by clicking the estimates button in the right panel. It is also important to have extensive supports as the material deposition cannot happen in the mid air without any base underneath (You will see the printer going crazy without supports). Click on the print setting gear on the side panel and choose support type as Breakaway Support. Click on estimates and print preview to check if bridges are present for all extended structures. Otherwise, you may have to tweak custom settings to add more supports. On of the ways is to enable  'support under bridges' option in support+bridging tab in custom settings. The final print render should look something like this
<p align="center">
<img src="https://github.com/herolab-uga/heroswarm_v1/blob/master/images/makerbotPrint (2).PNG" width="300" height = "150">
<img src="https://github.com/herolab-uga/heroswarm_v1/blob/master/images/printRender.PNG" width="300" height = "150">
</p>

Once you are ready, click on print at the bottom right corner of the screen. 
**Caution** Make sure the print platform is clean.
**Important** Once the printing is complete remove the filament by choosing filament -> unload filament on the printer. 