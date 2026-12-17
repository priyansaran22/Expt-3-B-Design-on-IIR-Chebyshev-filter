# IIR-FILTER-DESIGN
# EXP 3 B: DESIGN OF LOW PASS CHEBYSHEV FILTER USING BILINEAR TRANSFORMATION TECHNIQUE

# AIM: 

 To perform design of chebyshev Filter Using Impulse Invariant and Bilinear Transformation Techniques using SCILAB.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 

clc ; close ; wp=input('Enter the pass band frequency (Radians )= ' ); ws=input('Enter the stop band frequency (Radians )= ' ); alphap=input( ' Enter the pass band attenuation (dB)=' ); alphas=input( ' Enter the stop band attenuation(dB)=' ); T=input('Enter the Value of sampling Time='); //Pre warping- Bilinear Transformation omegap=(2/T)*tan(wp/2); disp(omegap,'omegap='); omegas=(2/T)*tan(ws/2); disp(omegas,'omegas='); //Order of the filter N=acosh(sqrt(((10^(0.1*alphas))-1)/((10^(0.1*alphap))-1)))/(acosh(omegas/omegap)); disp(N,'N='); N=ceil(N); disp(N,'Round off value of N='); //Cut off frequency omegac=omegap/(((10^(0.1*alphap)) -1)^(1/(2* N))); disp(omegac,'omegac='); Epsilon = sqrt ((10^(0.1*alphap))-1); disp(Epsilon,'Epsilon='); [pols ,gn] = zpch1(N, Epsilon,omegap ); disp(gn,'Gain'); disp(pols,'Poles'); hs=poly(gn,'s','coeff')/real(poly(pols,'s')); disp(hs,'Analog Low pass Chebyshev Filter Transfer function'); z=poly(0,'z');//Defining variable z Hz=horner(hs,(2/ T)*((z -1)/(z+1)))// Bilinear Transformation disp(Hz,'Digital LPF Transfer function H(Z)='); HW=frmag(Hz,512); // Frequency response w=0:%pi/511:%pi ; plot(w/%pi,abs(HW)); xlabel(' Normalized Digital Frequency w'); ylabel('Magnitude '); title(' Frequency Response of Chebyshev IIR LPF'); 

# CALCULATION :
<img width="828" height="1280" alt="image" src="https://github.com/user-attachments/assets/db0f4b57-2eb7-428e-af1f-8eca6b73a6c6" />
<img width="834" height="1280" alt="image" src="https://github.com/user-attachments/assets/52c71557-ee55-47ef-8c1b-a6aaf4357d06" />
<img width="854" height="1280" alt="image" src="https://github.com/user-attachments/assets/5d5db4ea-ff60-4de6-acf0-ce5bc733b65b" />
<img width="998" height="1280" alt="image" src="https://github.com/user-attachments/assets/a28d6214-414c-4192-8894-3a32499cba60" />

# OUTPUT: 
<img width="1280" height="1055" alt="WhatsApp Image 2026-12-10 at 8 43 48 AM" src="https://github.com/user-attachments/assets/5ca54094-5825-4a23-b03d-4581b1888fc6" />


# RESULT: 

Thus design of Chebyshev Low pass IIR filter waveforms were plotted and output was verified. 

