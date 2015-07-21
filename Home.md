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

# The Main Window of PackIO
![PackIO Main Window](https://s3.amazonaws.com/webimagespacker/packio.png)
The main window of PackIO shown above is where all the major features of the program can be accessed.  On the left side are the seven numbered main displays which show incoming data.  The controls on the right are described below:

## Tabs on the upper right
* Display options
 * Plot update mode controls the manner in which data is updated to the main displays at the left.
 * Samples to acquire per loop is the number of samples the card attempts to read from every channel of an acquisition during each loop of the main program's operation.  The default of -1 will acquire as many samples as are available.
 * Sync time axes locks the x-axes of the main display windows to the x-axis shown in the "To display" box.
 * Seconds of data to view indicates how much time to display in the main displays.
* Statistics displays information regarding the condition of PackIO.  These statistics are useful when diagnosing issues with slower computers.
* Counting implements certain functions of the counters which most DAQ cards have.  As of this writing, the count is merely displayed, and can be divided by a user-set value.
* Advanced allows the user to set a value to which an output channel will be set after completion of a task.  Normally, this value is zero, but there are instances, for example when controlling certain pieces of equipment such as laser controllers, in which a negative value may be desired.

## Gain controls
The gain of an input channel can be adjusted during a recording to the value in New gain by clicking the Adjust button.

## Recording controls
If the button on the upper left is not lit, it will read "Monitor" which indicates no data will be recorded to a file selected by the user (but data may still be recorded if the "Go back" feature is enabled, see below.)  If the "Monitor" button is clicked, it will become lit and read "Record" in which case the user will be prompted for a file name when START is clicked and recording commences.

The button on the far right enables the "Go back" feature.  This feature records all data, even when the user does not explicitly specify to record.  The user can click "Go Back" if the user decides he or she actually wants the data just displayed.  The file name of where the data has been stored is then displayed in a dialog box.

## Electrophysiology controls
These buttons open new windows as described below.

Main display controls whether the main displays are plotted or not.  Turning off the main displays can be useful during episodic recordings, especially when using a slow computer, as it decreases the computational load of the program.

## Output controls
* Fire output commences the generation of the output sequence selected in Master Setup when that sequence's generation time is set by the user, not a trigger or acquisition event.
* Unfired is lit and reads "Fired" when an output sequence was successfully generated.
* Times to run output is enabled when the Master Setup Experimental type is set to "Acquire immediately and output specified number of times".  Then the output is generated the number of times specified.  This option is useful when the same output needs to be run repeatedly, but note that this option is not hardware-timed, so the delay between repetitions is variable.  (If precise timing is required, the output desired should be completely specified, however many times it is repeated, in the Master Setup output tab.)
* The chart shows which outputs are currently set to be generated.  The "Formatted epochs" tab shows the outputs in the scale set in the Master Setup output tab whereas the "Voltage output" tab shows the outputs as the raw voltage that will be produced by the DAQ card.

## Setup/Start/Stop/Close/Quit Labview controls
SETUP opens the Master Setup window.
START begins the input/output operation, which disables accessibility of certain features in the main window until STOP is pressed.
STOP ceases the current input/output operation.
CLOSE closes the PackIO program
If "Quit Labview?" is checked, pressing the CLOSE button will also quit Labview completely.
