## Introduction 
The application can produce signals across two separate audio channels. Each audio channel shares the same frequency, with separate amplitudes. A phase offset between the two channels can be selected as well. A series of different types of signals can be generated.

## GUI Image

<img width="263" height="369" alt="image" src="https://github.com/user-attachments/assets/c5250d35-ce69-4276-af6e-fd2ff6e35110" />

## Oscillation Types
The following oscillation types are available.
- Sine Wave
- Square Wave
- Sawtooth Wave
- White Noise
- SPWM (Sinusoidal Pulse Width Modulation) Wave
   - When selected, a new input box appears allowing for the selection of an SPWM signal carrier frequency

## Waveform Options

- Frequency - Selectable between 10-192000 Hz.
- SPWM Carrier Frequency - Only editable if SPWM oscillation is selected.
- 1st Channel Amplitude - Selectable between 0.01 and 1 absolute magnitude.
- 2nd Channel Amplitude - Selectable between 0.01 and 1 absolute magnitude.
- 2nd Channel Phase Offset - Phase offset between the signal generated for first and second channel, between 0 and 360 degrees.