## Introduction

There are three different ways to run an experiment within the application.
 - Time Limited Run
 - User Limited Run
 - Oscilloscope Mode

These modes all have separate features and uses.

## Time Limited Run
This mode runs the experiment for a set amount of time, before stopping recording, and displaying the results. Additionally, you may abort a run in progress. 
## User Limited Run
During this mode, the only way the experiment stops is by the user stopping the experiment. All of the data is stored from this experiment, however this increases the computation resources needed, and is not sustainable for a prolonged experiment.
## Oscilloscope Mode 
This mode makes the audio interface act as an oscilloscope device, where it only uses the previous two buffers received from the audio device for plotting. No data analysis is performed in this mode, however the figures are plotted, and the raw data which is current within the buffer can be saved.