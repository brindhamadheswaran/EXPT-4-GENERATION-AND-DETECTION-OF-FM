# EXPT-4-GENERATION-AND-DETECTION-OF-FM
Generation and detection of Frequency Modulation (FM) using SCILAB. Demonstrates FM signal generation by varying the carrier frequency according to the message signal and recovering the original message signal using frequency demodulation. Includes simulation and waveform analysis.
# AIM: 
To write a program for Frequency Modulation and Demodulation using SCILAB and to observe 
and measure the frequency deviation and the modulation index of FM. 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB 
# THEORY: 
Frequency modulation is a type of modulation in which the frequency of the high frequency 
(carrier) is varied in accordance with the instantaneous value of the modulating signal. 
FREQUENCY DEVIATION f and MODULATION INDEX m f : 
The frequency deviation f represents the maximum shift between the   modulated signal 
frequency, over and under the frequency of the carrier. 
We define modulation index m f  the ratio between f and the modulating frequency 
m=  f / fm 
# FREQUENCY MODULATION GENERATION: 
The circuits used to generate a frequency modulation must vary the frequency of a high 
frequency signal (carrier) as function of the amplitude of a low frequency signal (modulating signal). In 
practice there are two main methods used to generate FM. 
# Algorithm 
1. Define Parameters: 
 Fs: Sampling frequency. 
 T: Duration of the signal. 
 Fc: Carrier frequency. 
 Fm: Frequency of the modulating signal. 
 Beta: Modulation index, which controls the extent of frequency deviation. 
2. Generate Signals: 
 modulating_signal: Sinusoidal signal used for modulation. 
 carrier_signal: The high-frequency carrier signal. 
 modulated_signal: FM modulated signal calculated by varying the carrier frequency according 
to the modulating signal. 
3. FM Modulation: 
 Modulated_signal is obtained by modulating the carrier signal with the modulating signal. 
4. FM Demodulation: 
 Differentiation: Computes the derivative of the modulated signal to extract frequency 
variations. 
 Envelope Detection: Takes the absolute value to retrieve the envelope of the signal. 
 Low-pass Filtering: Applies a Butterworth low-pass filter to smooth the envelope and recover 
the original modulating signal. 
5. Visualization: 
 Plots the modulating signal, carrier signal, FM modulated signal, and demodulated signal for 
analysis. 
# PROCEDURE 
 Refer Algorithms and write code for the experiment. 
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
 Execute the code 
 If any Error, correct it in code and execute again 

# TABULATION 
<img width="4080" height="1880" alt="WhatsApp Image 2026-12-29 at 9 10 04 AM" src="https://github.com/user-attachments/assets/bbce4e85-b89a-4417-982a-626e187a7b4f" />

# CALCULATION 

<img width="2160" height="3840" alt="WhatsApp Image 2026-12-29 at 9 10 45 AM" src="https://github.com/user-attachments/assets/67dd5a4b-4e6b-4f44-970e-819a435e3216" />

<img width="2160" height="3840" alt="WhatsApp Image 2026-12-29 at 9 10 56 AM" src="https://github.com/user-attachments/assets/be142d1f-42bd-4060-82a5-427c6aeca23b" />

<img width="1600" height="734" alt="WhatsApp Image 2026-12-29 at 9 11 07 AM" src="https://github.com/user-attachments/assets/81994f6d-39a3-4727-9f53-89d17f7cfc54" />
# MODEL GRAPH 

<img width="1600" height="1129" alt="WhatsApp Image 2026-12-29 at 9 12 18 AM" src="https://github.com/user-attachments/assets/bfad816e-af13-4a95-ac94-64109fea8f00" />

# RESULT

<img width="1600" height="764" alt="WhatsApp Image 2026-12-29 at 9 12 32 AM" src="https://github.com/user-attachments/assets/3d626283-235e-43a7-b9c0-4b3afee61d29" />
MARKS SPLITUP
<img width="1600" height="617" alt="WhatsApp Image 2026-12-30 at 2 24 32 PM" src="https://github.com/user-attachments/assets/8fc5217c-a40e-49ab-9a95-3f5f81459424" />
