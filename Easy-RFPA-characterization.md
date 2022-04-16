# Small signal frequency response (S21)
Frequency response measurement is quite simple. Start with the first-time setup procedure.
Set the RF input power below +10dBm (0.707V rms) to ensure the amplifier is operating in its linear range.
Set the oscilloscope to measure the RMS output voltage of the RFPA during the middle of the unblanking pulse (at least 100us after the leading edge of the unblanking pulse is recommended). Calculate the gain (S21) as 20*log10(Vout/Vin).
Vary the carrier frequency and repeat the measurement as many times as desired. 

# Output compression point (OP1dB)
