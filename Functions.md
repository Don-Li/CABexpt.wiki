Here you will find all of the functions needed to use the `CABexpt` package.  

[**Log file functions**](#log_file)
* `update_log( time, entry )`
* `make_new_log()`
* `restart_log()`

[**Utility functions**](#utility)  
[Temperature](#read-the-temperature)  
* `read_temp()`  

[Date](#get-the-date)  
* `get_date_dmy()`  
* `get_date_hm()`
* `get_date_hmdmy()`

***

# Log file  
See [documentation](https://github.com/Don-Li/CABexpt/wiki/log.txt) to learn more about log files.
## Update the log file  
### Usage  
`update_log( time, entry )`  
### Description  
Add an entry to the log file.  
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

