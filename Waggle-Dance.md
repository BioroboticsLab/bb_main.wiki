# Waggle Dance Recognition
The Waggle Dance Detector (WDD) system processes video files or live camera streams to detect and record honeybee waggle dances, saving results as images and metadata. The software needs at least 60FPS cameras (low resolution is fine).

The main WDD software can be found here:
- [bb_wdd2](https://github.com/BioroboticsLab/bb_wdd2)

![](https://github.com/BioroboticsLab/bb_main/blob/master/images/wdd.gif?raw=True)

The WDD can optionally use a neural network to improve precision (and detect some other vibratory behaviors).
The code to train and apply the network is here:
- [bb_wdd_filter](https://github.com/BioroboticsLab/bb_wdd_filter)

Software with a basic GUI to connect to the WDD and do some live postprocessing for experimental control is here:
- [wdd_bridge](https://github.com/walachey/wdd_bridge/)

Tool with a GUI interface to annotate videos with the location, direction, and timing of honey bee waggle dances in an observation hive:
- [bb_waggledance_annotator](https://github.com/BioroboticsLab/bb_waggledance_annotator)

![](https://github.com/BioroboticsLab/bb_main/blob/master/images/waggle_annotator_tool.png?raw=True)


