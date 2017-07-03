# Experiment directory structure

    home/
        pi/
            Experiment/ # Set up this directory manually
                [identity.txt] # Contains identity information, i.e. subject number
                [experiment.py]
                [parameters.csv]
                [experiment_manager.csv] # This should contain the session information, subject number, etc
                Data/
                     [data files]
                Log/
                    [log.txt]

# Remote directory structure
    data/
        [data files] # Copy these as they are finished
    log/
        log_81.txt
        log_82.txt
        log_83.txt
        log_84.txt
        log_85.txt
        log_86.txt
    experiment/
        [experiment.py] # Gets copied to each Pi
        [parameters.csv] # gets copied to each Pi
        [experiment_manager_all.csv] # Some kind of consolidated experiment manager file