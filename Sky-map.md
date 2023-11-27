# Contents

** Most pictures are on this <a href="https://docs.google.com/presentation/d/1CXAbu8HUwrMbpLo3BR3PBQlhlGKvHnbbfiEiP0tdsuM/edit?usp=sharing">Google slides</a>  
Available for IAA accounts


1. [Sun imaging](#Sun-on-2023-June-20)  
&ensp; 1.1 [Single frequency, single baseline](#Sun-image-for-450-MHz)  
&ensp; 1.2 [All frequency channels](#Sun-image-for-all-frequency-channels)  
&ensp; &ensp; 1.2.1 [Single baseline](#Sun-image-for-4-m-baseline)  
&ensp; &ensp; 1.2.1 [All baselines](#Sun-image-for-all-baselines)  

2. [Cyg A imaging](#Cyg-A-on-2023-June-26)  
&ensp; 2.1 [Single frequency, single baseline](#Cyg-A-image-for-450-MHz)    
&ensp; 2.2 [All frequency channels](#Cyg-A-image-for-all-frequency-channels)  
&ensp; &ensp; 2.2.1 [Single baseline](#Cyg-A-image-for-4-m-baseline)     
&ensp; &ensp; 2.2.1 [All baselines](#Cyg-A-image-for-all-baselines)     

***

# analysis

```python

# Load visibility data
vis_data.shape = (n_times, n_channels, n_baselines)

u_grid = np.linspace(-35, 35, 700)
v_grid = np.linspace(-35, 35, 700)
uv_data = np.zeros((len(u_grid), len(v_grid), nBl), dtype=np.complex128)

for bl_index in range(nBl):
    for t in range(nWin):
        # Calculate baseline vector
        B = calculate_baseline_vector(t*1.024, bl_meters[bl_index])
        
        # auto-correlation of two antennas
        auto_a = vars()[ant_comb[bl_index][0]]
        auto_b = vars()[ant_comb[bl_index][1]]
        
        for freq_index in range(nChan):
            # Calculate U, V
            frequency = freqs[freq_index] * 1e6
            u = B[0] / (c / frequency)
            v = B[1] / (c / frequency)

            # Find the closest indices in the UV grid
            u_index = np.argmin(np.abs(u_grid - u))
            v_index = np.argmin(np.abs(v_grid - v))

            # Bin visibility data onto UV grid for each frequency
            uv_data[u_index, v_index, bl_index] += (vis_data[t, freq_index, bl_index] / np.sqrt(auto_a[t, freq_index]**2 + auto_b[t,freq_index]**2) / (c/frequency)**2)

            # Find the closest indices in the UV grid for (-u, -v)
            u_index_neg = np.argmin(np.abs(u_grid + u))
            v_index_neg = np.argmin(np.abs(v_grid + v))

            # Bin visibility data onto UV grid at (-u, -v) and take complex conjugate
            uv_data[u_index_neg, v_index_neg, bl_index] += (np.conj(vis_data[t, freq_index, bl_index]) / np.sqrt(auto_a[t, freq_index]**2 + auto_b[t,freq_index]**2) / (c/frequency)**2)


# Fourier Transform to obtain image in (l, m) space
tmp = np.sum(uv_data, axis=2) # V(u, v) for all baselines
#lm_data = np.fft.fftshift(np.fft.ifft2(tmp))
lm_data = np.fft.fftshift(np.fft.ifft2(np.fft.fftshift(tmp)))

u_min = (u_grid[1]-u_grid[0]).round(3) # 0.2
l_max = 1/(2*u_min) # 2.5
l_grid = np.linspace(-l_max, l_max, len(u_grid))
m_grid = l_grid.copy()

plt.pcolormesh(l_grid, m_grid, lm_data.T)
```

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

* baseline = 4m  
![skymap_Sun_450MHz_4m_all](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/e5e6f9cc-6ad0-48e1-a0e0-1af3c68986a4)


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

* baseline = 4m  
![skymap_Sun_610MHz_4m_all](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/1a8175f1-676f-42ac-a148-caf83630e429)


[Back to top](#Contents)

***

## Sun image for all frequency channels

### Sun image for 4-m baseline

1. $V(u, \ m)$

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/d5b10364-fd65-47ba-ba27-835a97ea3c01" alt="Sun_step2-2 _uv_data_4m" width="50%">
</div>


<details> <summary> check uv coverage </summary>

- To check the completeness of the UV coverage

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/d411e5ab-c8d7-492e-b456-c1d263ad832f" alt="checkuv_Sun_uvcoverage_4m" width="49%">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/1490b18d-6d6e-479b-b3ae-7656fad78c56" alt="checkuv_Sun_uvdistance_4m" width="49%">
</div>
</details>

<br/>

* After simple gain calibration

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/2a77f94f-6963-40fa-bff6-3de0e09b458e" alt="Sun_step2-2 _uv_data_gcal_4m" width="50%">
</div>

<br/>


2. np.fft.fftshift( $V(u, \ m)$ )

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/9929c2cf-0be6-4a93-8610-681509f172b5" alt="Sun_step2-3 _fftshift_uv_data_acal_4m" width="50%">
</div>

<br/>

* After simple gain calibration

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/25384ddb-aa91-4527-984e-55a04e847cfa" alt="Sun_step2-3 _fftshift_uv_data_gcal_4m" width="50%">
</div>

<br/>

3. $I(l, \, m)$ = np.fft.fftshift(np.fft.ifft2(np.fft.fftshift( $V(u, \ m)$ )))  

* Before gain calibration

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/b6680312-2ebc-4a49-8aa5-7455eaa2743e" alt="Sun_step3-2 _lm_data_acal_all_4m" width="80%">
</div>

* zoom-in  
<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/c38ba0ba-716e-4917-aa19-6f1dd1549a30" alt="Sun_step3-2 _lm_data_acal_all_zoom_4m" width="80%">
</div>

* After gain calibration   
<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/49c86993-062c-4b58-96aa-2b15634356cf" alt="Sun_step3-2 _lm_data_gcal_all_4m" width="80%">
</div>

* zoom-in  
<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/2f05c8eb-5022-4acd-adad-960ad300b5f2" alt="Sun_step3-2 _lm_data_gcal_all_zoom_4m" width="80%">
</div>

<br/>


[Back to top](#Contents)

***

### Sun image for all baselines

#### 1. UV plane fringes for all frequency channels at different baselines.  

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/fd015876-fb85-444b-99c9-8ce2c4217c15" alt="fringes_Sun_uv_6baselines_sep" width="100%">
<p><em>UV image for each baseline. Antennas IDs are noted on the top of each panel.</em></p>
</div>

<div align="center">
<!---
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/41055dfc-a696-4bb1-9e95-439e7bf0116e" alt="fringes_Sun_uv_6baselines_v2" width="49%">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/b3e862e9-d6ce-4c3c-ab00-7eb7f2f87ce5" alt="fringes_Sun_uv_6baselines_zoomin" width="49%">
-->
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/9d23f96d-7612-4a48-bfd7-9dc0e531b987" alt"Sun_step2-3_fringes_uv_data_acal" width="49%">
<p><em>UV image for all baselines. Figure after the gain calibration is presented.</em></p>
</div>

<br/>

#### 2. after simply adding all frequency channels  

The sky images for 1024 frequency channels are added. Since low-frequency components are dominated (see also [upper images](#Sun-image-for-450-MHz)), bandpass calibration is required.  

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/3e4e65f9-8b47-40a5-8763-730013c1c8e9" alt="skymap_Sun_allfreq_4m" width="49%">
<!---
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/25921d69-702d-44a9-8b59-c22c9fb12aad" alt="skymap_Sun_allfreq_12m" width="49%">  -->
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/e54f7874-fb47-4134-8a17-8d577692d625" alt="skymap_Sun_allfreq_12m" width="49%">
</div>

<br/>


#### **3. Visibilities divided by the squared root of auto-correlations**  


<!---
* For a single baseline (4-m, antenna IDs 10-14)   
<div align="center"><img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/37415ca0-dc08-4e12-a0fa-19a6a168f92d" alt="fringes_Sun_uv_4m_autocorr"  width="45%"><img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/0916fb09-296b-4c7a-8933-f12faca03ba4" alt="skymap_Sun_allfreq_4m_autocorr"  width="53%"></div> -->

##### 3.1. visibility vs FFT-shifted visibility

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/a8c60d8b-e39f-40e3-8015-12960df670e9" alt="Sun_step2-2 _uv_data_acal" width=49%">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/a44f67fd-5eca-4061-b493-443cdff10765" alt="Sun_step2-3 _fftshift_uv_data_acal" width=49%">
<p><em>(left) Visibility after the gain calibration. (right) FFT-shifted visibility. </em></p>
</div>


<!---<div align="center"><img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/1b968219-fd8f-45c7-bbc0-ea6098c5ca78" alt="fringes_Sun_uv_autocorr_allbl" width="49%">  <img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/114987e0-f95f-43c6-b2ae-3b5f415db80a" alt="amp_Sun_uv_autocorr_allbl" width="49%"><img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/62324e25-6bbf-453b-8a56-41307ccbee4d" alt="skymap_Sun_allfreq_autocorr_allbl" width="49%"><p><em>(left) Amplitude of V(u, v). Note that the visibilities are divided by the squared root of the auto-correlation. For phase, see the upper figure. (right) Sky map for the visibility shown on the left panel. </em></p></div>
-->

<!---<div align="center"><img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/bcabd4ea-580b-43a3-8241-b48d634637c5" alt="amp_Sun_uv_autocorr_allbl" width=49%"><img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/7d6f7a11-c3e7-4bfb-9f02-4a692d7df56a" alt="skymap_Sun_allfreq_allbl_autocorr" width=49%><p><em>(left) Amplitude of V(u, v). Note that the visibilities are divided by the squared root of the auto-correlation. For phase, see the upper figure. (right) Sky map for the visibility shown on the left panel. </em></p></div>
-->


<!---![skymap_Sun_allfreq_allbl_autocorr_whole](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/f6d75f10-0737-463c-84ef-9c31da4bb9f0)-->

##### 3.2. sky image

![Sun_step3-2 _lm_data_acal_all](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/090ae275-cce6-4cde-b8de-743a514cbbd1)

* zoom-in

![Sun_step3-2 _lm_data_acal_all_zoom](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/321a7819-44fc-4602-aed6-7f813e01f839)


<br/>

<br/>

<br/>


#### **4. Simple gain correction: dividing by $\lambda^2$**

##### 4.1. visibility vs FFT-shifted visibility

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/a9e70660-c00a-4b90-87f0-52925448a66e" alt="Sun_step2-2 _uv_data_gcal" width=49%">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/5ffa3627-4d43-4d59-a2a5-f8357f6dc4f0" alt="Sun_step2-3 _fftshift_uv_data_gcal" width=49%>
<p><em>(left) Visibility after the gain calibration. (right) FFT-shifted visibility. </em></p>
</div>


<!---
<div align="center"><img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/61b436a0-6323-4b62-8da2-a0f4b520b0d0" alt="amp_Sun_uvcal_autocorr_allbl" width="49%"><img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/0ee6ce0b-a9eb-4b51-9aa6-093fc09d9bfd" alt="skymap_Sun_cal_allfreq_autocorr_allbl" width="49%"><p><em>(left) Amplitude of V(u, v). Note that the visibilities are divided by the squared root of the auto-correlation and also by lambda squared. For phase, see the upper figure. (right) Sky map for the visibility shown on the left panel. </em></p></div>
-->

<!---
<div align="center">  <img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/c741f0ba-cc41-4608-997e-7dfa60e1fa54" alt="amp_Sun_uvcal_autocorr_allbl" width=49%>  <img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/7aedb045-4187-447d-8f54-e66925f218b8" alt="skymap_Sun_allfreq_allbl_autocorr_lamb" width=49%><p><em>(left) Amplitude of V(u, v). Note that the visibilities are divided by the squared root of the auto-correlation and also by lambda squared. For phase, see the upper figure. (right) Sky map for the visibility shown on the left panel. </em></p></div> -->


<!---![skymap_Sun_allfreq_allbl_autocorr_gain_whole](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/a3ec0a86-9d09-4ad4-a1de-d1d2acf5d8ba)-->


<!---
![skymap_Sun_allfreq_allbl_uvtwice](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/3aec6378-ecbe-474d-a4c7-46d111774065)
-->

<details> <summary> Verify V(u,v) by adding the conjugate parts each other </summary>  

![Sun_step2-4 _uv_data_gcal_sum](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/de9dccf5-eee2-4227-9fb0-d2f80db52dec)
</details>

##### 4.2. Sky image  


![Sun_step3-2 _lm_data_gcal_all](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/ffbd3fa1-7e3e-4694-a0fc-d2262b434d7c)


* zoom-in  

![Sun_step3-2 _lm_data_gcal_all_zoom](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/361d2a66-fde9-46b4-af2b-d88c6d987513)


<br/>

[Back to top](#Contents)

***

## Cyg A on 2023 June 26

&ensp; * Observation: June 26th, 2023, from 1 am to 4 pm Taiwan Time (3 hours)  
&ensp; * Cyg A transit at 01:39:33  
&ensp; * (RA, Dec) of the Cyg A = (300 $\degree$, 41 $\degree$)  
&ensp; * Visibility recording for 4 antennas (IDs: 2, 6, 10, 14)   

Note. At 400 MHz, Sun flux ~ 4.6e5 Jy, Cyg A flux ~ 3500 Jy
<br/>

### Cyg A image for 450 MHz

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/6f21599b-424a-4a73-8300-c2dd288f2d9d" alt="skymap_CygA_450MHz_4m" width="49%">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/0ea409ec-4394-40aa-b9eb-a92621dbcc7f" alt="skymap_CygA_450MHz_12m" width="49%">
</div>

<br/>

### Cyg A image for 610 MHz

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/5f4977f7-b794-45e1-ae53-ea2067f676ad" alt="skymap_CygA_610MHz_4m" width="49%">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/5098c965-6a3c-4012-a156-bd3f40707679" alt="skymap_CygA_610MHz_12m" width="49%">
</div>

<br/>

## Cyg A image for all frequency channels

### Cyg-A image for 4-m baseline

#### 1. visibility vs FFT-shifted visibility

* After gain calibation

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/a1f3bcc3-d9ff-49bd-b035-6dd7ac4002c8" alt="CygA_step2-2 _uv_data_gcal_4m" width=49%">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/0254b9c9-1397-4ab7-bc14-a79b63d2a1e9" alt="ygA_step2-3 _fftshift_uv_data_gcal_4m" width=49%">
<p><em>(left) Visibility after the gain calibration. (right) FFT-shifted visibility. </em></p>
</div>

#### 2. sky image

* raw visibility  

![CygA_step3-2 _lm_data_all_4m](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/eadc6ee1-bf1a-4e93-bdd8-7edd1c90a318)


* after divided by sqrt(auto-corr)  

![CygA_step3-2 _lm_data_acal_all_4m](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/7f7bcc91-3164-44ec-8a4f-06a1c8259059)


* after gain calibration  

![CygA_step3-2 _lm_data_gcal_all_4m](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/af2b281e-adfb-4f20-b94e-db4acc3a94c3)


### Cyg-A-image-for-all-baselines

#### 1. UV plane fringes of the Cyg A

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/6a85fd8d-4bbe-4ccb-b43b-4d99a8b16d7c" alt="CygA_step2-3 _fringes_uv_data" width=50%>
<p><em>UV image for all baselines taken on 2023 June 26th from 1 am to 4 am Taiwan Time.</em></p>
</div>

<br/>

#### 2. Raw visibility

##### 2.1. visibility vs FFT-shifted visibility  

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/29195f44-3809-4958-801a-e42d4fead426" alt="CygA_step2-2 _uv_data" width=49%">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/e672512a-15aa-4497-9151-57505651e30d" alt="CygA_step2-3 _fftshift_uv_data" width=49%">
<p><em>(left) Visibility after the gain calibration. (right) FFT-shifted visibility. </em></p>
</div>

##### 2.2. Sky map
![CygA_step3-2 _lm_data_all](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/4e7d9248-a6e1-4def-86a1-15cd2faa015f)



#### 3. Visibilities divided by the squared root of auto-correlations

##### 3.1. visibility vs FFT-shifted visibility  

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/67f4ca29-4dc6-4876-a7c5-0b81d089f146" alt="CygA_step2-2 _uv_data_acal" width=49%">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/d4ed3f6b-2a68-4c7e-a395-bf07792c514b" alt="CygA_step2-3 _fftshift_uv_data_acal" width=49%">
<p><em>(left) Visibility after the gain calibration. (right) FFT-shifted visibility. </em></p>
</div>

<br/>

##### 3.2. sky image

![CygA_step3-2 _lm_data_acal_all](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/880b2354-73f1-4868-9fde-2dab2e18c964)


<br/>

#### 4. Simple gain correction: dividing by $\lambda^2$

##### 4.1. visibility vs FFT-shifted visibility  

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/c338669d-351d-4aeb-9029-a3b03452aba2" alt="CygA_step2-2 _uv_data_gcal" width=49%">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/a1b393f7-e5d0-4c83-8b53-d263b2f0c847" alt="CygA_step2-3 _fftshift_uv_data_gcal" width=49%">
<p><em>Sky image of the Cyg A. (left) scaled to the data, (right) scaled as the Sun image</em></p>
</div>

<br/>

##### 4.2. sky image

![CygA_step3-2 _lm_data_gcal_all](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/29829b50-0d04-470b-a961-47dffc0de84a)



<br/>

[Back to top](#Contents)