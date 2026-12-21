# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :
<img width="1280" height="731" alt="swa exp8 code1" src="https://github.com/user-attachments/assets/580a75a5-363d-421e-82c5-78b075b9fff8" />
<img width="820" height="1280" alt="swa exp8 code2" src="https://github.com/user-attachments/assets/c3d234ba-e0aa-414e-ac07-d4c73dfcb2fd" />
<img width="832" height="1280" alt="swa exp8 code3" src="https://github.com/user-attachments/assets/5bf4fea7-4f85-4cbd-a990-78523875978c" />




# OUTPUT GRAPH :
<img width="1599" height="1195" alt="swa exp8 output" src="https://github.com/user-attachments/assets/6e69f810-6966-4a1b-b0a7-ac82e6aab7eb" />


# RESULT :
<img width="1280" height="606" alt="swa exp8 res" src="https://github.com/user-attachments/assets/5886d29f-178c-46c2-ba89-8b88818f5240" />



