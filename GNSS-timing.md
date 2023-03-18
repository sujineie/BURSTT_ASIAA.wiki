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


## Comparison between rx1 and rx2
### doppler-corrected phase  
#### Satellite #6
![dualInp_L1_v2_230310_183551_PRN6_dopplercorrectedphase_colored](https://user-images.githubusercontent.com/93367290/226094914-9ad0e5a0-b472-42fb-9e32-ef9618cfee2b.png)

* zoom-in
<img src="https://user-images.githubusercontent.com/93367290/226095263-ecf0dd51-ab3c-4029-b74d-08701e1df4a6.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226095262-965fcbf9-e102-4bab-9c68-7f4836d61ff3.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226095260-396dda18-09aa-477e-8d22-17949d8a32d7.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226095258-81375cac-8170-4c47-acf2-d2251970ec90.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226095256-c33333fd-2482-4c15-9f67-f78018833ac8.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226095255-826d7aa8-cfba-4089-986e-a6cb0cb9749b.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226095254-8b7b8ae4-e909-4e5d-861e-07f4e690cc3a.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226095252-a18f5752-96b2-423e-8b8c-83494d6a26ab.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226095251-9fd86ad8-ad5a-457e-9ea1-f3cccdde6e7a.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226095248-b61bee00-2971-4692-98dd-c6138e151c20.png" width="49%">


#### Satellite #11
![dualInp_L1_v2_230310_183551_PRN11_dopplercorrectedphase_colored](https://user-images.githubusercontent.com/93367290/226094918-a67c0369-8451-4c84-a0ba-3dd0ec60eb07.png)

* zoom-in
<img src="https://user-images.githubusercontent.com/93367290/226095638-c389f2db-1ed1-4704-87b1-227e3196a8ea.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226095639-0b87f701-7bbd-4b0b-ac5a-0486f96caefb.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226095641-0cbdaa9d-e3d3-49a2-84a7-6e8d6008d00a.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226095644-fa5667be-c17f-472d-92b1-ebffba650ca2.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226095645-273ef614-9ab0-4797-ac54-1c1d7ea0c413.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226095646-a8dabfaa-e415-4d33-be74-7a80ef60eb4e.png" width="49%">


#### Satellite #19
![dualInp_L1_v2_230310_183551_PRN19_dopplercorrectedphase_colored](https://user-images.githubusercontent.com/93367290/226094922-de63a47c-d180-4741-a57d-7a5657df2823.png)

* zoom-in
<img src="https://user-images.githubusercontent.com/93367290/226095907-a6f65b52-04fa-4950-b2e9-6204f2f84d13.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226095908-7a18d323-b361-4583-90c6-bfa84dce4dd6.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226095909-69540c61-cadb-4dbd-96e4-db8e42542bdc.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226095911-5cd469d7-21fe-4dc7-9f2c-ed8c37a2790d.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226095913-ee3b1566-3115-41ec-bba9-3266ccd83035.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226095914-ba9711d9-9dfe-4efa-ab61-feefdb38f97b.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226095915-54f5391b-01d2-41d0-94fb-872eb845ddc5.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226095916-299e9934-2777-41b3-a129-5dcd64317d99.png" width="49%">







#### Satellite #20
![dualInp_L1_v2_230310_183551_PRN20_dopplercorrectedphase_colored](https://user-images.githubusercontent.com/93367290/226094923-9faa8e88-141d-49e7-bc13-cf154fddf024.png)






***

# References  
* GNSS-SDR: https://gnss-sdr.org/docs/  
* Live Map of Satellite Positions: https://in-the-sky.org/satmap_radar.php  
* NAVSTAR GPS: https://www.n2yo.com/satellites/?c=20  