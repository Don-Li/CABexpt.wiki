Here you will find all of the functions needed to use the `CABexpt` package.  

[**Utility functions**](#utility)  
[Temperature](#read-the-temperature)  
* `read_temp()`  

[Date](#get-the-date)  
* `get_date_dmy()`  
* `get_date_hm()`

# Utility
***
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
### Description
Get the date.
### Value
`get_date_dmy()` returns the date in dd.mm.yy format as a string.  
`get_date_gm()` return the time in hh.mm (hours and minutes) as a string.
***

