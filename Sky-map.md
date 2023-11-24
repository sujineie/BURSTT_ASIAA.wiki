# Contents
1. [Sun imaging](#Sun-on-2023-June-20)  
&ensp; 1.1 [Single frequency, single baseline](#Sun-image-for-450-MHz)  
&ensp; 1.2 [All frequency channels](#Sun-image-for-all-frequency-channels)  

2. [Cyg A imaging](#Cyg-A-on-2023-June-26)  
&ensp; 2.1 [Single frequency, single baseline](#Cyg-A-image-for-450-MHz)   
&ensp; 2.2 [All frequency channels](#Cyg-A-image-for-all-frequency-channels)   

***

# Sun on 2023 June 20

&ensp; * Observation: June 20th, 2023, from 9 am to 12 pm (3 hours)  
&ensp; * Sun transit at 11:55:09  
&ensp; * (RA, Dec) of the Sun ~ (88 $\degree$, 23 $\degree$)  
&ensp; * Visibility recording for 4 antennas (IDs: 2, 6, 10, 14)     


## UV plane fringes of the Sun

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/d1436f40-1359-4f94-a537-53671862f60f" alt="fringes_Sun_uv" width="60%">
<!---<img src="" alt="fringes_Sun_uv_4x4" width="60%">  -->
 
<p><em>Sun fringes in UV plane for 3 hours and 1024 frequency channels from 400 to 800 MHz) <br>Reference: Figure 3 of Peterson, Pen, & Wu (2004) (<a href="https://www.worldscientific.com/doi/pdf/10.1142/S0217732304014288">link</a>)</em></p>
</div>

<br/>

## Sun image at a single frequency channel  

### Sun image for 450 MHz

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/0b758429-2628-4c77-8f50-498c72c42be5" alt="skymap_Sun_450MHz_4m" width="49%">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/837c3346-f1ec-4de8-9512-71da3e155654" alt="skymap_Sun_450MHz_12m" width="49%">

<p align="left"><em>
Sun image in (l, m) space at 450 MHz with the baseline lengths of 4m (left) and 12m (right). The image center is set to be the North Celestial Pole. The grid size in (l, m) space corresponds to ~ 8.5 arcmin.
</em></p>
</div>

<br/>

With the UV grid of (-200, 200, 2000), the max($l$) are max($m$) are 2.5. 
To see more of the dirty beam structure, the plots below are presented up to the max($l$) = 2.5, max($m$) = 2.5.

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/664984d3-e032-4582-b416-e10b4dfc6b89" alt="skymap_Sun_450MHz_4m_wide" width="49%">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/5bddb256-df21-4e43-824e-434091a8d0a6" alt="skymap_Sun_450MHz_12m_wide" width="49%">
</div>

<br/>
<br/>

### Sun image for 610 MHz

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/70664f7b-b97b-4bc4-8bc3-5d0ef2832c64" alt="skymap_Sun_610MHz_4m" width="49%">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/ad311f84-846f-4a5f-9ba2-ce91bcc8134e" alt="skymap_Sun_610MHz_12m" width="49%">
<em>
Sun image in (l, m) space at 610 MHz with the baseline lengths of 4m (left) and 12m (right). The image center is set to be the North Celestial Pole.
</em>
</div>

<br/>

[Back to top](#Contents)

***

## Sun image for all frequency channels

<br/>

1. UV plane fringes for all frequency channels at different baselines.  

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/fd015876-fb85-444b-99c9-8ce2c4217c15" alt="fringes_Sun_uv_6baselines_sep" width="100%">
<p><em>UV image for each baseline. Antennas IDs are noted on the top of each panel.</em></p>
</div>

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/41055dfc-a696-4bb1-9e95-439e7bf0116e" alt="fringes_Sun_uv_6baselines_v2" width="49%">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/b3e862e9-d6ce-4c3c-ab00-7eb7f2f87ce5" alt="fringes_Sun_uv_6baselines_zoomin" width="49%">
<p><em>UV image for all baselines. The UV images for 6 baselines in the upper image are added.</em></p>
</div>

<br/>

2. after simply adding all frequency channels  

The sky images for 1024 frequency channels are added. Since low-frequency components are dominated (see also [upper images](#Sun-image-for-450-MHz)), bandpass calibration is required.  

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/3e4e65f9-8b47-40a5-8763-730013c1c8e9" alt="skymap_Sun_allfreq_4m" width="49%">
<!---
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/25921d69-702d-44a9-8b59-c22c9fb12aad" alt="skymap_Sun_allfreq_12m" width="49%">  -->
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/e54f7874-fb47-4134-8a17-8d577692d625" alt="skymap_Sun_allfreq_12m" width="49%">
</div>

<br/>

3. Visibilities divided by the squared root of auto-correlations.  

* For a single baseline (4-m, antenna IDs 10-14)   
<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/37415ca0-dc08-4e12-a0fa-19a6a168f92d" alt="fringes_Sun_uv_4m_autocorr"  width="45%">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/0916fb09-296b-4c7a-8933-f12faca03ba4" alt="skymap_Sun_allfreq_4m_autocorr"  width="53%">
</div>


* for all baselines  
<!---
<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/1b968219-fd8f-45c7-bbc0-ea6098c5ca78" alt="fringes_Sun_uv_autocorr_allbl" width="49%">  
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/114987e0-f95f-43c6-b2ae-3b5f415db80a" alt="amp_Sun_uv_autocorr_allbl" width="49%">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/62324e25-6bbf-453b-8a56-41307ccbee4d" alt="skymap_Sun_allfreq_autocorr_allbl" width="49%">
<p><em>(left) Amplitude of V(u, v). Note that the visibilities are divided by the squared root of the auto-correlation. For phase, see the upper figure. (right) Sky map for the visibility shown on the left panel. </em></p>
</div>
-->

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/bcabd4ea-580b-43a3-8241-b48d634637c5" alt="amp_Sun_uv_autocorr_allbl" width=49%">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/d1f61043-3d65-474a-85d9-9d4c08905215" alt="skymap_Sun_allfreq_allbl_autocorr" width=49%>
<p><em>(left) Amplitude of V(u, v). Note that the visibilities are divided by the squared root of the auto-correlation. For phase, see the upper figure. (right) Sky map for the visibility shown on the left panel. </em></p>
</div>

![skymap_Sun_allfreq_allbl_autocorr_whole](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/c38b06ae-516a-4e46-93ae-df0ee0245109)

<br/>

4. Simple gain correction: dividing by $\lambda^2$

<!---
<div align="center">  
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/61b436a0-6323-4b62-8da2-a0f4b520b0d0" alt="amp_Sun_uvcal_autocorr_allbl" width="49%">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/0ee6ce0b-a9eb-4b51-9aa6-093fc09d9bfd" alt="skymap_Sun_cal_allfreq_autocorr_allbl" width="49%">
<p><em>(left) Amplitude of V(u, v). Note that the visibilities are divided by the squared root of the auto-correlation and also by lambda squared. For phase, see the upper figure. (right) Sky map for the visibility shown on the left panel. </em></p>
</div>
-->

<div align="center">  
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/c741f0ba-cc41-4608-997e-7dfa60e1fa54" alt="amp_Sun_uvcal_autocorr_allbl" width=49%>  
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/0209bb3b-1c96-41b9-a824-792638dbc928" alt="skymap_Sun_allfreq_allbl_autocorr_lamb" width=49%>
<p><em>(left) Amplitude of V(u, v). Note that the visibilities are divided by the squared root of the auto-correlation and also by lambda squared. For phase, see the upper figure. (right) Sky map for the visibility shown on the left panel. </em></p>
</div>

![skymap_Sun_allfreq_allbl_autocorr_gain_whole](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/d11b2fc0-f9db-4841-a22e-ee332cea0609)



<!---
![skymap_Sun_allfreq_allbl_uvtwice](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/3aec6378-ecbe-474d-a4c7-46d111774065)
-->


<br/>

[Back to top](#Contents)

***

## Cyg A on 2023 June 26

&ensp; * Observation: June 26th, 2023, from 1 am to 4 pm Taiwan Time (3 hours)  
&ensp; * Cyg A transit at 01:39:33  
&ensp; * (RA, Dec) of the Cyg A = (300 $\degree$, 41 $\degree$)  
&ensp; * Visibility recording for 4 antennas (IDs: 2, 6, 10, 14)   

<br/>

### Cyg A image for 450 MHz

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/c75be214-0e8c-4843-a19f-1d72b24f9b9d" alt="skymap_CygA_450MHz_4m" width="49%">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/5127c99e-71d0-4c25-88a5-8cbf74caa9f8" alt="skymap_CygA_450MHz_12m" width="49%">
</div>

<br/>

## Cyg A image for all frequency channels



[Back to top](#Contents)