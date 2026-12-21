# DIT–FAST FOURIER TRANSFORM (FFT) USING RADIX-2 ALGORITHM
# AIM:
To compute the Fast Fourier Transform (FFT) of a discrete-time signal using the Radix-2 Decimation-in-Time (DIT) algorithm using MATLAB.

# APPARATUS REQUIRED :
•	Computer / Laptop

•	MATLAB software

# Theory :
The Fast Fourier Transform (FFT) is a fast method of computing the Discrete Fourier Transform (DFT).
In the Radix-2 Decimation-in-Time (DIT) FFT:
	The input signal is divided first (decimated in time)
	The signal is split into even and odd indexed samples
	Smaller DFTs are computed
	Results are combined using butterfly operations
The Radix-2 DIT FFT requires the number of samples to be a power of 2:

N=2^m

This method reduces the computational complexity from:

DFT: N^2

FFT: N〖log⁡〗_2 N

Key Features of DIT-FFT :  
1) Decimation is done in time domain .

2) Input sequence is bit-reversed .
  
3) Output is in natural order  .
  
4) FFT is computed in log₂N stages.

# Algorithm :
1)Start the program

2)Define a discrete-time signal of length N=2^m

3)Rearrange the input in bit-reversed order

4)Apply FFT using Radix-2 DIT method

5)Compute the magnitude spectrum

6)Plot the FFT output

7)Stop the program

# MATLAB CODE:
<img width="1280" height="590" alt="swa exp3 code 1" src="https://github.com/user-attachments/assets/757f7350-7df3-48a2-a5a6-540d9da6ed23" />
<img width="795" height="1280" alt="swa exp 3 code2" src="https://github.com/user-attachments/assets/0ed26ee8-c14f-4e0b-827f-107136eb9fcc" />
<img width="781" height="1280" alt="swa exp3 code3" src="https://github.com/user-attachments/assets/4a9849f6-0321-4e94-a03c-8ea26fb3b1da" />
<img width="1515" height="1600" alt="swa exp 3 code4" src="https://github.com/user-attachments/assets/54f22837-14b6-46f8-ab0c-5452ed730934" />





# OUTPUT GRAPH :
<img width="1599" height="1500" alt="swa exp3 output" src="https://github.com/user-attachments/assets/4d5f8202-fc95-4b4a-91c8-40d4e63d9a98" />


# RESULT:
<img width="1280" height="630" alt="swa exp3 res" src="https://github.com/user-attachments/assets/e8d8699d-7b80-498d-aa3e-b0c03f2a9d6a" />

.


