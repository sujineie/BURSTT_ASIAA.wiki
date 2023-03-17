# Test with dual inputs  

Dual input to a bladeRF (dev6): rx1 = GPS 1, rx2 = GPS 2  
&ensp;* GPS 1 was originally connected to rx1 of dev6  
&ensp;* GPS 2 was originally connected to rx1 of dev13  

From previous observations, dev13 signals are generally weaker (or unstable) than dev6 signals, so the two GPS antennas are connected to dev6.  


## Setting  
* Receivers are aligned to E-W: E (GPS 1) -- W (GPS 2)  

<img src="https://user-images.githubusercontent.com/93367290/225607676-49ce3f07-ba02-417f-beee-5f1ed628aa1b.jpg" width="60%">

## Basic measurements by GNSS-SDR
![dualInp_L1_230310_183551_all_Carrier_Doppler_hz](https://user-images.githubusercontent.com/93367290/225203650-5c5078dc-f75a-4c41-9424-ca7620b9cb31.png)
![dualInp_L1_230310_183551_all_Carrier_phase_cycles](https://user-images.githubusercontent.com/93367290/225203655-a7ad1e3c-6c60-4001-aa37-b9c771bce39d.png)
![dualInp_L1_230310_183551_all_Pseudorange_m](https://user-images.githubusercontent.com/93367290/225780392-c14e8625-6ec8-455a-abb3-7464c1d7ab58.png)

## Comparison between rx1 and rx2
![dualInp_L1_230310_183551_PRN6_Carrier_phase_cycles](https://user-images.githubusercontent.com/93367290/225786229-54af20a1-0563-4dde-9c47-7eb5b32d54f3.png)
![dualInp_L1_230310_183551_PRN11_Carrier_phase_cycles](https://user-images.githubusercontent.com/93367290/225786242-8d75f567-fd11-413d-b379-3c2f5b6ae35c.png)
![dualInp_L1_230310_183551_PRN19_Carrier_phase_cycles](https://user-images.githubusercontent.com/93367290/225786248-89078ad1-c600-4188-9008-07ddd0195882.png)

## Difference in carrier phase  
### doppler-corrected phase  
![dualInp_L1_230310_183551_PRN6_dopplercorrectedphase](https://user-images.githubusercontent.com/93367290/225790423-6a279464-0f95-4f69-9706-0ed4f77f6eff.png)  
* zoom-in  

<img src="https://user-images.githubusercontent.com/93367290/225790841-807cb3bc-301b-4d90-a745-9e3727718ceb.png" width="49.6%"> <img src="https://user-images.githubusercontent.com/93367290/225790851-b8d8305a-cece-4ca1-9175-4c2fbd51f088.png" width="49.6%">



***

# References  
* GNSS-SDR: https://gnss-sdr.org/docs/  
* Live Map of Satellite Positions: https://in-the-sky.org/satmap_radar.php  
* NAVSTAR GPS: https://www.n2yo.com/satellites/?c=20  