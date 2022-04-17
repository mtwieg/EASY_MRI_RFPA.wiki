The Easy RFPA was designed using SPICE circuit simulations using LTspice, a freeware SPICE circuit simulator, available for Windows and MacOS. [It can be downloaded here.](https://www.analog.com/en/design-center/design-tools-and-calculators/ltspice-simulator.html)

This page gives a brief overview of how to run the simulations, for new users of LTspice.

For general help using LTwiki, I recommend [LTwiki](https://ltwiki.org/index.php?title=Main_Page), an unofficial user community. LTspice's built-in help files are also surprisingly useful for getting info about specific topics. Press F1 to bring up the help search window (try typing in ".ac". It should list a page documenting the AC analysis).

## Overview of simulation files
The LTSPICE simulations directory contains all the necessary files to run the simulations (aside from the installation of LTspice itself).
There are several pre-made schematic files (.asc extension) set up for different purposes. 

## Running an AC simulation
First open up Easy_RFPA_S2_fixedvalues.asc. You should see a schematic appear similar to below:

<img src="https://github.com/mtwieg/EASY_MRI_RFPA/blob/main/LTSPICE%20simulations/pics%20for%20wiki/opened_schematic_screenshot.png" width="640">

Without doing anything else, click the Run button on the toolbar (looks like a running person). The simulation should only take a few seconds, and will open a blank waveform window.

<img src="https://github.com/mtwieg/EASY_MRI_RFPA/blob/main/LTSPICE%20simulations/pics%20for%20wiki/after_run_screenshot.png" width="640">

Click on the waveform window. This will change some of the available options in LTspice's drop-down menus. Select "Plot settings" and then the "Open Plot Settings File" option, as shown below:

<img src="https://github.com/mtwieg/EASY_MRI_RFPA/blob/main/LTSPICE%20simulations/pics%20for%20wiki/open_plot_settings.png" width="640">

Navigate to the repo's LTSPICE directory and open the file "general_AC_plots.plt".

Several plots should appear in the waveform window. If the y-axes are set wrong, right click on any of the subplots and select "Autorange Y-axis". I also highly recommend putting LTspice in vertical tile mode (Window > Tile Vertically) when viewing multiple waveforms.

<img src="https://github.com/mtwieg/EASY_MRI_RFPA/blob/main/LTSPICE%20simulations/pics%20for%20wiki/ac_results.png" width="640">

The demo simulation was set up to run an AC simulation, and the file we loaded displays some basic AC parameters such as the S-parameters (S11, S22, S21), the input and output impedances, and the Rollet stability factor.

## Running a transient simulation

This same .asc file is also capable of running a transient simulation with a couple modifications. 
In the schematic window, find the text block starting with "; main simulation statement". To edit this text, Ctrl + right click it. This will bring up a text editor as shown below:

<img src="https://github.com/mtwieg/EASY_MRI_RFPA/blob/main/LTSPICE%20simulations/pics%20for%20wiki/edit_simcard_closeup.png" width="960">

All we want to do is comment out the line starting with ".ac" and uncomment the line starting with ";.tran". Lines starting with a semicolon are commented. After making these changes, click "Ok" on the text editor window.

Once again, run the simulation by clicking the "Run" button on the toolbar. It should complete in a few seconds. Some nonsense may show up in the waveform window, since it was still configured for showing AC analysis results.

Select the waveform window, and once again select Plot Settings > Open Plot Settings File. This time, select "general_tran_plots_twoperiods.plt". A of time-domain waveforms should appear, showing a single RF pulse. The waveforms include the gate, drain, and source voltages of one of the power FETs. 

<img src="https://github.com/mtwieg/EASY_MRI_RFPA/blob/main/LTSPICE%20simulations/pics%20for%20wiki/tran_smallvin_waveformsonly_wholepulse.png" width="640">

### Zooming in

This simulation logs data for the entire pulse. But for viewing the high-frequency waveforms, it's better to zoom in on just a few AC cycles. This can be done by adjusting the waveform window (click-drag over a region you want to zoom in on). But often it's better to tell the simulation to only log data exactly where one wants to look.

Find the transient simulation statement we uncommented earlier. Replace it with the following:

`.tran 0 {VG_tdelay+VG_tpad+tsettle_startlog+logperiods/f0} {VG_tdelay+VG_tpad+tsettle_startlog} 50n`

This will tell LTspice to only record waveforms over an interval lasting a specific number of RF periods, starting a specific amount of time after the gate bias is applied (to make sure everything has enough to settle into a periodic steady-state). These parameters are set elsewhere in the schematic.

Run the simulation, and you should see that the waveforms span exactly two RF periods (defined by the parameter f0, 5.1MHz by default).

<img src="https://github.com/mtwieg/EASY_MRI_RFPA/blob/main/LTSPICE%20simulations/pics%20for%20wiki/tran_smallvin_waveformsonly_twoperiods.png" width="640">

There are some handy tricks for quickly analyzing what's shown in the waveform window. For example, Ctrl + left click on any of the waveform names (for example, V(g1p). The text label above the plot window, not the waveform trace itself!). This will bring up a window which shows the average and RMS values of that waveform, calculated over the current interval. The reason why we set up the interval to last exactly two RF periods is so that these sort of calculations accurately reflect the periodic steady-state behavior of the circuit. Try zooming in on ~1.5 RF periods and then check the RMS/average values again, they will probably be quite different.

## Automatic measurements

The simulation includes some handy .meas statements, which tell LTspice to perform some simple analyses after each simulation. The results of these measurements are viewable in the SPICE Error Log (many things aside from errors end up there). To view the error log, go to View > SPICE Error Log. You should see something that looks like this:

<img src="https://github.com/mtwieg/EASY_MRI_RFPA/blob/main/LTSPICE%20simulations/pics%20for%20wiki/spiceerrorlog_smallvin_closeup.png" width="480">

Each line starting at "vout_rms_fund..." and ending in "f0" are the outputs of the .meas statements. Each line tells us the following:
* The RMS output voltage is 13.6992V 
* The voltage gain is 6.45689
* The output power is 3.75336W
* The gain in dB is 16.2005dB
* The power taken from the DC bias is 594.636W
* The power efficiency is 0.00631204 (0.63%)
* The RF frequency is 5.1MHz

.meas statements are very useful when used correctly, but their syntax is fairly tricky.

## Changing parameters
The simulations included in this repo make heavy use of parameters, which are basically user-defined variables. These parameters are set up using .param statements in the various text blocks on the schematic.

The previous transient simulation was done using a small RF amplitude. Next we will run the simulation with a much larger amplitude.

Find the text object which says ".param Vin_scale=0.1". Right click on it to bring it up in a text editor. Change 0.1 to 1, then hit Enter or click Ok. Run the simulation again. Use the same .tran statement from the previous step, we'll need it. 

Now the waveforms should show significant distortion, as the amplifier is being pushed beyond its compression point.

<img src="https://github.com/mtwieg/EASY_MRI_RFPA/blob/main/LTSPICE%20simulations/pics%20for%20wiki/tran_largevin_waveformsonly_twoperiods.png" width="640">

View the .meas outputs again. They should now show different values:
* RMS output voltage is 109.854V 
* Voltage gain is 5.17776
* Output power is 241.356W
* Gain in dB is 14.2828dB
* Power taken from the DC bias is 692.724W
* Power efficiency is 0.348416 (34.8%)
* RF frequency is 5.1MHz

We can see that the effective gain is now about 2dB lower, so the RFPA is passed its 1dB compression point. What if we wanted to find the 1dB compression point more accurately? Well, LTspice doesn't have a fancy feature for this like Cadence does. But we can get something close using parametric sweeps.

## Parametric sweeps
Find the following line and uncomment it. It should be found in the same text block as the .tran and .ac statements.

`;.step oct param Vin_scale 0.0625 1 4`

Run the simulation again. This time, the simulation will repeat many times, each with a different Vin_scale value. The waveforms for each iteration will overlay with each other in the waveform window. It can get quite messy, especially with multiple signals per plot plane. Also note that the trick for calculating average and rms values of traces will not work with swept simulations.

<img src="https://github.com/mtwieg/EASY_MRI_RFPA/blob/main/LTSPICE%20simulations/pics%20for%20wiki/tran_sweepvin_waveformsonly_twoperiods.png" width="640">

The .meas statements will evaluate on each iteration. View them in the SPICE error log again. This time, for each .meas statement you'll get a list of results, one for each step. The most interesting ones are pout_fund and g_db:

<img src="https://github.com/mtwieg/EASY_MRI_RFPA/blob/main/LTSPICE%20simulations/pics%20for%20wiki/errorlog_aftersweep.png" width="480">

So this is telling us that the 1dB compression point is very close to step 16, and at step 16 the output power was 208.19W. Therefore, the OP1dB is very close to 208.19W (53.18dBm). Not as fancy as a powerhouse simulation tool like SPECTRE, but definitely a better value proposition!
