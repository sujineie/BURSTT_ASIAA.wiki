# Test with dual inputs  

Dual input to a bladeRF (dev6): rx1 = GPS 1, rx2 = GPS 2  
&ensp;* GPS 1 was originally connected to rx1 of dev6  
&ensp;* GPS 2 was originally connected to rx1 of dev13  

From previous observations, dev13 signals are generally weaker (or unstable) than dev6 signals, so the two GPS antennas are connected to dev6.  


## Setting  
* Receivers are aligned to E-W: E (GPS 1) -- W (GPS 2)  

<img src="https://user-images.githubusercontent.com/93367290/225607676-49ce3f07-ba02-417f-beee-5f1ed628aa1b.jpg" width="60%">

## Basic measurements by GNSS-SDR
![dualInp_L1_v2_230310_183551_all_Carrier_phase_cycles](https://user-images.githubusercontent.com/93367290/226094050-32b4926a-de2e-4ccf-8c20-ea153739c772.png)
![dualInp_L1_v2_230310_183551_all_Carrier_Doppler_hz](https://user-images.githubusercontent.com/93367290/226094054-123ae709-cfab-48f9-ad30-15b9876f2483.png)
![dualInp_L1_v2_230310_183551_all_Pseudorange_m](https://user-images.githubusercontent.com/93367290/226094056-8544c2e0-e67b-480f-b23e-a0de87fcf522.png)


## Carrier phase comparison between rx1 and rx2
#### Satellite #6
![dualInp_L1_v2_230310_183551_PRN6_phase_colored](https://user-images.githubusercontent.com/93367290/226237932-fc9a6ced-9481-475d-b4d3-54ca3176cc57.png)
![dualInp_L1_v2_230310_183551_PRN6_dopplercorrectedphase_colored](https://user-images.githubusercontent.com/93367290/226237938-932c1b21-ed52-46ba-8fc2-de066c6ce4f8.png)


* zoom-in



#### Satellite #11
![dualInp_L1_v2_230310_183551_PRN11_phase_colored](https://user-images.githubusercontent.com/93367290/226237955-f70eabf6-6a02-43d5-b163-e7afd7153b4c.png)
![dualInp_L1_v2_230310_183551_PRN11_dopplercorrectedphase_colored](https://user-images.githubusercontent.com/93367290/226237960-01ad9826-41b2-4e41-b81a-43071a4db468.png)


* zoom-in



#### Satellite #19
![dualInp_L1_v2_230310_183551_PRN19_phase_colored](https://user-images.githubusercontent.com/93367290/226238012-9c263e14-3de3-4824-acfd-1eb4fb917e8f.png)
![dualInp_L1_v2_230310_183551_PRN19_dopplercorrectedphase_colored](https://user-images.githubusercontent.com/93367290/226238018-ad18fe34-15f7-4e9c-9bc3-5c4dddee2b1b.png)


* zoom-in







#### Satellite #20
![dualInp_L1_v2_230310_183551_PRN20_phase_colored](https://user-images.githubusercontent.com/93367290/226238030-b3022fd7-a2af-4102-b32e-499ebab71dc1.png)
![dualInp_L1_v2_230310_183551_PRN20_dopplercorrectedphase_colored](https://user-images.githubusercontent.com/93367290/226238038-3f518b68-8490-42b7-8e2c-59379c6afb13.png)







***

# References  
* GNSS-SDR: https://gnss-sdr.org/docs/  
* Live Map of Satellite Positions: https://in-the-sky.org/satmap_radar.php  
* NAVSTAR GPS: https://www.n2yo.com/satellites/?c=20  