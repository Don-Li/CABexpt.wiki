This is a list of the classes that are used in CABexpt.

[**Stimuli and operanda**](#stimuli-and-operanda)
* [`stimulus_operandum`](#stimulus_operandum)
* [`stimulus`](#stimulus)
* [`operandum`](#operandum)

[**Event records**](#event-records)
* [`event_record`](#event_record)


---
---
# **Stimuli and operanda**
## `stimulus_operandum`
### Description
Contains generic information for managing the outputs and inputs. A parent class to the `stimulus` and `operandum` classes.

### Initialisation
* `stimulus_operandum( definition_dict, pigpio_pi )`

### Arguments
* `definition_dict`  
  * A dictionary that maps stimulus names to GPIO pin numbers.
* `pigpio_pi`  
  * A `pigpio.pi` object or a `CABmanager` object.

### Attributes
* `self.name_to_number`  
  * A `dict` that maps stimulus names to GPIO pin numbers.
* `self.name_to_number`  
  * A `dict` that maps GPIO pin numbers to stimulus names.
* `self.status`  
  * A `dict` that maps stimulus names to their on/off status (1 or 0).

### Methods  
No methods for this parent class.

---
## `stimulus`  
### Description  
Inherits from `stimulus_operandum`. Used for managing outputs (i.e. keylights and hopper).

### Initialisation
* `stimulus( definition_dict, pigpio_pi )`

### Arguments
* `definition_dict`  
  * A dictionary that maps stimulus names to GPIO pin numbers.
* `pigpio_pi`  
  * A `pigpio.pi` object or a `CABmanager` object.

### Attributes  
All attributes are inherited from `stimulus_operandum`.  

### Methods
#### Method arguments
* `stimuli` is a `list` containing named outputs.
* `stimulus` is a `str` naming an output.
#### Methods
* `on( stimuli )`  
  * Turn on all outputs named in `stimuli`.
* `off( stimuli )`  
  * Turn off all outputs named in `stimuli`.
* `on1( stimulus )`  
  * Turn on output named by `stimulus`.
* `off1( stimulus )`  
  * Turn off output named by `stimulus`.
* `read( stimulus )`  
  * Read the status of all outputs named in `stimulus`.
* `read1( stimulus )`  
  * Read the status of output named by `stimulus`.
* `all_off( stimulus )`  
  * Turn off all stimuli managed by the `stimulus` object.
* `all_on( stimulus )`  
  * Turn on all stimuli managed by the `stimulus` object.



---
## `operandum`  
### Description  
Inherits from `stimulus_operandum`. Used for managing inputs (i.e. response keys).

### Initialisation
* `operandum( definition_dict, pigpio_pi, bounce, clock )`

### Arguments
* `definition_dict`
  * A `dict` that maps stimulus names to GPIO pin numbers.
* `pigpio_pi`
  * A `pigpio.pi` object or a `CABmanager` object.

### Attributes
* `self.name_to_number`
  * Inherited from `stimulus_operandum`.
* `self.number_to_name`
  * Inherited from `stimulus_operandum`.
* `self.status`
  * Inherited from `stimulus_operandum`. Not used in `operandum`.
* `self.bounce`
  * Key bounce filter in milliseconds.
* `self.monitor`
  * Holds callback functions for inputs.
* `self.key_on`
  * `None` is no key has been pressed. Otherwise, a `str` naming the key that was pressed.
* `self.clock`
  * A `clock` object for recording the time.


### Methods  
#### Method arguments
None of the `operandum` methods have arguments.

#### Methods
* `teardown()`
  * Calls `.cancel()` for all callbacks in `self.monitor`. Turns off all inputs.
* `key_reset()`
  * Set `self.key_on` to `None`
* `callback( gpio, level, tick )`
  * This is the callback associated with each input. Contained in `self.monitor`. When the callback is triggered, sets the `self.key_on` to a `str` naming the input that was activated, and updates the time in the `self.clock` slot.
* `key_pressed()`
  * Returns the `True` if `self.key_on != None`.
* `get_key()`
  * Returns the value of `self.key_on`

---
---

# **Event records**  
## `event_record`  
### Description
Stores information about what happened during the experiment.  

### Initialisation
* `event_record( experiment_name, CABmanager, extra_columns )`

### Arguments
* `experiment_name`
  * A `str` naming the experiment.
* `CABmanager`
  * A `CABmanager` object. Used for getting session and subject information. Defaults to `None`
* `extra_columns`
  * A `list` of `str` naming extra columns in the event record. Defaults to `None`

### Attributes
* `self.event_record`  
  * A `list`. Initialised as an empty list. 
* `self.subject`  
  * A `str` naming the subject  
* `self.experiment_name`  
  * A `str` naming the experiment.  
* `self.start_date`  
  * A `str` naming the start date for the session.  
* `self.start_time`  
  * A `str` naming the start time for the session.    
* `self.end_date`  
  * A `str` naming the end date for the session.  
* `self.end_time`  
  * A `str` naming the end time for the session.  
* `self.file_name`  
  * A `str` naming the file name saving the event record.  
* `self.extra_events`  
  * A `list` of `str` naming the names of extra columns.
* `self.directory`
  * A `str` naming the directory for saving the event record.

### Methods
#### Method arguments
* `event`
  * A `str` naming the event to be appended to the end of the event record.
* `time`
  * A `str`, `int`, or `float` giving the time to be appended to the end of the event record.
* `tuple_extra`
  * A `tuple` containing extra entries to the event record.
* `directory`
  * A `str` naming the directory for saving the event record.
* `extra_array_names`
  * A `list` containing `str` naming an extra array.
* `extra_arrays`
  * A `list` of `list` or `tuple` containing extra arrays.
* `index`
  * An `int` specifying a `tuple` in the event record.

#### Methods
* `record( event, time )`
  * Append a `(time, event)` `tuple` to the end of the event record.
* `record_extra( event, time, tuple_extra )`
  * Append a `(time, event, tuple_extra)` `tuple` to the end of the event record.
  * For example, suppose `tuple_extra = ( 1, 2 )`, then `(time, event, 1, 2)` is appended to the event record.
* `set_end_date()`
  * Set the end date and end time of the event record as the current time.
* `set_start_date()`
  * Set the start date and start time of the event record as the current time.
* `save_csv( directory, extra_array_names, extra_arrays )
  * `directory` defaults to `None`. If `None`, the event record is saved to the directory in `CABmanager`. Otherwise, the event record is saved in `directory`.
  * The lists in `extra_arrays` are written in a column at the end of the event record, with headers specified by `extra_array_names`.
* `delete( index )`
  * `index` defaults to `None. If `None`, delete the last entry in the event record. Otherwise delete the `index`th entry in the event record.

### Notes
* We define the `self.event_record` as a list of tuples instead of having separate lists for the event and the time. This is because constructing and appending a tuple is faster than two appends.