## Intoduction
The application is capable of saving all of the results found in the [Experimental Ouputs](https://github.com/AaronForbes/TransformerTest/wiki/Experimental-Outputs) section.

## GUI Image
<img width="257" height="102" alt="image" src="https://github.com/user-attachments/assets/da629751-be9f-4c94-8d55-b1ffcb7500f1" />

## Usage 
When saving an experiment, five files are created.
- BHCurve.png - Saves the current B-H Curve Tab as a .png.
- TransformedWaveforms.png - Saves the current Processed Waveforms Tab as a .png.
- Waveforms.png - Saves the current Waveforms Tab as a .png.
- data.csv - Saves the raw data from the experiment in the format as shown below.

| Time   | CH1 Recorded | CH1 Transmit | CH2 Recorded | CH2 Transmit |
|--------|--------------|--------------|--------------|--------------|
| 0      | -1           | -0.2         | -0.89        | -0.83        |
| ...    | ...          | ...          | ...          | ...          |
| 1.02   | -0.58        | -0.99        | 0.16         | -0.77        |


- results.txt - Prints the processed results to a .txt file.

The folder these files are saved to can be changed within the UI, with the input string being appended to one of two base folders.

If the application is being run through MATLAB or by running the built .exe, the application's base folder will be where the .exe is located. If the application is installed through the installer tool, then the base folder will be "C:/Users/[USERNAME]/Documents/Transformer Test/"

Additionally, subfolder can be input into the selected folder. For example, inputting /Transformer1/Run1 into the selected folder box will save the results at "[BASE FOLDER]/results/Transformer1/Run1/"