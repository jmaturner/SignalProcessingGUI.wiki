# Welcome to the Signal Processing GUI wiki!

***
This is a project to create a signal processing program to load and analyze data from a numpy array.  
The program contains functions to analyze a signal (such as an ECG or a sound file) and provide spectrum and noise information. 
 
***
The software requires MatplotLib, Numpy and Tkinter and is using Python 3.5 (earlier versions likely won't work without some tweaking). If you are on Windows look into pip to install those packages. 
***

##Some functions in progress are:

1. Allow user to enter sampling rate (Done) 
2. Allow upload of single column, and two-column data files. Where the first column is time. In this case the program should automatically calculate the sampling rate (time between samples) for the user. If just one column is uploaded (data, no time) the program would require the user to enter the sampling rate.
3. Auto scaling and adjustment of data files for plotting and analysis. This is mostly accomplished by Matplotlib 
4. High Pass, Low-pass and/or bandpass filter options.  
5. Allow playback of file (txt to wav/mp3)


##Clinical Related Functions
6. ECG heart rate algorithm (or general signal type detection)
7. Noise Detection, possibly with recommendations on filters
8. Clinical abnormality detection for ECG; HRV, inverse t-waves, Bradycardia, p-wave analysis. 


