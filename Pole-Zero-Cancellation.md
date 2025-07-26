# Intro

The output of a SiPM is a multiexponential waveform with a fast and a slow component:

![image](https://github.com/OpenSiPM/sipm-bias-control/assets/16110774/562d5c12-01ed-400d-8b45-ad5bde9d5244)

The fast component can be very narrow, on the order of single nanoseconds, while the slow component is approximately the recharge time of the cell, on the order of 100 ns.  The combination of these two components results in a transfer function that is poorly suited for fluorescence imaging or detection:

![image](https://github.com/OpenSiPM/sipm-bias-control/assets/16110774/f2949aec-7390-4b1d-b289-07d443052b83)

Typically the raw output has a 3dB bandwidth of 5-10 MHz and is highly nonuniform, resulting in distortion of spatial frequencies if used for imaging.  To correct this, the output must be shaped to separate the fast impulse response from the slow exponential decay.  

![image](https://github.com/OpenSiPM/sipm-bias-control/assets/16110774/69576684-da02-4243-8b3f-aa8162cf8552)

Adapted from: https://www.nature.com/articles/s41598-021-84522-0

Using pole zero cancellation, the slow component can be shunted to ground through the inductor, while the fast impulse is forwarded through the amplifier.  The result is that the bandwidth of the system is expanded 10-20x and transfer function becomes uniform:

![image](https://github.com/OpenSiPM/sipm-bias-control/assets/16110774/5ede0413-5f20-47ec-bc62-508129e7e7e7)

In this case the 3dB bandwidth is expanded to more than 200 MHz. 

For this method to work, the PZC filter must be adapted to match the specific model of SiPM, with different models requiring different filters and having different final bandwidths:

![image](https://github.com/OpenSiPM/sipm-bias-control/assets/16110774/5449c119-ef74-41e6-98dc-d0c7c3af23c7)

# S14420-xx25

![image](https://github.com/OpenSiPM/sipm-bias-control/assets/16110774/917f6455-2230-4ff7-9c89-e89bdb49bfc7)

L1 = 0.1uH, R5 = 3.3 Ohms, R23 = 33 ohms.

This is the model in the Scientific Reports publication and in the schematics.

# S14420-xx50

![image](https://github.com/OpenSiPM/sipm-bias-control/assets/16110774/6ea14314-bc00-4af4-a031-e305ba141da3)

L1 = 0.27uH, R5 = 4.3 Ohms, R23 = 43 Ohms. 

Similar to the xx25 but with larger SPADs giving roughly 50% QE.

# S14160-XX15

![image](https://github.com/OpenSiPM/sipm-bias-control/assets/16110774/6534ff87-44c1-4473-a9dd-a24434268538)

L1 = 0.033uH, R5 = 2.7 Ohms, R23 = 33.

Blue enhanced, high dynamic range SPADs.  Ignore the FM radio signal on the spectrum analyzer.  

# S13360-XX50

![s13360-3050-160nH-4 7ohm-43ohm](https://github.com/user-attachments/assets/69b8218d-bcc5-4ca6-ba55-202eb700a60d)

L1 = 0.16uH, R5 = 4.7ohm, R23 = 43ohm

Blue enhanced, high sensitivity SPADs.  

# PZC determination

In general the PZC values are determined by guessing a reasonable value and tuning the filter until a flat frequency response is obtained.  There are many combinations of L and R that will give the same cut off frequency as well, although especially for larger SiPMs (3mm and above), it is desirable that R5 have a small value to keep the RC filter formed by the array capacitance (100s of pF) above the frequencies of interest.  
