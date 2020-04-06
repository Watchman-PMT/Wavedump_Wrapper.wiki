## UK PMT Software 
Email comments / issues to gary.smith@ed.ac.uk

### Quick Start Instructions ###
Follow the Wavedump_Wrapper [readme](https://github.com/Watchman-PMT/Wavedump_Wrapper/blob/master/readme).  

### Software Task List ###
[Software Task List page](Software-Task-List).

### Software Framework Structure ###
The parent folder [Wavedump_Wrapper](https://github.com/Watchman-PMT/Wavedump_Wrapper) contains the following sub-folders:
* [Data_Acquisition](https://github.com/Watchman-PMT/Wavedump_Wrapper/tree/master/Data_Acquisition) - shell scripts to assist data taking
* [Data_Processing](https://github.com/Watchman-PMT/Wavedump_Wrapper/tree/master/Data_Processing) - convert from .dat to .root, cook and add meta data (two stage process)
* [Data_Analysis](https://github.com/Watchman-PMT/Wavedump_Wrapper/tree/master/Data_Analysis) - analysis routines
* [Common_Tools](https://github.com/Watchman-PMT/Wavedump_Wrapper/tree/master/Common_Tools) - generally useful code and data

### Analysis Software ###
The [Data_Analysis](https://github.com/Watchman-PMT/Wavedump_Wrapper/tree/master/Data_Analysis) folder contains software: to be used for common analysis, for developing stand-alone analysis routines, and to store potentially useful historical code that has not been integrated into the main procedures.  

The [Analyse_Cooked](https://github.com/Watchman-PMT/Wavedump_Wrapper/tree/master/Data_Analysis/Analyse_Cooked) folder contains the mother analysis program [analyse_cooked](https://github.com/Watchman-PMT/Wavedump_Wrapper/blob/master/Data_Analysis/Analyse_Cooked/analyse_cooked.C). This program is intended for analysing data that has been processed using the command line executables [dat_to_root](https://github.com/Watchman-PMT/Wavedump_Wrapper/blob/master/Data_Processing/Binary_Conversion/dat_to_root.cpp) and [cook_raw](https://github.com/Watchman-PMT/Wavedump_Wrapper/blob/master/Data_Processing/Cooking/cook_raw.C) [analyse_cooked](https://github.com/Watchman-PMT/Wavedump_Wrapper/blob/master/Data_Analysis/Analyse_Cooked/analyse_cooked.C) and as a place to integrate latest analysis routines into a common framework.

The [Shipping_Data](https://github.com/Watchman-PMT/Wavedump_Wrapper/tree/master/Data_Analysis/Shipping_Data) folder contains a stand-alone routine for accessing shipping data.

The [Waveform_Plotter](https://github.com/Watchman-PMT/Wavedump_Wrapper/tree/master/Data_Analysis/Waveform_Plotter) folder contains code for plotting waveforms and/or FFTs.  Note that this code utilises [Analyse_Cooked/TCookedAnalyser.C](https://github.com/Watchman-PMT/Wavedump_Wrapper/blob/master/Data_Analysis/Analyse_Cooked/TCookedAnalyser.C) to read from root files.