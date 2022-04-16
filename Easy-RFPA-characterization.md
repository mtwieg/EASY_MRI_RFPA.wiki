# Small signal frequency response (S21)
Frequency response measurement is quite simple. 
1. Start with the first-time setup procedure.
2. Set the RF input power below +10dBm (0.707V rms) to ensure the amplifier is operating in its linear range.
3. Set the oscilloscope to measure the RMS output voltage of the RFPA during the middle of the unblanking pulse (at least 100us after the leading edge of the unblanking pulse is recommended). 
4. Calculate the gain (S21) as 20*log10(Vout/Vin).
5. Vary the carrier frequency and repeat the measurement as many times as desired. 

# Output compression point (OP1dB)
The compression point is measured by sweeping the input power level while measuring the output power level. To reach the compression point, it may be necessary to use a preamplifier between the device under test and the function generator. Another Easy RFPA can be used for this purpose.
1. Start with the first-time setup procedure, with a preamplifier if necessary.
2. First, the small signal gain of the DUT must be measured.
....
