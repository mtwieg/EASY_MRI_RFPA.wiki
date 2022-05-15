This page will describe what limits the output power of the RFPA design and how to make modifications according to specific user needs

# A simple view
There are a few basic requirements for a working class A amplifier. For simplicity, we'll assume the active device is a FET:
1. The voltage (Vds) and current (Ids) of the active device never fall to zero at any time
2. Vds never exceeds the FET's rated breakdown voltage BVDDS
3. The FET's junction temperature (TJ) never exceeds its rated maximum TJmax. For pulsed operation, this basically means obeying the FET's SOA limitations.

So how much pulsed RF power can a FET provide, given these limitations? Let's assume we're looking at the IRFP254, and our pulse width is 1ms.
1. Set the drain bias voltage VD equal to half of BVDDS. So VD=125V.
2. To find the bias current ID, we make use of the SOA curves of the FET. Draw a vertical line at the bias voltage VD=125V (green line). Then find where that line intercepts the curve for a 1ms pulse. In our case it's around 12A (red line). The SOA curves are given for a few arbitrary pulse widths. If your pulse width it's one of them, you'll have to do some rough interpolation.

![image](https://user-images.githubusercontent.com/882613/168476417-d340e252-6493-4dbf-bdcf-b22a28c7e939.png)

3. Now we have the DC bias conditions. For ideal class A operation, the maximum possible power efficiency is 50%. The bias power is 125V*12A=1500W, so the maximum output RF output power would be 750W.
