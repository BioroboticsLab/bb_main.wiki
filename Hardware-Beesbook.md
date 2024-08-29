# Recording hardware and software

The following hardware and software can be used for long-term recording of HD videos. For details on processing images, visit the [Beesbook Detection and Tracking Pipeline](Software-Beesbook) page.


## Recording system hardware

Cameras, lenses, and related hardwared.

- [Shopping list on Google Docs](https://docs.google.com/spreadsheets/d/1z-Vb9nyhvx-7WNBayCk0QtEguCbCXwpLEP0vvgKUmIA/edit?usp=sharing)

<!---
### Observation hive
  Design plan coming soon.
--->

### Flash lighting system

For taking videos with IR light, this is a synchronized flash lighting / camera trigger system controlled by an Arduino 
The circuit layouts, part lists, and Arduino code, along with detailed ordering/fabrication and assembly instructions are here:

- [bb_irflash](https://github.com/BioroboticsLab/bb_irflash)

## Recording system software

Recording software compatible with Basler, Ximea, or FLEA3 cameras. Updated in 2024. Includes detailed install instructions, tested on Ubuntu 20+.
- [bb_imgacquisition - Basler support](https://github.com/BioroboticsLab/bb_imgacquisition/tree/basler_support)

Recording software compatible with Ximea or FLEA3 cameras, actively used through 2023.  Features additional shared memory interface for live preview.
- [bb_imgacquisition](https://github.com/BioroboticsLab/bb_imgacquisition)


### Video Archival Storage

Synchronization software for transferring files (optionally via SSH) and reporting errors via a Telegram messenger bot.
- [bb_imgstorage_nfs](https://github.com/BioroboticsLab/bb_imgstorage_nfs)


## Raspberry Pi recording:  Feeder and exit cams

Software for a RaspberryPi and a connected camera that measures activity and records video snippets when there is activity (e.g. for an additional exit camera or for smart feeders). See the repository for usage and install instructions, including setup scripts.
- [bb_raspicam](https://github.com/BioroboticsLab/bb_raspicam)

The 3D printer files for the feeder cam design:
- [Feedercam2.3](https://github.com/BioroboticsLab/bb_main/tree/master/design_plans/feedercam_3Dprinter_plans)


## Recording temperature inside the hives

Python and Arduino software to continuously read and save temperature from ds18b20 temperature sensors, which can be placed inside a hive.
- [bb_temperatureloggers](https://github.com/BioroboticsLab/bb_temperatureloggers) 