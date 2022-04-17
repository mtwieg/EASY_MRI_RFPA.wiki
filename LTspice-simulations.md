The Easy RFPA was designed using SPICE circuit simulations using LTspice, a freeware SPICE circuit simulator, available for Windows and MacOS. [It can be downloaded here.](https://www.analog.com/en/design-center/design-tools-and-calculators/ltspice-simulator.html)

This page gives a brief overview of how to run the simulations, for new users of LTspice.

## Overview of simulation files
The LTSPICE simulations directory contains all the necessary files to run the simulations (aside from the installation of LTspice itself).
There are several pre-made schematic files (.asc extension) set up for different purposes. 

## Running an AC simulation
First open up Easy_RFPA_S2_fixedvalues.asc. You should see a schematic appear similar to below:
(screenshot)

Without doing anything else, click the Run button on the toolbar (looks like a running person). The simulation should only take a few seconds, and will open a blank waveform window.

Click on the waveform window. This will change some of the available options in LTspice's drop-down menus. Select "Plot settings" and then the "Open Plot Settings File" option, as shown below:
(screenshot)

Navigate to the repo's LTSPICE directory and open the file "general_AC_plots.plt".

Several plots should appear in the waveform window. I highly recommend putting LTspice in vertical tile mode (Window > Tile Vertically) when viewing multiple waveforms.

The demo simulation was set up to run an AC simulation, and the file we loaded displays some basic AC parameters such as the S-parameters (S11, S22, S21), the input and output impedances, and the Rollet stability factor.

## Running a transient simulation

This same .asc file is also capable of running a transient simulation with a couple modifications. 
In the schematic window, find the text block starting with "; main simulation statement". To edit this text, Ctrl + right click it. This will bring up a text editor as shown below: