# RECTANGULAR WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Rectangular Window and analyze its magnitude and phase response using MATLAB.
# Theory :
Rectangular Window
The Rectangular window is defined as:
        w(n)=1≤n≤N
Characteristics:
Narrowest main lobe

Highest side lobes

High ripple (Gibbs phenomenon)

Sharp transition width

It simply truncates the ideal impulse response.

Design Equations
Ideal Low Pass Impulse Response:

h_d (n)=(sin⁡ω_c (n-α))/(π(n-α))

Where:

α=N/2

Actual filter:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Choose filter order N
2.	Choose cutoff frequency ωc
3.	Generate ideal impulse response
4.	Generate rectangular window
5.	Multiply both
6.	Plot frequency response

# MATLAB CODE :
<img width="944" height="1280" alt="swa exp7 code1" src="https://github.com/user-attachments/assets/5019503f-80ca-4b35-8aae-465c91a47ed8" />
<img width="1527" height="1600" alt="swa exp7 code2" src="https://github.com/user-attachments/assets/39a88708-0f36-45b2-bf0f-413ca9d26acc" />



# OUTPUT GRAPH :
<img width="1599" height="1580" alt="swa exp7 output" src="https://github.com/user-attachments/assets/8c0ebbec-4deb-450e-b756-d5887e1a8304" />


# RESULT :
<img width="1280" height="667" alt="swa exp7 res" src="https://github.com/user-attachments/assets/f58fe712-ed57-489a-bc01-1a35adb3f6c9" />


