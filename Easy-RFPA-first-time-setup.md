This page describes the recommended procedure for setting up an RFPA board for the first time.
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
7. Using an oscilloscope, probe the gate voltage of one of the power FETs. Testpoints TP1, TP3, TP7, or TP9 can be used. Also probe source voltage of the power FET. Testpoints TP5, TP6, TP14, or TP15 can be used. It's also advisable to connect the function generator's pulse output to another scope channel and use that as a trigger source.
8. Observe that the gate voltage is pulsing high with the unblanking pulse. The amplitude of the gate pulse should be twice the voltage from the trimmer R301.
8. While probing the source voltage, slowly raise the gate bias voltage by turning the gate bias offset trimmer (R301) clockwise. You should observe the amplitude of the gate pulse growing, and eventually the source voltage will also show a pulse shape. The amplitude of the source voltage pulse indicates the bias current in the FET: 
Ids=Vs/Rs
Where Vs is the source voltage, Rs is the source degeneration resistance, and Ids is the FET's drain-source bias current.
10. Continue increasing the gate bias voltage until the top of the source pulse is the right amplitude. The following table shows the final settings for the S1 and S2 RFPA versions.

| Command | S1 | S2 |
| --- | --- | --- |
| Trimmer voltage Vtrim | 3.49V | 3.35V |
| Gate Voltage Vg | 6.95V | 6.72V |
| Source resistance Rs | 1.44 | 0.707 |
| Source voltage Vs | 1.87V | 2.19V |
| Bias current Ids | 1.30A | 3.10A |

Below is an example of typical waveforms taken from the S2 RFPA. Note the different vertical scales on the traces!
* Ch1 (yellow): Voltage at testpoint TP12
* Ch2 (blue): Gate voltage at TP1
* Ch3 (pink): Source voltage at TP5
* Ch4 (green): Drain voltage at TP2 (AC coupled)

<img src="https://github.com/mtwieg/EASY_MRI_RFPA/blob/main/Measurements%20and%20characterization/scope_captures_04_05_22/001_rfpa02_biaspulse000.png" width="640">

## I here a clicking sound when applying unblanking pulses! What's going on??
This is normal and not a problem. Here's a brief explanation:

The pulsing bias current will cause the bias voltage VB to droop (see ch4 trace on the scope capture above). VB is bypassed by several 10uF ceramic capacitors. These capacitors use a class 2 dielectric (X7S), which has piezoelectric properties, so the droop in the bias voltage causes them to expand and contract. Installing C401 should reduce the voltage droop somewhat, and thus the volume of the sound. Replacing the capacitors with a non-class 2 dielectrics (such as polypropylene film, or NPO) capacitors should eliminate the sound. However the replacements will be far larger than the original capacitors. Alternatively, one could try using a similar dielectric with a more "flexible" termination style, [see here for more details](https://www.murata.com/en-us/products/capacitor/ceramiccapacitor/library/apps/notepc). 

Be aware that the LC filter for VB was carefully designed to be critically damped. Modifying it too much may produce... unforeseen consequences.

Anyways, the sound doesn't doesn't indicate any problem with the amplifier, and can be ignored.

## Apply RF input
11. Connect the output of the RFPA (after the power attenuator) to an oscilloscope channel.
12. Set up another function generator to produce a sinewave carrier at the intended operating frequency of the RFPA. Initially, the amplitude of this carrier can be low (example, +10dBm into a 50ohm load). Connect this function generator to the RFPA input (J101).
13. Connect the carrier output to the RFPA input (through the input attenuator, if used).
You should observe that the RFPA output is producing pulsed RF. The shape of the pulse will be somewhat rounded due to the response time of the bias circuitry.
14. From here, you can adjust the stimulus to the unblanking and RF inputs in order to observe its performance.

But be warned! The RevA design lacks advanced self-protection features!
User is responsible for limiting unblanking duty cycle and bias voltage/current
Current design is tested under following conditions:
Supply voltage VB: 48V
Bias current: 1.1A (in each FET)
Max duty cycle: 3.5% (500us, 70Hz rep rate, passive convection)
Max pulse width: 1ms



