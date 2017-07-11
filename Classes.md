This is a list of the classes that are used in CABexpt.

**Stimuli and operanda**  
`stimulus_operandum`  
* Contains generic information for managing the outputs and inputs. Essentially serves as a virtual class to link the `stimulus` and `operandum` classes.

`stimulus`  
* Inherits from `stimulus_operandum`. Used for managing outputs (i.e. keylights).

`operandum`  
* Inherits from `stimulus_operandum`. Used for managing inputs (i.e. response keys).

**Event records**
`event_record`
** 