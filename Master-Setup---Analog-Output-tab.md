![PackIO Master Setup window](https://s3.amazonaws.com/webimagespacker/Output.png)

The display in the top of the output tab of the Master Setup window shows which outputs will be generated.  It has two tabs which show the output either in the scale ("Formatted epochs") set by the Epoch Loader (described below), if used, or as raw voltage outputs ("Voltage output").
	Selecting an "Output device" on the lower left will automatically update the available channels.  Each channel's output can be specified by a MATLAB file, an epoch, or a set voltage:
•	MATLAB: Use the following commands in MATLAB to write the vector TestRamp to a file TestRamp.dat which can then be loaded into PackIO on a given channel by clicking the LOAD button in the Load MATLAB column: fid=fopen('TestRamp.dat','w','l');fwrite(fid,TestRamp,'double');fclose(fid);
•	Epoch: Clicking LOAD in the "Load epoch?" column will open a program written by Volodymyr Nikolenko, based on pClamp from Axon Instruments, to set various types of stimulation protocols such as steps, ramps, and trains.  Gains can be set here so that the user does not have to keep track of voltage to amplitude transformations.  Multiple sweeps of a given epoch can also be produced.  Individual epochs can be saved for later use.
•	Set voltage: A constant voltage can be set for a specified amount of time after which that channel will be set to a given "post set value" after the output is generated.
	Configurations can be saved and loaded so that the user does not have to set the appropriate output for each channel every time the same output paradigm is desired.

