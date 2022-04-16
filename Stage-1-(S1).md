Stage 1 (S1) was designed for a PEP of at least 20W, for the purpose of driving stage 2 (S2).
S1 uses a pair of IRF520N in a push-pull configuration. Intended bias conditions are VB=48V, and Ids=1.4A in each FET.
Under these bias conditions, the FETs should tolerate unblanking pulses up to 2ms in duration. 
Unblanking duty cycle should be limited to <5% with natural convection. Higher duty cycles are possible with forced air.

# Characterization
## Small signal frequency response (S21)
S1 is the blue trace in the plot below:
<img src="https://github.com/mtwieg/EASY_MRI_RFPA/blob/main/Measurements%20and%20characterization/S21_vs_frequency/S21_vs_f_plot_v2.png?raw=true" width="640">

## 1dB compression point
S1 is the blue trace in the plot below. This data was collected with a carrier frequency of 5.1MHz.
When characterizing S1, S2 was used as a preamplifier on S1's input.
<img src="https://github.com/mtwieg/EASY_MRI_RFPA/blob/main/Measurements%20and%20characterization/OP1dB/OP1dB_fundamental_plot.png?raw=true" width="640">


