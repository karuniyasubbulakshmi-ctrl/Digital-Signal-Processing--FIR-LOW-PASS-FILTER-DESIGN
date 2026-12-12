# Digital-Signal-Processing--FIR-LOW-PASS-FILTER-DESIGN
## AIM:
To generate design of low pass FIR digital filter using Window.
## Software Required:
MAT LAB R2012.
## Algorithm:
Step 1: Open MATLAB and Write the program.

Step 2: Read the values of cut off frequency wc.

Step 2: Read the values of Order of the filter N.

Step 3: Find out the desired impulse response of the Low Pass filter Coefficient.

Step 4: Find out the windowing sequence.

Step 5: Plot the magnitude spectrum with x-label and y-label with suitable title.

Step 6: Terminate the program.

## PROGRAM: 
clc; % clear screen
clear all; % clear screen
close all; % close all figure windows

wc=input('enter the value of cut off frequency');
N=input('enter the value of filter');

alpha=(N-1)/2;
eps=0.001;

% Low pass filter coefficient
n=0:1:N-1;
hd=sin(wc*(n-alpha+eps))./(pi*(n-alpha+eps));

% Window sequence
n=0:1:N-1;
wh=0.54-0.46*cos((2*pi*n)/(N-1));

hn=hd.*wh;

% Display filter coefficients
disp('Filter coefficients');
disp(hn);

% Plot the Low Pass Filter with Hamming Window Technique
w=0:0.01:pi;
h=freqz(hn,1,w);

figure(1);
plot(w/pi,abs(h),'blue');
xlabel('Normalized Frequency');
ylabel('Magnitude');
title('Low Pass Filter with Hamming Window');
## OUTPUT:
## LOW PASS FILTER USING HAMMING WINDOW
<img width="1912" height="1022" alt="Screenshot 2026-12-10 134350" src="https://github.com/user-attachments/assets/7d248bda-a68a-48c0-8afe-e7188373ff75" />

## RESULT:
<img width="1600" height="569" alt="image" src="https://github.com/user-attachments/assets/1c34b78e-1aa6-4d43-a6dd-35b268843fed" />
