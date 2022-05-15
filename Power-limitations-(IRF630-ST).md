This page will describe what limits the output power of the RFPA design and how to make modifications according to specific user needs

# A simple view
There are a few basic requirements for a working class A amplifier. For simplicity, we'll assume the active device is a FET:
1. The voltage (Vds) and current (Ids) of the active device never fall to zero at any time
2. Vds never exceeds the FET's rated breakdown voltage BVDDS
3. The FET's junction temperature (TJ) never exceeds its rated maximum TJmax. For pulsed operation, this basically means obeying the FET's SOA limitations.

So how much pulsed RF power can a FET provide, given these limitations? Let's assume we're looking at the IRF630 (from ST), and our pulse width is 1ms.
1. Set the drain bias voltage VD equal to half of BVDDS. So VD=100V.
2. To find the bias current ID, we make use of the SOA curves of the FET. Draw a vertical line at the bias voltage VD=100V (green line). Then find where that line intercepts the curve for a 1ms pulse. In our case it's around 1.9A (red line). The SOA curves are given for a few arbitrary pulse widths. If your pulse width isn't one of them, you'll have to do some rough interpolation.

![image](https://user-images.githubusercontent.com/882613/168480262-c2de93c8-21de-49e6-808f-b31a030f2b39.png)

3. Now we have the DC bias conditions. The max amplitude of the RF output voltage will be equal to the bias voltage (VDS), and the max amplitude of the RF output current will be equal to the bias current (IDS). The max RF power that can be delivered to the load is VDS*IDS/2 (the instantaneous output power varies between 0 and VDS*IDS. The /2 gives the average power over a full AC cycle). This is referred to as the peak envelope power PEP. So PEP=100*1.9/2=95W. Note that in order to extract that power, the load resistance must be equal to 100/1.9, or 52.63 ohms in our case. If the actual load resistance is larger, then vds will clip zero or BVDDS at a lower power level. If the actual load resistance is lower, then ids will clip zero at a lower power level. 

Another way of stating it: For ideal class A operation, the maximum possible power efficiency is 50%. The bias power is 100V*1.9A=190W, so the PEP would be 95W.

This is not a realistic analysis, though. 
## Practical limitations
There's many reasons why we shouldn't expect a PEP of 190W for the IRF630. Here are a few major ones:
### ids swing
The FET's current can't swing all the way to zero without causing significant distortion. This is because the FET's transconductance (gm) falls to zero as ids approaches zero. Exactly how much ids can swing depends on the FET and the desired linearity of the amplifier. Simulation is your friend.
### vds swing
The FET's voltage can't swing all the way to zero without causing significant distortion. Like with ids, transconductance will decrease rapidly as vds approaches zero. However, when our FET is a power FET like the IRF630, a completely different behavior will dominate distortion at low vds. For switching power FETs, the parasitic capacitances typically are extremely nonlinear with respect to vds. Below is the curve of the capacitances vs Vds for the IRF630:

![image](https://user-images.githubusercontent.com/882613/168480459-6e51dcfc-6b54-4be5-ae8a-ea3c03871ee7.png)

We can see that as Vds falls below 20V, all the capacitances start increasing quickly. Note the scaling of the axes; on linear axes, the trends are far more abrupt (for LDMOS FETs, this nonlinearity is typically much more benign). Crss in particular rising will have the biggest impact on linearity. To avoid this, vds should stay away from this "knee". Again, simulation is your friend.

### Case temperature rise
The SOA curves we used to derive bias current are valid only for a single pulse, and only when the FET's case temperature Tc is at 25C, and thus the maximum junction-to-case temperature drop (Tjc) was 150C. We likely need repeated pulses with some duty cycle D, meaning the average Tc will rise above ambient. Let's assume the actual case temperature Tc is at 60C. The max junction temperature Tjmax is still 175C, so the max junction-to-case temperature drop (Tjc) is now just 115C, which is 76.7% of the 150C assumed in the datasheet's SOA curve. Based on this, we should derate the maximum bias power by the same fraction, from 190W down to 145.7W. This can be done by changing the bias voltage or current.

### SOA optimization
A close look at the SOA curves of the IRF630 reveal that the the bias power along each curve is not constant. This can be deduced by the slopes of the curves. If the slope is -1 (on log-log axes) then power is constant. For example, the curve for tp=100us has a slope near -1. For longer pulses (tp=1ms or tp=10ms), the slope is much steeper, and therefore using a lower bias voltage VDS and a higher bias current IDS will yield a higher tolerable bias power. For example, if we choose VDS=50V instead of 100V, then the intercept with the tp=1ms curve gives us a bias current near 6.1A, and thus a bias power of 305W!

![image](https://user-images.githubusercontent.com/882613/168481015-09639eee-0604-47fc-8aef-4bba1f9727ca.png)

However, we should also recall that in practice, we have to maintain a minimum vds in order to avoid severe distortion. As VDS decreases, that overhead will impose a more larger penalty on our achievable PEP. For example, if vdsmin=20V, then at VDS=100V the output swing can be 80V, while at VDS=50V it will be just 30V. The bias current with VDS=50V is 3x higher though, so it still can yield more power than VDS=100V, but not much more.




