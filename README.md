# IIR-FILTER-DESIGN

# EXP 3 B: DESIGN OF LOW PASS CHEBYSHEV IIR FILTER USING BILINEAR TRANSFORMATION

# AIM: 

# To a design of low pass Chebyshev IIR filter using Bilinear Transformation.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
clc; clear; close; wp = input("Enter the pass band frequency (radians) =00.4%pi ");

ws = 0.6*%pi;

alphap = 3;

T = 1;

omegaap = (2/T)*tan(wp/2);

disp(omegaap, "Pre-warped pass band frequency = ");

omegaas = (2/T)*tan(ws/2);

disp(omegaas, "Pre-warped stop band frequency = ");

M = acosh(sqrt((10^(0.13)-1)/(10^(0.1alphap)-1))) / acosh(omegaas/omegaap);

disp(M, "Filter order = ");

M = ceil(M);

disp(M, "Rounded filter order = ");

omegaag = omegaap;

epsilon = sqrt(10^(0.1*alphap)-1);

disp(epsilon, "Epsilon = ");

[gn, pols] = zpch(M, epsilon, omegaag);

disp(gn, "Gain = ");

disp(pols, "Poles = ");

s = poly(0, 's');

hs = gn / real(poly(pols, 's'));

disp("Analog low-pass Chebyshev filter transfer function");

disp(hs);

z = poly(0, 'z');

H2 = horner(hs, (2/T)*((z-1)/(z+1)));

disp("Digital LPF Transfer Function H(z)");

disp(H2);

[HW, fr] = frmag(H2.num, H2.den, 512);

w = 0:%pi/511:%pi;

clf(); plot(w/%pi, abs(HW));

xlabel("Normalized Digital Frequency"); ylabel("Magnitude"); title("Frequency Response of Chebyshev IIR LPF"); xgrid();

# OUTPUT: 


<img width="1280" height="474" alt="WhatsApp Image 2026-12-08 at 7 52 59 PM" src="https://github.com/user-attachments/assets/2ab3ef40-726b-41cf-8219-168aff44104c" />

# RESULT: 
Thus design of Chebyshev Low pass IIR filter waveforms were plotted and output was
verified.
