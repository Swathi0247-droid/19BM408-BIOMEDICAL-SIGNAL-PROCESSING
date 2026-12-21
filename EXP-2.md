# COMPUTATION OF DISCRETE FOURIER TRANSFORM (DFT) OF A DISCRETE-TIME SIGNAL
#  Aim :
To compute and plot the Discrete Fourier Transform (DFT) of a given discrete-time signal using MATLAB.
# Apparatus / Software Required:
•	Computer / Laptop

•	MATLAB software
# Theory :
A discrete-time signal may contain multiple frequency components.
The Discrete Fourier Transform (DFT) converts a signal from the time domain into the frequency domain and shows the strength of each frequency present in the signal.
MATLAB computes DFT efficiently using the Fast Fourier Transform (FFT) algorithm.

Mathematical Expression:
X(k)=∑_(n=0)^(N-1)▒〖x(n)" " 〗 e^(-j2πkn/N)

Where:
	x(n)→ input signal.
  X(k)→ frequency spectrum.
  N→ number of samples.

# Algorithm :
	1) Start the program
	2) Define the discrete-time signal x(n)
	3) Find the length of the signal
	4) Compute the DFT using fft()
	5) Calculate magnitude spectrum using abs()
	6) Plot the DFT using stem()
	7)Stop the program

# MATLAB CODE :
<img width="949" height="1280" alt="swa exp2 code1" src="https://github.com/user-attachments/assets/415a01a7-c2da-49ac-9721-f486907ac54d" />
<img width="1595" height="1600" alt="swa exp2 code2" src="https://github.com/user-attachments/assets/c74a0b6c-e96d-4937-9c1e-bdac700009a7" />



# OUTPUT GRAPH :
<img width="1280" height="643" alt="swa exp2 output" src="https://github.com/user-attachments/assets/29b916d2-e1ae-4b2b-a432-a35cf9b33117" />


# Result :
<img width="1280" height="604" alt="swa exp2 res" src="https://github.com/user-attachments/assets/a58489b6-8fb5-468e-929e-96d9f25fa236" />





