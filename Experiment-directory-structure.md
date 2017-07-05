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
    subject_files/
        [log_81.txt, log_82.txt, ... ]
        [experiment_manager_81.csv, ... ]
        [summary_81_date.csv, ... ]
    experiment/
        [experiment.py] # Gets copied to each Pi
        [parameters.csv] # Gets copied to each Pi
        [expt_details.expt] # tells us which files contain the experiment and parameters
    metadata/
        [consolidated log files]
        [consolidated summary files]
        [experiment_manager_all.csv] # Some kind of consolidated experiment manager file