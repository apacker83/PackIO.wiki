# Installation
This software requires a LabVIEW runtime engine and DAQmx drivers to run. Executables are available that were compiled for LabVIEW Runtime Engine 2013. Viewing and modifying the source code requires a full installation of LabVIEW.

# How to view or import data created by PackIO
Recorded data files can be viewed and imported in MATLAB with [EphysViewer](https://github.com/apacker83/EphysViewer), which was written by Brendon Watson and modified by Adam Packer. There is also a Python module, [paq2py](https://github.com/llerussell/paq2py), written by Lloyd Russell, for importing paq data.

# Running PackIO
When first run, PackIO will create the following directories in the directory the main program library is in if they do not already exist:
* TempData: where temporary data files produced by the Go back feature are stored.
* Configurations: contains four subdirectories
 * Epoch: individual epoch files should be stored here for use in the Epoch Loader
 * Input: input configurations should be stored here for use in the Master Setup input tab (see below)
 * Output: output configurations should be stored here for use in the Master Setup output tab (see below)
 * Seal: configurations for Seal Test should be stored here (see below)

See:
[Main Window](https://github.com/apacker83/PackIO/wiki/MainWindow)

[Master Setup - Analog Input tab](https://github.com/apacker83/PackIO/wiki/Master-Setup---Analog-Input-tab)
Master Setup - Analog Output tab
Master Setup - Digital Output tab
Seal Test
PackEphys
Episodic