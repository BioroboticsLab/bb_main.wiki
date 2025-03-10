
# Beesbook detection and tracking software


### Example - Getting Started
To test the video processing pipeline, use the example Jupyter notebook on Colab. You can track an example video or upload your own.
- Beesbook tracking example:  [![Open Beesbook tracking example in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1Vu2uMKjWL0ixYmqeAOh4977JHoRoGCk2?usp=sharing)


To install locally, run the install script (tested on Ubuntu 20+ and Mac), and get started with the example jupyter notebook (run in the installed 'beesbook' environment).
- [Install script](https://github.com/BioroboticsLab/bb_main/blob/master/code/install_update_beesbook_pipeline.sh).  Note that for GPU support on Linux, Nvidia and CUDA drivers are needed also; follow the Nvidia driver installation instructions at [bb_imgacquisition  - Basler Support](https://github.com/BioroboticsLab/bb_imgacquisition/tree/basler_support)
- [Example notebook](https://github.com/BioroboticsLab/bb_main/blob/master/code/Example_Video_Tracking_with_Beesbook.ipynb)

## Packages
The following tools are used to process to video files and extract individual bee detections and tracks, and perform related functions.  The core packages include bb_binary, bb_pipeline, bb_pipeline_models, bb_tracking, bb_behavior, and bb_utils.  Other useful tools include bb_analysis, beesbook_backend, and beetag_app.

### Localizing and Detection Pipeline
The toolchain to localize bees and decode tags in images and videos can be found here, along with the trained models to run detection and tracking
- [bb_pipeline](https://github.com/BioroboticsLab/bb_pipeline)
- [bb_pipeline_models](https://github.com/BioroboticsLab/bb_pipeline_models)

The resulting data will be stored in the bb_binary format:
- [bb_binary](https://github.com/BioroboticsLab/bb_binary)


### Bee Tracking
The code to apply camera homographies, link detections (marked and unmarked) over time, assign unique track identifiers, and correct tag decoding errors can be found here:
- [bb_tracking](https://github.com/BioroboticsLab/bb_tracking)

![](https://github.com/BioroboticsLab/bb_main/blob/master/images/tracking.gif?raw=True)

A graphical user interface to annotate own detections to create training data for a tracking classifier is here:
- [bb_analysis](https://github.com/BioroboticsLab/bb_analysis)

### Productivity
Code to run tracking and interact with a database based on the tracking results can be found here:
- [bb_behavior](https://github.com/BioroboticsLab/bb_behavior)

Helper tools to convert and draw BeesBook tags, detect fiducial markers, and more can be found here:
- [bb_utils](https://github.com/BioroboticsLab/bb_utils)
- [PDF with fiducial (placement) markers already generated](https://github.com/BioroboticsLab/bb_main/blob/master/images/fiducial_placement_marker_grid.pdf)

Python scripts to generate templates with the BeesBook binary code
- [bb_tags](https://github.com/BioroboticsLab/bb_tags)

A browser-based GUI interface for recording videos and running the Beesbook detection and tracking pipeline:
- [bb_gui](https://github.com/BioroboticsLab/bb_gui)

Code to read and save temperature from ds18b20 temperature sensors (which can be placed in a hive comb) with Arduino and Python:
- [bb_temperatureloggers](https://github.com/BioroboticsLab/bb_temperatureloggers)


Software for a server that can be used in an API to retrieve image data from frame IDs can be found here:
- [beesbook_backend](https://github.com/BioroboticsLab/beesbook_backend)

Android-App to decode markers with your phone (outdated):
- [beetag_app](https://github.com/BioroboticsLab/beetag_app)

<img src="https://github.com/BioroboticsLab/bb_main/blob/master/images/beetag_app.jpg?raw=True" width="400">

### Monitoring 
Code to periodically send images and calculated quantities from current recordings to a Telegram messenger bot:
- [bb_monitor](https://github.com/BioroboticsLab/bb_monitor/)