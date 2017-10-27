One of the main uses of the CABexpt package is to make running experiments easier by abstracting the interface with the GPIOs (general purpose input-output). This allows us to toggle the stimuli and record responses without having to know how to use the underlying `pigpio` package. In this document, we describe the general structure of an experiment and the things that are set up at each step.

# 1. Construct a `CABmanager` object.
The `CABmanager` object contains session information and sets up the `pigpio` processes and objects.
* Changes directory
* Record in log file that the experiment started
* Read session information (session number), record in log file
* Start `pigpiod`, record in log file
* Make `pigpio.pi` object, record in log file  
The `pigpio.pi` object is the interface between Python and the `pigpio` daemon
* Record subject information
* Read experiment parameters in parameter file, record in log file

# 2. Set up inputs

# 3. Set up outputs

# 4. Set up event record

# 5. Main loop for the experiment

# 6. Save event record

# 7. Tidy up
* Turn all outputs off
* Turn all inputs off
* CABmanager teardown  
Stop `pigpio.pi` object, record in log file
