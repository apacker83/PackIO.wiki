![PackIO Master Setup window](https://s3.amazonaws.com/webimagespacker/MasterSetup.png)

The Master Setup window controls which channels are recorded, what outputs are generated, and how digital lines are set when the START and STOP buttons are pressed in the main window.  It also controls how and which channels are displayed on each of the seven main displays.  This window automatically opens when PackIO is initially run.  While this window is open, no other Labview windows can be accessed.

At the top of the Master Setup window is a critical dropdown box labeled "Experimental type" which controls what type of acquisition, generation, or both is performed as described below:
* "Acquire immediately": Acquire the specified channels when START is pressed.
* "Acquire upon external trigger": Acquire the specified channels after START is pressed and when the trigger condition, as specified by the controls to the right, are met.
* "Start acquisition and output immediately": Acquire the specified channels and generate the specified outputs when START is pressed.
* "Synchronize acquisition and output on external trigger": Acquire the specified channels and generate the specified outputs after START is pressed and when the trigger condition, as specified by the controls to the right, are met.
* "Acquire immediately and output upon user input": Acquire the specified channels when START is pressed.  Generate the specified outputs when the user presses the "Fire output" button in the main window.
* "Acquire immediately and output upon external trigger": Acquire the specified channels when START is pressed.  Generate the specified outputs when the trigger condition, as specified by the controls to the right, are met.
* "Acquire immediately and output specified number of times": Acquire the specified channels and generate the specified outputs the number of times specified in the main window output section when START is pressed.

Note that acquisition and generation operations which are synchronized between two separate cards, for example between a PCI-6052E and a PCI-6733, require that a RTSI cable be physically installed to connect the two cards inside the computer and appropriately indicated in the NI-MAX configuration software.

The "Analog Input" tab of the Master Setup window controls how many channels are acquired at which frame rate and within what range (upper left.)  Those channels can be turned on and off quickly by clicking the green buttons in the column by each channel.  The options in this window are self explanatory, except for the gains, which are multiplied by the raw voltage recorded by the DAQ card.  Further details and examples are given in the lower left corner of this window.  Configurations (left) can be saved and loaded at a later date so that these options need not be specified each time a similar recording configuration is used.
