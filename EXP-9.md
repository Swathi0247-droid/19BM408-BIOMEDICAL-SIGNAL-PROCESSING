# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :
<img width="1600" height="1030" alt="swa exp9 code1" src="https://github.com/user-attachments/assets/8ffe9316-b8c0-48cc-bc5d-3eae8eb9f8e8" />
<img width="732" height="1280" alt="swa exp9 code2" src="https://github.com/user-attachments/assets/1c48083a-460e-473a-812b-94aa8f34685b" />
<img width="997" height="1280" alt="swa exp9 code3" src="https://github.com/user-attachments/assets/dbae1a1c-a56f-47dd-a29a-211fbf7f7ea1" />




# OUTPUT GRAPH :
<img width="1599" height="1448" alt="swa exp9 output" src="https://github.com/user-attachments/assets/ce08c5c0-5db4-40a8-98d4-3308373baecd" />


# RESULT :
<img width="1280" height="515" alt="swa exp9 res" src="https://github.com/user-attachments/assets/516022ba-4685-4a29-a13d-d14c575e83ea" />


