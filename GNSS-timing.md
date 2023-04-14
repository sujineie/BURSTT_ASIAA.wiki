# List
1. [Dual inputs (Single frequency)](#Dual-inputs-Single-frequency)
2. [Two bladeRF (Single frequency)](#Two-bladeRF-Single-frequency)

***

# Dual inputs (Single frequency)  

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

[Back to top](#List) 

<br/>

## Comparison of carrier phases between rx1 and rx2

#### Satellite #6
![dualInp_L1_230310_183551_PRN6_carrierphase_colored](https://user-images.githubusercontent.com/93367290/226898988-3b9c7230-80d3-4cea-a4eb-0e4e2ba5ffae.png)

* doppler-corrected carrier phase $=$ (carrier phase) $+$ cumulative sum(doppler shift) $\times \ dt$

![dualInp_L1_230310_183551_PRN6_dopplercorrectedphase_colored](https://user-images.githubusercontent.com/93367290/226899045-418be298-5707-487e-8fc2-be016cf4cd93.png)

</details>

<details> <summary> zoom-in (Carrier phase) </summary>

<img src="https://user-images.githubusercontent.com/93367290/230822039-3528fcc1-de5c-4eb8-a360-75aa20e68d22.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230822043-5677b35f-5741-428b-84e3-a56ec2fb8190.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230822044-e0383536-cd50-42f0-be19-e4bba03450a4.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230822046-4b87c5c4-8127-4c8a-a1c4-59a08ca8b24d.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230822048-f756db13-591a-4323-9512-e7b68ca46f81.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230822050-d0980f60-7445-45b9-83f4-707f10b90577.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230822051-d7e75cbd-cbc0-48ab-b45d-e59fcc2b4b32.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230822053-7f69653b-a311-4b00-b104-b5b0eabe6e5a.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230822057-e0f9b7e5-f614-4d73-b667-42335ed749b8.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230822059-fcf4e0bc-6207-45a3-a8ea-b9f4f5e8cb17.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230822068-9c215638-74ce-4372-af71-85f7384901bd.png" width="49%">


<img src="" width="49%">

</details>

<details> <summary> zoom-in (Doppler-corrected) </summary>

<img src="https://user-images.githubusercontent.com/93367290/230822001-f3e35448-a654-420d-88cd-c12066829068.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230822005-91be1f33-77d9-41f6-8bc1-3ca802db5f33.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230822007-76dabc19-b630-46aa-b756-fab11f2ca430.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230822008-2a9b5203-56c4-4525-9c4c-0f0e8b1d0f10.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230822010-45b8bd26-f7fe-43a9-8afc-3bb8e506c288.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230822012-0eeed99b-9b23-4e7f-b4a7-93ad67ae6144.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230822013-63a77c8e-4dd2-4f95-80c9-0bbd43721ad7.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230822014-4a8ef31f-1668-490d-a409-e96ad94a2778.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230822018-93e752b6-6931-4d44-becd-560fbbbd56f0.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230822021-48ebf284-2eb5-41b5-8f9f-bd4a5a6cf359.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230822026-c8c737e9-6a10-469c-9976-7d5f27d5a9c5.png" width="49%">

</details>

<br/>

[Back to top](#List) 

<br/>

#### Satellite #11
![dualInp_L1_230310_183551_PRN11_carrierphase_colored](https://user-images.githubusercontent.com/93367290/226902336-56e879be-a38f-4c7d-8db5-200d87ce1859.png)
![dualInp_L1_230310_183551_PRN11_dopplercorrectedphase_colored](https://user-images.githubusercontent.com/93367290/226902307-91b00302-5458-41a9-99b1-dfaee41e4032.png)



<details> <summary> zoom-in </summary>

<img src="https://user-images.githubusercontent.com/93367290/230821883-1963eaff-dae3-475d-bdb5-a4c6d9aa4539.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230821886-2339e317-2fab-4a7e-972f-5810088139ce.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230821887-10110ad3-85c0-4c2e-9067-96d53cb092f8.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230821889-a11e10df-2be3-482d-ac7e-13cdf6525171.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230821891-46c7213a-683c-49b0-b02d-704e0f769b0c.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230821895-1cdd399c-4d3d-4fb4-9eed-eddd3390286d.png" width="49%">


</details>

<br/>



[Back to top](#List) 

<br/>

#### Satellite #19
![dualInp_L1_230310_183551_PRN19_carrierphase_colored](https://user-images.githubusercontent.com/93367290/226902944-72b029d1-1645-4468-9d4d-11dd8e53ef42.png)
![dualInp_L1_230310_183551_PRN19_dopplercorrectedphase_colored](https://user-images.githubusercontent.com/93367290/226902956-0b44f4bd-4bfc-47c6-8564-8cc6da2dfde2.png)

[Back to top](#List)  

<br/>

#### Satellite #20
![dualInp_L1_230310_183551_PRN20_carrierphase_colored](https://user-images.githubusercontent.com/93367290/226903134-800e22f5-9567-4343-97a1-9e3398ac8463.png)
![dualInp_L1_230310_183551_PRN20_dopplercorrectedphase_colored](https://user-images.githubusercontent.com/93367290/226903154-7d71c95d-723e-4abf-8461-447ea78db28d.png)

[Back to top](#List)

<br/>


## Deviations of carrier phase differences
<img src="https://user-images.githubusercontent.com/93367290/230818960-1c98c8d8-e326-4f52-bc6f-a38f585e683a.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230818962-0728af70-5d25-4907-b17b-b396e9988f34.png" width="49%">
<br/>

## Carrier phases recorded in RINEX files  
Once the navigation solution is obtained, RINEX (Receiver Independent Exchange Format; a data format for raw satellite navigation system data) file can be saved.  
The RINEX file includes 
- time (the receiver time of the received signals)  <!-- $\textcolor{cyan}{\textsf{(Need to check what the 'time' indicates.)}}$ -->  
- satellite IDs  
- pseudo-range [meter], carrier phase [cycle], Doppler frequency [Hz], and signal strength of each satellite.


<img src="https://user-images.githubusercontent.com/93367290/231129160-5bd7955b-5ce7-416c-b856-73833b648c6c.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/231129431-425541c5-129c-47eb-802e-8be8c9e9f5f4.png" width="49%">  

<img src="https://user-images.githubusercontent.com/93367290/231129237-15830e40-2e67-4a46-97d5-2151a0e0121b.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/231129248-b1d63404-00cd-4807-9f5c-df3ffa166590.png" width="49%">

* cycle &rarr; second  

<img src="https://user-images.githubusercontent.com/93367290/231917963-3afb60cb-864c-4a02-a297-a54e6ed8999b.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/231917965-67e3942b-e6dd-4ddc-9f12-fac32570f413.png" width="49%">

|     | Difference in Carrier phase | Difference in Doppler-corrected carrier phase |
|:-----:|:-----------------------------:|:-----------------------------------------------:|
|     | mean (deviation)            | mean  (deviation)                                          |
| G19 | -149.56 ns (110.76)         | 112.51 $u\rm s$ (0.11)                         |
| G06 | -150.76 ns (110.76)          | 11.90 $u\rm s$ (0.11)                           |
| G11 | -128.97 ns (110.76)          | 113.52 $u\rm s$ (0.11)                          


<br/>


[Back to top](#List) 

***



# Two bladeRF (Single frequency)

Two antennas are connected to different bladeRF  
&ensp;* GPS 1 is connected to dev6 (both rx1 and rx2 were tested.)  
&ensp;* GPS 2 is connected to dev13 (both rx1 and rx2 were tested.)  
Antenna settings are the same as [Setting for dual inputs](#Setting).

## Observables measured by GNSS-SDR   
![twobladeRF_L1_230405_103433_v2_all_Carrier_phase_cycles](https://user-images.githubusercontent.com/93367290/231324091-b5f9601d-c820-4853-8433-f102f2fdd4cb.png)
![twobladeRF_L1_230405_103433_v2_all_Carrier_Doppler_hz](https://user-images.githubusercontent.com/93367290/231324100-98ea8a3f-fa31-44ca-8725-0ec45a1656e3.png)
![twobladeRF_L1_230405_103433_v2_all_Pseudorange_m](https://user-images.githubusercontent.com/93367290/231324107-430b3a75-f0c5-4ad8-bbe9-3c325da55339.png)

<br/>

## Comparison of carrier phases between two bladeRF

#### Satellite #4  
![twobladeRF_L1_230405_103433_v2_PRN4_carrierphase_colored](https://user-images.githubusercontent.com/93367290/231324164-a0b415d0-5dcf-4ac6-b0ff-5370a63a7e0c.png)


* doppler-corrected carrier phase $=$ (carrier phase) $+$ cumulative sum(doppler shift) $\times \ dt$

![twobladeRF_L1_230405_103433_v2_PRN4_dopplercorrectedphase_colored](https://user-images.githubusercontent.com/93367290/231324230-85a3f6ea-994f-4d34-a5d7-933a8b2423b4.png)


<details> <summary> zoom-in (Carrier phase) </summary>

![twobladeRF_L1_230405_103433_v2_PRN4_carrierphase_colored_0_zoomin](https://user-images.githubusercontent.com/93367290/231324289-ab4ea95b-4579-4bbd-8b6b-b33b9144ba17.png)
![twobladeRF_L1_230405_103433_v2_PRN4_carrierphase_colored_1_zoomin](https://user-images.githubusercontent.com/93367290/231324292-f737715f-4d1d-49b4-8917-8fc7a660dda9.png)
![twobladeRF_L1_230405_103433_v2_PRN4_carrierphase_colored_2_zoomin](https://user-images.githubusercontent.com/93367290/231324293-1f5cc219-4853-40ed-b55d-457ba9cf31b3.png)
![twobladeRF_L1_230405_103433_v2_PRN4_carrierphase_colored_3_zoomin](https://user-images.githubusercontent.com/93367290/231324295-fd861108-37f6-4d5b-ac8b-7e009010c812.png)
![twobladeRF_L1_230405_103433_v2_PRN4_carrierphase_colored_4_zoomin](https://user-images.githubusercontent.com/93367290/231324298-c34227a8-ff70-44b3-8108-e85f0d47ad9d.png)
<img src="" width="49%">

</details>

<details> <summary> zoom-in (Doppler-corrected phase) </summary>

![twobladeRF_L1_230405_103433_v2_PRN4_dopplercorrectedphase_colored_0_zoomin](https://user-images.githubusercontent.com/93367290/231324428-697b4987-d51c-4a64-8356-fc071556145c.png)
![twobladeRF_L1_230405_103433_v2_PRN4_dopplercorrectedphase_colored_1_zoomin](https://user-images.githubusercontent.com/93367290/231324432-de7983a1-066d-4d82-bec8-1b9ad91d28a2.png)
![twobladeRF_L1_230405_103433_v2_PRN4_dopplercorrectedphase_colored_2_zoomin](https://user-images.githubusercontent.com/93367290/231324434-9dca7b0d-b3aa-409f-82fc-ae7c7031ee6a.png)
![twobladeRF_L1_230405_103433_v2_PRN4_dopplercorrectedphase_colored_3_zoomin](https://user-images.githubusercontent.com/93367290/231324436-0650146a-4355-4283-963a-9c8268282eee.png)
![twobladeRF_L1_230405_103433_v2_PRN4_dopplercorrectedphase_colored_4_zoomin](https://user-images.githubusercontent.com/93367290/231324437-1f45981e-08fe-4880-b674-3ed23adf8c1c.png)


</details>

<br/>

#### Satellite #8  
![twobladeRF_L1_230405_103433_v2_PRN8_carrierphase_colored](https://user-images.githubusercontent.com/93367290/231324484-0eb2f18d-d938-4e69-97da-0d3db7743df5.png)
![twobladeRF_L1_230405_103433_v2_PRN8_dopplercorrectedphase_colored](https://user-images.githubusercontent.com/93367290/231324495-ee62cb55-73b6-416b-bd97-f27c03d3bece.png)



<details> <summary> zoom-in (Carrier phase) </summary>

![twobladeRF_L1_230405_103433_v2_PRN8_carrierphase_colored_0_zoomin](https://user-images.githubusercontent.com/93367290/231324506-f9111a43-9a05-4e7a-9626-17880dbbe827.png)


</details>

<details> <summary> zoom-in (Doppler-corrected phase) </summary>

![twobladeRF_L1_230405_103433_v2_PRN8_dopplercorrectedphase_colored_0_zoomin](https://user-images.githubusercontent.com/93367290/231324516-b150dcce-63d0-4601-b2f0-bdb25d962f6c.png)

<img src="" width="49%">

</details>

<br/>

#### Satellite #9  

![twobladeRF_L1_230405_103433_v2_PRN9_carrierphase_colored](https://user-images.githubusercontent.com/93367290/231324598-170274de-eb94-47bd-b64e-4cd788520a24.png)
![twobladeRF_L1_230405_103433_v2_PRN9_dopplercorrectedphase_colored](https://user-images.githubusercontent.com/93367290/231324611-432d80f1-b77e-40a7-b0ab-3b5cf157b149.png)


<details> <summary> zoom-in (Carrier phase) </summary>

![twobladeRF_L1_230405_103433_v2_PRN9_carrierphase_colored_0_zoomin](https://user-images.githubusercontent.com/93367290/231324628-d173d92d-3f8b-44d0-9057-b7d5db09a223.png)
![twobladeRF_L1_230405_103433_v2_PRN9_carrierphase_colored_1_zoomin](https://user-images.githubusercontent.com/93367290/231324632-f0a04a8d-feb6-4176-a6dd-0dc2ea46ea89.png)
![twobladeRF_L1_230405_103433_v2_PRN9_carrierphase_colored_2_zoomin](https://user-images.githubusercontent.com/93367290/231324633-627979f5-5f78-42ac-b7d6-e62637ad6255.png)


</details>

<details> <summary> zoom-in (Doppler-corrected phase) </summary>

![twobladeRF_L1_230405_103433_v2_PRN9_dopplercorrectedphase_colored_0_zoomin](https://user-images.githubusercontent.com/93367290/231324650-50455466-e1c3-457d-82b2-b297417324cb.png)
![twobladeRF_L1_230405_103433_v2_PRN9_dopplercorrectedphase_colored_1_zoomin](https://user-images.githubusercontent.com/93367290/231324654-26caa11f-03b8-4345-b489-24863a8a4f58.png)
![twobladeRF_L1_230405_103433_v2_PRN9_dopplercorrectedphase_colored_2_zoomin](https://user-images.githubusercontent.com/93367290/231324657-ebc588c7-f93c-4b72-8590-3687e563e146.png)


<img src="" width="49%">

</details>

<br/>

#### Satellite #21  

![twobladeRF_L1_230405_103433_v2_PRN21_carrierphase_colored](https://user-images.githubusercontent.com/93367290/231324677-555235bb-1d0d-4168-96fd-3e3949412595.png)
![twobladeRF_L1_230405_103433_v2_PRN21_dopplercorrectedphase_colored](https://user-images.githubusercontent.com/93367290/231324678-f328780b-1702-4601-a5b2-c8a378ff02d0.png)



<details> <summary> zoom-in (Carrier phase) </summary>

![twobladeRF_L1_230405_103433_v2_PRN21_carrierphase_colored_0_zoomin](https://user-images.githubusercontent.com/93367290/231324684-fa373319-6b47-4771-a522-ac18c77519a0.png)



</details>

<details> <summary> zoom-in (Doppler-corrected phase) </summary>

![twobladeRF_L1_230405_103433_v2_PRN21_dopplercorrectedphase_colored_0_zoomin](https://user-images.githubusercontent.com/93367290/231324692-e82474dd-11b8-45ad-9175-a8f85f0082a7.png)

</details>

<br/>

#### Satellite #27  

![twobladeRF_L1_230405_103433_v2_PRN27_carrierphase_colored](https://user-images.githubusercontent.com/93367290/231324719-62546410-1096-4f45-9365-87463886fbb4.png)
![twobladeRF_L1_230405_103433_v2_PRN27_dopplercorrectedphase_colored](https://user-images.githubusercontent.com/93367290/231324723-c077c73b-ceee-4a7a-8330-45afe77b7c2b.png)



<details> <summary> zoom-in (Carrier phase) </summary>

![twobladeRF_L1_230405_103433_v2_PRN27_carrierphase_colored_0_zoomin](https://user-images.githubusercontent.com/93367290/231324734-8249d7e8-90a0-4bbe-aee5-8e5505e4473a.png)


<img src="" width="49%">

</details>

<details> <summary> zoom-in (Doppler-corrected phase) </summary>


![twobladeRF_L1_230405_103433_v2_PRN27_dopplercorrectedphase_colored_0_zoomin](https://user-images.githubusercontent.com/93367290/231324745-74ce9ebd-1294-4260-a8d1-27bfb2e53eb2.png)

</details>

[Back to top](#List) 

<br/>

## Deviations of carrier phase differences

<img src="https://user-images.githubusercontent.com/93367290/231324808-5d8737a6-158c-4470-a3cb-95d670e431cd.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/231324814-4a403461-e9c0-48d5-8c2d-5dd930d4f2d5.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/231324817-1ca0b54c-b383-429b-862e-a312e2d9a5ef.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/231324818-7841348b-0bcb-4e15-90c1-620a15317ae3.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/231324819-27a14b16-ef9b-4b57-b504-450d6d619db9.png" width="49%">

<br/>

[Back to top](#List) 


## Carrier phases recorded in RINEX files  
Once the navigation solution is obtained, RINEX (Receiver Independent Exchange Format; a data format for raw satellite navigation system data) file can be saved.  
The RINEX file includes 
- time (the receiver time of the received signals)  
- satellite IDs  
- pseudo-range [meter], carrier phase [cycle], Doppler frequency [Hz], and signal strength of each satellite.

<img src="https://user-images.githubusercontent.com/93367290/231129602-13b08339-9530-406f-9c56-9afc80436f22.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/231129613-c0b33bb3-c18f-4b88-86cf-23c97a7b4c46.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/231361414-065e7037-bdde-4c13-ac56-f30527960693.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/231361436-a53c16ab-2c04-4af4-b145-b17e2646509c.png" width="49%">  

* cycle &rarr; second  

![RINEX_compare_carrierphase_time_230405_103433_all](https://user-images.githubusercontent.com/93367290/231363150-53e485d8-e0a6-4b92-8685-b585bb988942.png)
![RINEX_compare_dopplercorrectedphase_time_230405_103433_all](https://user-images.githubusercontent.com/93367290/231917912-79c8de04-fb9a-4c45-8abb-209b759c0c73.png)

|     | Difference in Carrier phase | Difference in Doppler-corrected carrier phase |
|:-----:|:-----------------------------:|:-----------------------------------------------:|
|     | mean (deviation)            | mean  (deviation)                                          |
| G04 | -3.57 ns (184.75)           |                                               |
| G08 | -31.55 ns (126.84)          |                                               |
| G09 | -98.49 ns (138.45)          |                                               |
| G27 | 8.88 ns (71.76)             |                                               |

<br/>

[Back to top](#List) 

***

# References  
* GNSS-SDR: https://gnss-sdr.org/docs/  
* Live Map of Satellite Positions: https://in-the-sky.org/satmap_radar.php  
* NAVSTAR GPS: https://www.n2yo.com/satellites/?c=20  
* RINEX ver.2: https://files.igs.org/pub/data/format/rinex211.txt  
* RINEX ver.3: https://files.igs.org/pub/data/format/rinex303.pdf  

<br/>

[Back to top](#List)