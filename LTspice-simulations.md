The Easy RFPA was designed using SPICE circuit simulations using LTspice, a freeware SPICE circuit simulator, available for Windows and MacOS. [It can be downloaded here.](https://www.analog.com/en/design-center/design-tools-and-calculators/ltspice-simulator.html)

This page gives a brief overview of how to run the simulations, for new users of LTspice.

## Overview of simulation files
The LTSPICE simulations directory contains all the necessary files to run the simulations (aside from the installation of LTspice itself).
There are several pre-made schematic files (.asc extension) set up for different purposes. 

## Running an AC simulation
First open up Easy_RFPA_S2_fixedvalues.asc. You should see a schematic appear similar to below:
(screenshot)

Navigate to the repo's LTSPICE directory and open the file "general_AC_plots.plt".

Several plots should appear in the waveform window. If the y-axes are set wrong, right click on any of the subplots and select "Autorange Y-axis". I also highly recommend putting LTspice in vertical tile mode (Window > Tile Vertically) when viewing multiple waveforms.

The demo simulation was set up to run an AC simulation, and the file we loaded displays some basic AC parameters such as the S-parameters (S11, S22, S21), the input and output impedances, and the Rollet stability factor.

## Running a transient simulation

This same .asc file is also capable of running a transient simulation with a couple modifications. 
In the schematic window, find the text block starting with "; main simulation statement". To edit this text, Ctrl + right click it. This will bring up a text editor as shown below:

Without doing anything else, click the Run button on the toolbar (looks like a running person). The simulation should only take a few seconds, and will open a blank waveform window.

Click on the waveform window. This will change some of the available options in LTspice's drop-down menus. Select "Plot settings" and then the "Open Plot Settings File" option, as shown below:
(screenshot)

All we want to do is comment out the line starting with ".ac" and uncomment the line starting with ";.tran". Lines starting with a semicolon are commented. After making these changes, click "Ok" on the text editor window.

Once again, run the simulation by clicking the "Run" button on the toolbar. It should complete in a few seconds. Some nonsense may show up in the waveform window, since it was still configured for showing AC analysis results.

Select the waveform window, and once again select Plot Settings > Open Plot Settings File. This time, select "general_tran_plots_twoperiods.plt". A of time-domain waveforms should appear, showing a single RF pulse. The waveforms include the gate, drain, and source voltages of one of the power FETs. 



