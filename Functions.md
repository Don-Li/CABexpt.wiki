Here you will find all of the functions needed to use the `CABexpt` package.  

[**Log file functions**](#log-file)
* `update_log( time, entry, directory )`
* `make_new_log()`
* `restart_log()`

[**Utility functions**](#utility)  
[Temperature](#read-the-temperature)  
* `read_temp()`  

[Date](#get-the-date)  
* `get_date_dmy()`  
* `get_date_hm()`
* `get_date_hmdmy()`

[**Read files**](#reading-from-file)
* `read_experiment_params( file_name, subject, session )`

***

# Log file  
See [documentation](https://github.com/Don-Li/CABexpt/wiki/log.txt) to learn more about log files.
## Update the log file  
### Usage  
`update_log( time, entry, directory )`  
### Description  
Add an entry to the log file.  
The entry is saved to `directory/log.txt`.
### Value  
Writes an entry to the log file, tagged with the time. Function does not return a value.  




***

# Utility

## Read the temperature
### Usage  
`read_temp()`  
### Description
Make a command line call to read the temperature.  
### Value
Returns a character string `temp=xx.y'C`, where xx.y is the temperature to one decimal place.  
***

## Get the date
### Usage
`get_date_dmy()`  
`get_date_hm()`  
`get_date_hmdmy()`  
### Description
Get the date.  
`get_date_hmdmy()` is mainly for making a nice file name when writing files that need the date in the name.
### Value
`get_date_dmy()` returns the date in dd.mm.yyyy format as a string.  
`get_date_gm()` returns the time in hh.mm (hours and minutes) as a string.  
`get_date_hmdmy()` returns the date and time in hh_mm_dd_mm_yyy format as a string.
***

# Reading from file

## Read experiment parameters
### Usage
`read_experiment_params( file_name, subject, session )`
### Description
Read the .csv file at `file_name` and look for the column with the subject as `subject` and session as `session`.
The log files are updated if there are errors or if a row that matches `subject` and `session` is found.
### Details
The .csv at `file_name` should have one column that has the header "subject" and one that has the header "session". Otherwise errors will be returned and recorded in the log file.
### Value
Returns a dictionary with keys `subject`, `session`, and whatever parameter names are in `file_name`. The parameter values are what is specified in `file_name`.