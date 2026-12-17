# IIR-FILTER-DESIGN
# EXP 3 B: DESIGN OF LOW PASS CHEBYSHEV FILTER USING BILINEAR TRANSFORMATION TECHNIQUE

# AIM: 

 To perform design of chebyshev Filter Using Impulse Invariant and Bilinear Transformation Techniques using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 

clc; clear; clf;

wp = input("Enter the pass band frequency (Radians) = "); ws = input("Enter the stop band frequency (Radians) = "); ap = input("Enter the pass band attenuation (dB) = "); as = input("Enter the stop band attenuation (dB) = "); T = input("Enter the Value of sampling Time = ");

omegap = (2 / T) * tan(wp / 2); omegas = (2 / T) * tan(ws / 2); disp(omegap, "omegap = "); disp(omegas, "omegas = ");

num_N = acosh(sqrt((10^(0.1 * as) - 1) / (10^(0.1 * ap) - 1))); den_N = acosh(omegas / omegap); N = num_N / den_N; disp(N, "N = ");

N = ceil(N); disp(N, "Round off value of N = ");

omegac = omegap / ((10^(0.1 * ap) - 1)^(1 / (2 * N))); disp(omegac, "omegac = ");

epsilon = sqrt(10^(0.1 * ap) - 1); disp(epsilon, "Epsilon = ");

[pols, gain] = zpch1(N, epsilon, omegac); disp(gain, "Gain"); disp(pols, "Poles");

s = poly(0, 's'); Hs = gain / real(poly(pols, 's')); disp(Hs, "Analog Low Pass Chebyshev Filter Transfer Function");

z = poly(0, 'z'); Hz = horner(Hs, (2 / T) * ((z - 1) / (z + 1))); disp(Hz, "Digital LPF Transfer Function H(Z) = ");

[Hw, w] = frmag(Hz, 512); plot(2 * w, abs(Hw)); xgrid(); xtitle("Frequency Response of Chebyshev IIR LPF", "Normalized Digital Frequency w", "Magnitude");

# CALCULATION :
<img width="828" height="1280" alt="image" src="https://github.com/user-attachments/assets/db0f4b57-2eb7-428e-af1f-8eca6b73a6c6" />
<img width="834" height="1280" alt="image" src="https://github.com/user-attachments/assets/52c71557-ee55-47ef-8c1b-a6aaf4357d06" />
<img width="854" height="1280" alt="image" src="https://github.com/user-attachments/assets/5d5db4ea-ff60-4de6-acf0-ce5bc733b65b" />
<img width="998" height="1280" alt="image" src="https://github.com/user-attachments/assets/a28d6214-414c-4192-8894-3a32499cba60" />

# OUTPUT: 
<img width="1280" height="1055" alt="WhatsApp Image 2026-12-10 at 8 43 48 AM" src="https://github.com/user-attachments/assets/5ca54094-5825-4a23-b03d-4581b1888fc6" />


# RESULT: 

Thus design of Chebyshev Low pass IIR filter waveforms were plotted and output was verified. 

