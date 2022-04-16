Stage 1 (S1) was designed for a PEP of at least 20W, for the purpose of driving stage 2 (S2).
S1 uses a pair of IRF520N in a push-pull configuration. Intended bias conditions are VB=48V, and Ids=1.4A in each FET.
Under these bias conditions, the FETs should tolerate unblanking pulses up to 2ms in duration. 
Unblanking duty cycle should be limited to <5% with natural convection. Higher duty cycles are possible with forced air.

# First-time setup:
## Recommended tools
* Benchtop DC power supply capable of providing 48VDC. Preferably with an adjustable current limit.
* Digital oscilloscope, preferably with four channels.
* Function generator(s) capable of simultaneously generating a logic pulse and a sine wave carrier. 
* 50 ohm attenuator rated for at least 100W
 
## RFPA connections
1. It's advisable to test initially with the large electrolytic capacitor C401 depopulated. C401 is only necessary when operating with high duty cycle and peak power levels.
2. Connect the RFPA output (J102) to a 50 ohm attenuator. The attenuator should be rated for the appropriate peak power levels (at least 200W).
It's also advisable to connect the RFPA input (J101) with a 50ohm attenuator during initial testing. A general 1W-rated attenuator should work for this.
3. Apply 48VDC to the amplifier with screw terminal block J401. Set current limit to around 0.1A.
Confirm the two green LEDs (LED401 and LED402) are illuminated, and the yellow LED (LED301) is dark.
4. Turn the gate bias offset trimmer (R301) counterclockwise until the voltage at testpoint TP13 is below 1.5V. This will set the bias current Ids near zero. 
## Bias adjustment
5. Set up a function generator to produce a 0-5V pulse into a high-impedance load. Set the pulse frequency to 10Hz, and the pulse width to 200us.
6. Apply the function generator's pulse output to the RFPA via BNC connector J302. The yellow LED (LED301) should visibly flicker according to the pulse frequency and duration.
7. Using an oscilloscope, probe the source voltage of either power FET. Testpoints TP5, TP6, TP14, or TP15 will work for this. It's also advisable to connect the function generator's pulse output to another scope channel and use that as a trigger source.
8. While probing the source voltage, slowly raise the gate bias voltage by turning the gate bias offset trimmer (R301) clockwise. You should observe a pulse on the source voltage. 
(scope capture goes here)

9. Continue increasing the gate bias voltage until the top of the source pulse is the right amplitude:
(bias table goes here)

Note: As the bias current increases, you may hear a clicking sound from the RFPA. This sound is produced by the 10uF ceramic capacitors on the drain bias voltage (VB). The sound doesn't doesn't indicate any problem. Installing C401 should reduce the volume of the sound somewhat. Replacing the capacitors with a non-class 2 dielectric (such as polypropylene film) capacitors should eliminate the sound. However the replacements will be far larger than the original capacitors...

## Apply RF input
10. Connect the output of the RFPA (after the power attenuator) to an oscilloscope channel.
11. Set up another function generator to produce a sinewave carrier at the intended operating frequency of the RFPA. Initially, the amplitude of this carrier can be low (example, +10dBm into a 50ohm load). Connect this function generator to the RFPA input (J101).
12. Connect the carrier output to the RFPA input (through the input attenuator, if used).
You should observe that the RFPA output is producing pulsed RF. The shape of the pulse will be somewhat rounded due to the response time of the bias circuitry.
13. From here, you can adjust the stimulus to the unblanking and RF inputs in order to observe its performance.

But be warned! The RevA design lacks advanced self-protection features!
User is responsible for limiting unblanking duty cycle and bias voltage/current
Current design is tested under following conditions:
Supply voltage VB: 48V
Bias current: 1.1A (in each FET)
Max duty cycle: 3.5% (500us, 70Hz rep rate, passive convection)
Max pulse width: 1ms



