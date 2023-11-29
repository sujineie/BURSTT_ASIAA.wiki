# Contents

** Most pictures are on this <a href="https://docs.google.com/presentation/d/1CXAbu8HUwrMbpLo3BR3PBQlhlGKvHnbbfiEiP0tdsuM/edit?usp=sharing">Google slides</a>  
Available for IAA accounts


1. [Sun imaging](#Sun-on-2023-June-20)  
&ensp; 1.1 [Single frequency, single baseline](#Sun-image-at-a-single-frequency-channel)  
&ensp; 1.2 [All frequency channels](#Sun-image-for-all-frequency-channels)  
&ensp; &ensp; 1.2.1 [Single baseline](#Sun-image-for-4-m-baseline)  
&ensp; &ensp; 1.2.1 [All baselines](#Sun-image-for-all-baselines)  

2. [Cyg A imaging](#Cyg-A-on-2023-June-26)  
&ensp; 2.1 [Single frequency, single baseline](#Cyg-A-image-at-a-single-frequency-channel)    
&ensp; 2.2 [All frequency channels](#Cyg-A-image-for-all-frequency-channels)  
&ensp; &ensp; 2.2.1 [Single baseline](#Cyg-A-image-for-4-m-baseline)     
&ensp; &ensp; 2.2.1 [All baselines](#Cyg-A-image-for-all-baselines)     

***

# analysis

```python

# Load visibility data
vis_data.shape = (n_times, n_channels, n_baselines)

u_grid = np.linspace(-35, 35, 701)
v_grid = np.linspace(-35, 35, 701)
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
lm_data = np.fft.fftshift(np.fft.ifft2(np.fft.ifftshift(tmp)))

u_min = (u_grid[1]-u_grid[0]).round(3) # 0.2
l_max = 1/(2*u_min) # 2.5
l_grid = np.linspace(-l_max, l_max, len(u_grid))
m_grid = l_grid.copy()

plt.pcolormesh(l_grid, m_grid, lm_data.T, shading='nearest')
```

***

# Sun on 2023 June 20

&ensp; * Observation: June 20th, 2023, from 9 am to 12 pm (3 hours)  
&ensp; * Sun transit at 11:55:09  
&ensp; * (RA, Dec) of the Sun ~ (88 $\degree$, 23 $\degree$)  
&ensp; * Visibility recording for 4 antennas (IDs: 2, 6, 10, 14)     


## UV plane fringes of the Sun

<div align="center">

<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/c23b34d2-b66e-4319-8e0a-a0be0e7e0c88" alt="Sun_step2-2_fringes_uv_data" width="60%">
<!---<img src="" alt="fringes_Sun_uv_4x4" width="60%">  -->
 
<p><em>Sun fringes in UV plane for 3 hours and 1024 frequency channels from 400 to 800 MHz) <br>Reference: Figure 3 of Peterson, Pen, & Wu (2004) (<a href="https://www.worldscientific.com/doi/pdf/10.1142/S0217732304014288">link</a>)</em></p>
</div>

<br/>

## Sun image at a single frequency channel  

<details> <summary> click to see details </summary> 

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

</details> 

[Back to top](#Contents)

***

## Sun image for all frequency channels

### Sun image for 4-m baseline

1. $V(u, \ m)$
<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/18c8fda4-7698-4a20-a67f-1ed6bb44d457" alt="Sun_step2-2 _uv_data_4m" width="50%">
</div>

<br/>

* After simple gain calibration

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/6846f266-4c86-4c86-85f2-8525bbdce493" alt="Sun_step2-3 _uv_data_gcal_4m"  width="50%">
</div>

<br/>


2. np.fft.fftshift( $V(u, \ m)$ )

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/8fbf2503-e595-4f9a-b00a-0b15ed6dd514" alt="Sun_step2-3 _fftshift_uv_data_4m" width="50%">
</div>

<br/>

* After simple gain calibration

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/9803c951-0edd-4a28-831c-7180f9edae57" alt="Sun_step2-3 _fftshift_uv_data_gcal_4m" width="50%">
</div>

<br/>

3. $I(l, \, m)$ = np.fft.fftshift(np.fft.ifft2(np.fft.fftshift( $V(u, \ m)$ )))  

* Before gain calibration

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/5ac621b2-ab37-4e0e-b50d-471352f95805" alt="Sun_step3-2 _lm_data_all_4m" width="80%">
</div>


* zoom-in  
<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/a7d08b05-7ebf-48b8-8163-b3879dc4974b" alt="Sun_step3-2 _lm_data_all_zoom_4m" width="80%">
</div>


* After gain calibration   
<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/cd3f9cd0-1378-4b4d-8166-3a18f0a6a8d7" alt="Sun_step3-2 _lm_data_gcal_all_4m" width="80%">
</div>


* zoom-in  
<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/8406c9e2-92fd-4a4f-92d5-fdd709fa6f85" alt="Sun_step3-2 _lm_data_gcal_all_zoom_4m" width="80%">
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
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/c23b34d2-b66e-4319-8e0a-a0be0e7e0c88" alt="Sun_step2-2_fringes_uv_data" width="49%">
<p><em>UV image for all baselines. Same as the first figure on this page.</em></p>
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

##### 3.1. visibility vs FFT-shifted visibility

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/119cc3ba-58bb-49b2-8a54-80a7bc706e0d" alt="Sun_step2-3_uv_data_acal" width=49%">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/d539ebf8-8055-4602-98e5-3f8fde4f5aaa" alt="Sun_step2-3_fftshift_uv_data_acal" width=49%">
<p><em>(left) Visibility after the gain calibration. (right) FFT-shifted visibility. </em></p>
</div>


##### 3.2. sky image

![Sun_step3-2 _lm_data_acal_all](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/1e83c2a7-8785-4f61-a240-9d5980e2d4e6)

* zoom-in

![Sun_step3-2 _lm_data_acal_all_zoom](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/06cecde8-13e2-4e05-af1f-95a30cc5a267)


<br/>

<br/>

<br/>


#### **4. Simple gain correction: dividing by $\lambda^2$**

##### 4.1. visibility vs FFT-shifted visibility

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/56cbaa00-0884-4060-8f4e-db367915544b" alt="Sun_step2-3_uv_data_gcal" width=49%">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/03da3ba8-7165-4d2a-96ab-ac8562f9693b" alt="Sun_step2-3_fftshift_uv_data_gcal" width=49%>
<p><em>(left) Visibility after the gain calibration. (right) FFT-shifted visibility. </em></p>
</div>

##### 4.2. Sky image  

![Sun_step3-2 _lm_data_gcal_all](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/92915773-a2d7-4d38-8522-c99ce5496c4d)

* zoom-in  

![Sun_step3-2 _lm_data_gcal_all_zoom](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/4b56b97d-495e-41a4-9c10-709cc1f043ba)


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

## Cyg-A image at a single frequency channel

<details> <summary> click to see details </summary> 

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

</details>
<br/>

## Cyg A image for all frequency channels

### Cyg-A image for 4-m baseline

#### 1. visibility vs FFT-shifted visibility

* After gain calibation  
<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/78d0bb0d-8e5e-4231-bd53-27c015e8da40" alt="CygA_step2-3 _uv_data_gcal_4m" width=49%">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/c6f839ed-756a-4e30-bf4a-8360f4af5fc7" alt="CygA_step2-3 _fftshift_uv_data_gcal_4m" width=49%">
<p><em>(left) Visibility after the gain calibration. (right) FFT-shifted visibility. </em></p>
</div>


#### 2. sky image

* raw visibility  

![CygA_step3-2 _lm_data_gcal_all_4m](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/fb333693-e892-4304-b059-80c3e1f3c808)

* after divided by sqrt(auto-corr)  

![CygA_step3-2 _lm_data_acal_all_4m](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/7dee75b3-4eca-4f5a-af18-7d0c356b39f7)

** zoom-in

![CygA_step3-2 _lm_data_acal_all_zoom_4m](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/47c998e2-ad16-427d-8bee-7b30c7e11a25)


* after gain calibration  

![CygA_step3-2 _lm_data_gcal_all_zoom_4m](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/e8bcb7c3-0fb0-48a3-b974-bee315b94fda)

** zoom-in

![CygA_step3-2 _lm_data_gcal_all_zoom_4m](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/260d2e81-1237-4fd5-923b-a1773d7a9387)



### Cyg-A-image-for-all-baselines

#### 1. UV plane fringes of the Cyg A

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/8155bed5-6512-49da-92e9-72c570060e41" alt="CygA_step2-2 _fringes_uv_data" width=50%>
<p><em>UV image for all baselines taken on 2023 June 26th from 1 am to 4 am Taiwan Time.</em></p>
</div>

<br/>

#### 2. Raw visibility

##### 2.1. visibility vs FFT-shifted visibility  

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/b735904a-318f-48d4-a599-f09ca725f9ba" alt="CygA_step2-3 _uv_data" width=49%">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/c04a3877-b93d-48f6-b413-06cf76058908" alt="CygA_step2-3 _fftshift_uv_data" width=49%">
<p><em>(left) Visibility after the gain calibration. (right) FFT-shifted visibility. </em></p>
</div>

##### 2.2. Sky map  

![CygA_step3-2 _lm_data_all](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/70bf2543-29e9-4bf2-98a2-32a85d5f7252)


#### 3. Visibilities divided by the squared root of auto-correlations

##### 3.1. visibility vs FFT-shifted visibility  

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/e818b40e-3c7d-4e76-8f61-b50d918b454e" alt="CygA_step2-3 _uv_data_acal" width=49%">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/f287b208-6a68-4d25-8cdd-f83bff3245da" alt="CygA_step2-3 _fftshift_uv_data_acal" width=49%">
<p><em>(left) Visibility after the gain calibration. (right) FFT-shifted visibility. </em></p>
</div>

<br/>

##### 3.2. sky image

![CygA_step3-2 _lm_data_acal_all](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/6487591a-df03-49a0-91d5-b8cbccdb23dd)

* zoom-in

![CygA_step3-2 _lm_data_acal_all_zoom](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/37467da8-970a-4058-a57c-d339faf740fd)


<br/>

#### 4. Simple gain correction: dividing by $\lambda^2$

##### 4.1. visibility vs FFT-shifted visibility  

<div align="center">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/d8c5555e-b18e-4d87-8f0c-a28803bd44b3" alt="CygA_step2-3 _uv_data_gcal" width=49%">
<img src="https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/6a053455-b858-4c30-a55e-60533a51ceda" alt="CygA_step2-3 _fftshift_uv_data_gcal" width=49%">
<p><em>Sky image of the Cyg A. (left) scaled to the data, (right) scaled as the Sun image</em></p>
</div>

<br/>

##### 4.2. sky image

![CygA_step3-2 _lm_data_gcal_all](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/be5d3eb3-5add-43df-b084-4e7bf20589bb)


* zoom-in
![CygA_step3-2 _lm_data_gcal_all_zoom](https://github.com/sujineie/BURSTT_ASIAA/assets/93367290/8368a887-463c-45df-96fa-092c21ebaaf1)


<br/>

[Back to top](#Contents)