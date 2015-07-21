![PackIO Master Setup window](https://s3.amazonaws.com/webimagespacker/SealTest.png)

The seal test window allows the user to test the access and input resistance of a recorded cell by calculating the response current to square pulse voltage commands.  It can be operated in two modes: "Internal" or "External".  Internal mode, selected by clicking the "Internal Seal Test" button near the top left of the window, produces pulses of the specified parameters to the selected "Output Channel".  This should be connected to the command of the electrophysiological amplifier to drive the cell.  If internal mode is not selected, external mode (so called because the seal test pulses are provided by the amplifier) is used.  The sync channel from the electrophysiological amplifier should be connected to the selected "Sync Channel (external output)".

The voltage and current channels for the recorded cell need to be appropriately set with the correct gains.

The number of samples acquired per run loop of the seal test subroutine can be set, as well as the sample clock rate at which to acquire samples.  The pulses per acquisition and actual clock rate are then displayed above the graph on the right.

The seal resistance is displayed by the needle and the large grey box directly to the left of the START and STOP buttons (which commence and cease acquisition and, if in internal mode, generation of the seal test pulses).  The displayed access and input resistances are correct after the appropriate recording configuration is obtained.

The graph on the right shows the response to the seal test pulses.  The voltage pulses can also be displayed by toggling the "Voltage On/Off?" button on the upper left of the graph.

Configurations can be saved for later use and loaded by selection from the dropdown box.
