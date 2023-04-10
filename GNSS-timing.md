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

<img src="https://user-images.githubusercontent.com/93367290/226899984-74043ebc-f734-4263-9119-0706d724dd41.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226900007-fc944e40-1ab4-470a-a4b7-62616bfda0f0.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226900016-fcca519e-1d4f-40b9-9970-290ddcb2ef28.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226900101-641c5e1a-d486-4c9a-8776-2f56ee0a9c7d.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226900110-e7023d36-804c-44c9-8820-bae9ab78b7e3.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226900129-57870915-0522-4a7d-886d-47aef751ebbf.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226900160-7cfe8390-0c90-4f6f-8e3b-01fa24f26c88.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226900238-af45ba9d-c36a-42b3-8543-414a0c7c556d.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226900246-681b428f-874e-4159-bed3-f9ee8190c157.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226900262-051e45dc-5e74-4c67-a020-0bb635978630.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226900276-9b0041e1-6f5a-470c-9e9f-af414d8d4d77.png" width="49%">



<img src="" width="49%">

</details>

<details> <summary> zoom-in (Doppler-corrected) </summary>

<img src="https://user-images.githubusercontent.com/93367290/226909013-c05f291d-8aa9-48ea-a006-61d713946261.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226909021-78523f88-65ff-4daa-9d88-e8ddec68062f.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226909032-15b8900d-a2e2-4929-a09c-d9e953219faa.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226909044-0552bb14-67e5-4634-831f-f38c4e3f0856.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226909056-2a61040f-b5b9-4170-a1d5-eddf62dd8006.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226909073-c5e23a7c-e69c-4583-bf21-dc40e833bb10.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226909084-86f559b3-e959-48bc-a085-1cc6b818df50.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226909098-f367e445-f4a2-43da-b829-a37b9bb52c5c.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226909113-43b5e922-3873-4967-9e47-e10bab70d222.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226909118-3a03a249-052d-4d25-a3ef-a5b64c7eaaab.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226909387-51f86d48-af6b-4416-9d29-89836ed2fc6d.png" width="49%">

</details>

<br/>

[Back to top](#List) 

<br/>

#### Satellite #11
![dualInp_L1_230310_183551_PRN11_carrierphase_colored](https://user-images.githubusercontent.com/93367290/226902336-56e879be-a38f-4c7d-8db5-200d87ce1859.png)
![dualInp_L1_230310_183551_PRN11_dopplercorrectedphase_colored](https://user-images.githubusercontent.com/93367290/226902307-91b00302-5458-41a9-99b1-dfaee41e4032.png)



<details> <summary> zoom-in </summary>

<img src="https://user-images.githubusercontent.com/93367290/226902408-1ba73d50-b77b-44a9-bfb3-e06fdaf89781.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226902432-069fd464-22b0-4872-86b8-0e12699c7fda.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226902449-b41cb5b8-5999-4548-a261-b4ad9860aaed.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226902463-81db39d4-dcb8-4b4a-b67f-baa4f6e85d1c.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226902471-99666a26-0c19-42b7-8934-7a08632115e0.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/226902484-d02c799a-2d1d-49b6-a8ed-0e11102ffce8.png" width="49%">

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


***





# Two bladeRF (Single frequency)

Two antennas are connected to different bladeRF  
&ensp;* GPS 1 is connected to dev6 (both rx1 and rx2 were tested.)  
&ensp;* GPS 2 is connected to dev13 (both rx1 and rx2 were tested.)  
Antenna settings are the same as [Setting for dual inputs](#Setting).

## Observables measured by GNSS-SDR   
![twobladeRF_L1_230405_103433_all_Carrier_phase_cycles](https://user-images.githubusercontent.com/93367290/230806194-9745e476-105a-4c11-bf0b-a9fa496bc3c0.png)
![twobladeRF_L1_230405_103433_all_Carrier_Doppler_hz](https://user-images.githubusercontent.com/93367290/230806197-ed339031-e065-460c-925b-14b7cbdeb75f.png)
![twobladeRF_L1_230405_103433_all_Pseudorange_m](https://user-images.githubusercontent.com/93367290/230806201-3fa02817-c87e-4f05-b538-fcd56d91e09e.png)

<br/>

## Comparison of carrier phases between two bladeRF

#### Satellite #4  
![twobladeRF_L1_230405_103433_PRN4_carrierphase_colored](https://user-images.githubusercontent.com/93367290/230806245-397e5399-36c7-4d52-9ab6-ddfd81be3390.png)

* doppler-corrected carrier phase $=$ (carrier phase) $+$ cumulative sum(doppler shift) $\times \ dt$

![twobladeRF_L1_230405_103433_PRN4_dopplercorrectedphase_colored](https://user-images.githubusercontent.com/93367290/230817318-708d693e-4dab-4b14-ba06-ded1320aa0d3.png)



<details> <summary> zoom-in (Carrier phase) </summary>

![twobladeRF_L1_230405_103433_PRN4_carrierphase_colored_0_zoomin](https://user-images.githubusercontent.com/93367290/230817018-e1d461ee-0dc2-432a-8e7f-60b3f63bab72.png)
![twobladeRF_L1_230405_103433_PRN4_carrierphase_colored_1_zoomin](https://user-images.githubusercontent.com/93367290/230817021-fa2d7cfb-6eb1-4385-a695-1a31c5e65bf0.png)
<img src="https://user-images.githubusercontent.com/93367290/230817024-f1e02c5a-86f5-4ff2-885e-5ff39e336607.png" width="49%">
![twobladeRF_L1_230405_103433_PRN4_carrierphase_colored_3_zoomin](https://user-images.githubusercontent.com/93367290/230817026-3ae18fc3-8797-44ee-b0f8-80057a7e10cf.png)
![twobladeRF_L1_230405_103433_PRN4_carrierphase_colored_4_zoomin](https://user-images.githubusercontent.com/93367290/230817027-f0928ca7-3a85-4c47-92ef-4ec97da0324e.png)
![twobladeRF_L1_230405_103433_PRN4_carrierphase_colored_5_zoomin](https://user-images.githubusercontent.com/93367290/230817029-504f9b06-69aa-4d87-b415-4b9e462e7ecf.png)
![twobladeRF_L1_230405_103433_PRN4_carrierphase_colored_6_zoomin](https://user-images.githubusercontent.com/93367290/230817031-ced8171d-25d5-492a-8f80-26aa913db46a.png)
<img src="" width="49%">

</details>

<details> <summary> zoom-in (Doppler-corrected phase) </summary>

![twobladeRF_L1_230405_103433_PRN4_dopplercorrectedphase_colored_0_zoomin](https://user-images.githubusercontent.com/93367290/230817355-09c153ed-2310-4b07-b54b-f7ebaeb8520a.png)
![twobladeRF_L1_230405_103433_PRN4_dopplercorrectedphase_colored_1_zoomin](https://user-images.githubusercontent.com/93367290/230817358-6d61be41-5feb-407a-a02e-fe7efdeb50cd.png)
<img src="https://user-images.githubusercontent.com/93367290/230817360-3f4869fd-df2c-466e-9373-3c8e5e088b57.png" width="49%">
![twobladeRF_L1_230405_103433_PRN4_dopplercorrectedphase_colored_3_zoomin](https://user-images.githubusercontent.com/93367290/230817362-51d59471-27e9-4f06-b7c3-3f476103603f.png)
![twobladeRF_L1_230405_103433_PRN4_dopplercorrectedphase_colored_4_zoomin](https://user-images.githubusercontent.com/93367290/230817364-34018820-3ea9-4bf0-89c2-a01145933904.png)
![twobladeRF_L1_230405_103433_PRN4_dopplercorrectedphase_colored_5_zoomin](https://user-images.githubusercontent.com/93367290/230817367-6fa4d389-f112-4f33-9ae4-9200fd757058.png)
![twobladeRF_L1_230405_103433_PRN4_dopplercorrectedphase_colored_6_zoomin](https://user-images.githubusercontent.com/93367290/230817369-ef1fa432-9726-4f87-ba12-8c866e3ca32d.png)

</details>

<br/>

#### Satellite #7  
![twobladeRF_L1_230405_103433_PRN7_carrierphase_colored](https://user-images.githubusercontent.com/93367290/230806638-c35de094-649a-497c-86df-019237cd4f77.png)
![twobladeRF_L1_230405_103433_PRN7_dopplercorrectedphase_colored](https://user-images.githubusercontent.com/93367290/230817406-9a799d8b-0b7e-4f86-aa2b-ffedaba89d04.png)


<details> <summary> zoom-in (Carrier phase) </summary>

![twobladeRF_L1_230405_103433_PRN7_carrierphase_colored_0_zoomin](https://user-images.githubusercontent.com/93367290/230817642-a774e995-85bb-44e3-a795-a68aadca87ab.png)

</details>

<details> <summary> zoom-in (Doppler-corrected phase) </summary>

![twobladeRF_L1_230405_103433_PRN7_dopplercorrectedphase_colored_0_zoomin](https://user-images.githubusercontent.com/93367290/230817415-ededd4c6-69e7-4a19-895c-ee8088ab9868.png)
<img src="" width="49%">

</details>

<br/>

#### Satellite #8  

![twobladeRF_L1_230405_103433_PRN8_carrierphase_colored](https://user-images.githubusercontent.com/93367290/230806703-b505d4ad-1bc4-4cde-a95f-c8c9d877b4a3.png)
![twobladeRF_L1_230405_103433_PRN8_dopplercorrectedphase_colored](https://user-images.githubusercontent.com/93367290/230817447-7a394e7f-536f-4e1e-a894-62dcce103e4e.png)


<details> <summary> zoom-in (Carrier phase) </summary>

![twobladeRF_L1_230405_103433_PRN8_carrierphase_colored_0_zoomin](https://user-images.githubusercontent.com/93367290/230817680-bda190ce-22a7-4a5f-8fb4-37532a1b8ab6.png)


</details>

<details> <summary> zoom-in (Doppler-corrected phase) </summary>

![twobladeRF_L1_230405_103433_PRN8_dopplercorrectedphase_colored_0_zoomin](https://user-images.githubusercontent.com/93367290/230817464-8bf9320d-bc85-4d6b-8c7f-ea6c7bcaf23b.png)
<img src="" width="49%">

</details>

<br/>

#### Satellite #9  

![twobladeRF_L1_230405_103433_PRN9_carrierphase_colored](https://user-images.githubusercontent.com/93367290/230806778-8e7463a6-9eb7-43b2-bbe6-538fff5091ed.png)
![twobladeRF_L1_230405_103433_PRN9_dopplercorrectedphase_colored](https://user-images.githubusercontent.com/93367290/230817493-8f8a8bf5-609b-4924-bdf1-705456c65405.png)

<details> <summary> zoom-in (Carrier phase) </summary>

![twobladeRF_L1_230405_103433_PRN9_carrierphase_colored_0_zoomin](https://user-images.githubusercontent.com/93367290/230817783-3bfc7438-4aae-4560-b089-20f83db73662.png)
![twobladeRF_L1_230405_103433_PRN9_carrierphase_colored_1_zoomin](https://user-images.githubusercontent.com/93367290/230817786-41db1b64-c9d0-40bf-a7fd-7ea56253c43c.png)
![twobladeRF_L1_230405_103433_PRN9_carrierphase_colored_2_zoomin](https://user-images.githubusercontent.com/93367290/230817790-f3746190-e4f9-4de3-9833-9b8528338f65.png)

</details>

<details> <summary> zoom-in (Doppler-corrected phase) </summary>

![twobladeRF_L1_230405_103433_PRN9_dopplercorrectedphase_colored_0_zoomin](https://user-images.githubusercontent.com/93367290/230817823-ced42145-6e71-4b59-aa42-a22a6b0823cb.png)
![twobladeRF_L1_230405_103433_PRN9_dopplercorrectedphase_colored_1_zoomin](https://user-images.githubusercontent.com/93367290/230817828-370d1b5e-90ef-4c3d-9100-9e8cd106e32d.png)
![twobladeRF_L1_230405_103433_PRN9_dopplercorrectedphase_colored_2_zoomin](https://user-images.githubusercontent.com/93367290/230817830-b788e8a4-4226-4403-9c6e-5cb48b109581.png)

<img src="" width="49%">

</details>

<br/>

#### Satellite #21  

![twobladeRF_L1_230405_103433_PRN21_carrierphase_colored](https://user-images.githubusercontent.com/93367290/230806854-42ba0bcb-fb66-4ed5-a177-db18b0b29a10.png)
![twobladeRF_L1_230405_103433_PRN21_dopplercorrectedphase_colored](https://user-images.githubusercontent.com/93367290/230817851-a387012e-7fba-4ee8-b8de-7446f81ea2fe.png)


<details> <summary> zoom-in (Carrier phase) </summary>

![twobladeRF_L1_230405_103433_PRN21_carrierphase_colored_0_zoomin](https://user-images.githubusercontent.com/93367290/230818195-de941fc5-257c-4d3a-9bcd-8643db69f9fb.png)
![twobladeRF_L1_230405_103433_PRN21_carrierphase_colored_1_zoomin](https://user-images.githubusercontent.com/93367290/230818201-5443fc8a-53fe-4df8-8c3e-5642bdea7c8a.png)


</details>

<details> <summary> zoom-in (Doppler-corrected phase) </summary>

![twobladeRF_L1_230405_103433_PRN21_dopplercorrectedphase_colored_0_zoomin](https://user-images.githubusercontent.com/93367290/230818216-c76219cf-3a73-4cda-b8cc-1b64dc6cb773.png)
![twobladeRF_L1_230405_103433_PRN21_dopplercorrectedphase_colored_1_zoomin](https://user-images.githubusercontent.com/93367290/230818219-59d46a4f-3e84-42f8-a38c-c43b8fa31c41.png)

</details>

<br/>

#### Satellite #27  

![twobladeRF_L1_230405_103433_PRN27_carrierphase_colored](https://user-images.githubusercontent.com/93367290/230806916-f1582e0b-ad41-4c1f-8d8c-0405cf289c6a.png)
![twobladeRF_L1_230405_103433_PRN27_dopplercorrectedphase_colored](https://user-images.githubusercontent.com/93367290/230818254-a2aec168-1102-45a9-a7ef-5d609f180a66.png)


<details> <summary> zoom-in (Carrier phase) </summary>

![twobladeRF_L1_230405_103433_PRN27_carrierphase_colored_0_zoomin](https://user-images.githubusercontent.com/93367290/230818280-cf47583b-2ab5-4d96-932b-cb1cdb0864b8.png)

<img src="" width="49%">

</details>

<details> <summary> zoom-in (Doppler-corrected phase) </summary>

![twobladeRF_L1_230405_103433_PRN27_dopplercorrectedphase_colored_0_zoomin](https://user-images.githubusercontent.com/93367290/230818286-dafcb32b-27cd-47ed-bc0f-248a5105e6c8.png)

</details>

[Back to top](#List) 

<br/>

## Deviations of carrier phase differences

<img src="https://user-images.githubusercontent.com/93367290/230819534-558887d6-6bc3-498a-88f0-a7676b389694.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230819562-25e7bdc6-1260-4359-b991-5c151f8d8c44.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230819563-9071eaf2-15fc-44d1-9954-35249480ede7.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230819565-1bb53cbd-3803-4027-8e62-2e88337c95d6.png" width="49%">
<img src="https://user-images.githubusercontent.com/93367290/230819568-a052d604-ba58-4088-95d5-18b56d847aba.png" width="49%">


[Back to top](#List) 

<br/>
***

# References  
* GNSS-SDR: https://gnss-sdr.org/docs/  
* Live Map of Satellite Positions: https://in-the-sky.org/satmap_radar.php  
* NAVSTAR GPS: https://www.n2yo.com/satellites/?c=20  

[Back to top](# List)