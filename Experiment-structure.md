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



Construct the `stimulus` and `operandum` classes inside the `CABmanager`
1. Define outputs
Call the constructor from `CABmanager`
2. Define inputs
Call constructor from `CABmanager`

Construct the `event_record` class
1. Call constructor from `event_record`

Reset the session timer
Make the main loop
`while things do stuff:`

Clean up and teardown
1. Tear down inputs  
2. Set all outputs to zero
3. Stop the `pigpio.pi` object
4. OS call `sudo killall pigpiod`

Save event record
1. Upload to Dropbox
2. Update log file
