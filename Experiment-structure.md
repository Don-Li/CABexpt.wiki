Construct a `CABmanager` object.  
1. Set up the pigpio daemon  
Make an OS call to `sudo pigpiod`  
2. Read the identity file  
Set the `subject` and `experiment_name` slots.  
3. Download the experiment files  
4. Download the parameter file  
Set up the `parameter_manager` object inside the `CABmanager`  
Record parameter setting in the log file
5. Set up the `pigpio.pi` object  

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
