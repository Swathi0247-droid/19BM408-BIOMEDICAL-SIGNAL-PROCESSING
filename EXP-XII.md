# ECG Signal Analysis and QRS Detection using MATLAB
# AIM:

To analyze an ECG signal and detect QRS complexes using MATLAB.

# THEORY:

Electrocardiography (ECG) is a diagnostic technique used to measure the electrical activity of the heart. The ECG signal is generated due to the depolarization and repolarization of cardiac muscle cells during each heartbeat.
A typical ECG waveform consists of several components:

•	P wave – atrial depolarization

•	QRS complex – ventricular depolarization

•	T wave – ventricular repolarization

Among these components, the QRS complex has the highest amplitude and is the most significant feature used for detecting heart rate and cardiac abnormalities.
ECG signals are often affected by noise such as:

•	baseline wander

•	muscle noise

•	power-line interference (50 Hz)

Signal processing techniques are used to filter noise and extract useful features from ECG signals. One important technique is QRS detection, which identifies the location of ventricular depolarization peaks.
MATLAB provides functions such as findpeaks() that help detect QRS complexes automatically. Detecting QRS peaks allows biomedical engineers and doctors to calculate heart rate and identify arrhythmias.

# ALGORITHM :
1.	Load ECG signal data.
2.	Define the sampling frequency.
3.	Plot the ECG signal waveform.
4.	Apply a threshold-based method to detect QRS peaks.
5.	Mark the detected peaks on the ECG signal.
6.	Display the result.

# MATLAB CODE :
<img width="1280" height="574" alt="swa exp12 code1" src="https://github.com/user-attachments/assets/250e41df-a3ec-4ffc-93cc-4f17710a06d5" />
<img width="770" height="1280" alt="swa exp12 code2" src="https://github.com/user-attachments/assets/0003a8dc-0ea7-488a-a23f-5b7ddf98469b" />
<img width="1527" height="1600" alt="swa exp12 code3" src="https://github.com/user-attachments/assets/3b1cf4a5-ba91-481e-8acf-5cf870ec0f24" />


# OUTPUT GRAPH :
<img width="1599" height="1243" alt="swa exp12 output" src="https://github.com/user-attachments/assets/e0bbb4dc-6370-427e-bd79-f5077d404c1b" />


# RESULT :
<img width="1280" height="405" alt="swa exp12 res" src="https://github.com/user-attachments/assets/ce5d51c7-7e0c-4755-9b16-e1369a5adc72" />



