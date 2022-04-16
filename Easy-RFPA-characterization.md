# Small signal frequency response (S21)
Frequency response is measured by sweeping the carrier frequency while maintaining constant input power.
1. Start with the first-time setup procedure.
2. Set the RF input power below +10dBm (0.707V rms) to ensure the amplifier is operating in its linear range.
3. Set the oscilloscope to measure the RMS output voltage of the RFPA during the middle of the unblanking pulse (at least 100us after the leading edge of the unblanking pulse is recommended). 
4. Calculate the gain (S21) as 20*log10(Vout/Vin).
5. Vary the carrier frequency and repeat the measurement as many times as desired. 

# Output compression point (OP1dB)
The compression point is measured by sweeping the input power while maintaining a constant carrier frequency.

To reach the compression point, it may be necessary to use a preamplifier between the device under test and the function generator. Another Easy RFPA can be used for this purpose. To get an accurate characterization of the DUT, the preamplifier's output-referred compression point (OP1dB) must be much greater than the DUT's input-referred compression point (IP1dB), preferably by at least 6dB.
1. Start with the first-time setup procedure, with a preamplifier if necessary.
2. Set the input power low enough that the DUT is operating far below its estimated compression point (at least 10dB).
3. Measure the output power of the DUT. Ideally, only the fundamental component of the output waveform should be considered. A spectrum analyzer or oscilloscope with a FFT function can be used to extract the fundamental power. Otherwise, the next-best option is to measure the RMS output voltage. Measuring peak-to-peak voltage is not recommended.
4. Note down the small signal gain of the first measurement.
5. Increase the input power and repeat the output measurement, and calculate the new effective gain. Repeat this until the effective gain is equal to 1dB less than the small signal gain. This operating condition is often referred to as the 1dB intercept. This can be done iteratively in a "successive-approximation" fashion.
6. The IP1dB and OP1dB are equal to the DUT's input and output powers (in dBm) at the 1dB intercept. OP1dB should be equal to IP1dB+S21-1, where S21 is the DUT's small signal gain in dB.