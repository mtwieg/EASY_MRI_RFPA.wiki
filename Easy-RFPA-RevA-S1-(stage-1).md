Stage 1 (S1) was designed for a PEP of at least 20W, for the purpose of driving stage 2 (S2).
S1 uses a pair of IRF520N in a push-pull configuration. Intended bias conditions are VB=48V, and Ids=1.4A in each FET.
Under these bias conditions, the FETs should tolerate unblanking pulses up to 2ms in duration. 
Unblanking duty cycle should be limited to <5% with natural convection. Higher duty cycles are possible with forced air.

First-time setup:
It's advisable to test initially with the large electrolytic capacitor C401 depopulated.
Connect the RFPA output (J102) to a 50 ohm attenuator. The attenuator should be rated for the appropriate peak power levels (at least 200W).
It's also advisable to connect the RFPA input (J101) with a 50ohm attenuator during initial testing. A general 1W-rated attenuator should work for this.
Apply 48VDC to the amplifier with screw terminal block J401. Set current limit to around 0.1A.
Confirm the two green LEDs (LED401 and LED402) are illuminated, and the yellow LED (LED301) is dark.
Turn the gate bias offset trimmer (R301) counterclockwise until the voltage at testpoint TP13 is below 1.5V. This will set the bias current Ids near zero. 
Set up a function generator to produce a 0-5V pulse into a high-impedance load. Set the pulse frequency to 10Hz, and the pulse width to 200us.
Apply the function generator's pulse output to the RFPA via BNC connector J302. The yellow LED (LED301) should visibly flicker according to the pulse frequency and duration.


