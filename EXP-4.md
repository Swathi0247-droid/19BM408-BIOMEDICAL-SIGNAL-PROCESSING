# DIF–FAST FOURIER TRANSFORM (FFT) USING RADIX-2 ALGORITHM
 
# Aim :
To compute the Fast Fourier Transform (FFT) of a discrete-time signal using the Radix-2 Decimation-in-Frequency (DIF) algorithm using MATLAB.
  
# Apparatus / Software Required :
Computer / Laptop

MATLAB software

# Theory :
The Fast Fourier Transform (FFT) is an efficient algorithm used to compute the Discrete Fourier Transform (DFT).
In the Radix-2 Decimation-in-Frequency (DIF) FFT:
	The frequency components are split first
	The input signal is combined initially
	Decimation happens in the frequency domain
	Butterfly operations start with larger blocks and proceed to smaller blocks
The Radix-2 DIF FFT requires the signal length to be a power of 2:

N=2^m

Key Difference from DIT:

DIT → decimation in time, bit-reversed input
  
DIF → decimation in frequency, bit-reversed output

 Key Features of DIF-FFT:
 
Decimation is done in frequency domain

Input is in natural order

Output is in bit-reversed order

FFT computation is done in log₂N stages

Twiddle factors are applied after subtraction

#  Algorithm :
1)Start the program

2)Define a discrete-time signal with length N=2^m

3)Perform FFT using Radix-2 DIF method

4)Compute the magnitude spectrum

5)Plot the FFT output

6)Stop the program

# MATLAB CODE :
<img width="1578" height="1600" alt="swa exp4 code1" src="https://github.com/user-attachments/assets/de329e06-673c-4656-a4e3-210147a1887c" />
<img width="800" height="1280" alt="swa exp4 code2" src="https://github.com/user-attachments/assets/01fe8d48-e08a-4692-ad87-a352681fcdab" />
<img width="1593" height="1600" alt="swa exp4 code 3" src="https://github.com/user-attachments/assets/4fccafa1-4577-4f59-ad6e-8600b1ccf5e9" />




# OUTPUT GRAPH :
<img width="1600" height="1464" alt="swa exp4 output" src="https://github.com/user-attachments/assets/6bca343f-7f5a-42fd-9539-a069adc18b51" />


# RESULT :
<img width="1280" height="688" alt="swa exp4 res" src="https://github.com/user-attachments/assets/c99d8bfc-fe64-429c-8cfc-6cbeec0fc6c7" />



