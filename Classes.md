This is a list of the classes that are used in CABexpt.

---
---
## **Stimuli and operanda**  

### `stimulus_operandum`  
**Description**  
&nbsp;&nbsp;&nbsp;&nbsp; Contains generic information for managing the outputs and inputs. Essentially serves as a virtual class to link the `stimulus` and `operandum` classes.  
**Attributes**

---

### `stimulus`  
**Description**  
&nbsp;&nbsp;&nbsp;&nbsp; Inherits from `stimulus_operandum`. Used for managing outputs (i.e. keylights).

**Attributes**

**Methods**

---

### **`operandum`**  
**Description**  
&nbsp;&nbsp;&nbsp;&nbsp; Inherits from `stimulus_operandum`. Used for managing inputs (i.e. response keys).

**Attributes**

**Methods**

---
---

## **Event records**  
### `event_record`  
**Description**  
&nbsp;&nbsp;&nbsp;&nbsp; Stores information about what happened during the experiment.  

**Attributes**
* `self.event_record` A list that is appended to for recording a `(event,time)` tuple.
* `self.subject` A character string containing the subject identifier.
* `self.experiment_name` A character string containing the experiment name.
* `self.start_date` A character string containing the start date for the session.
* `self.start_time` A character string containing the start time for the session.
* `self.end_date` A character string containing the end date for the session.
* `self.end_time` A character string containing the end time for the session.
* `self.file_name` A character string containing the file name for writing the event record to file.
* `self.extra_events`

**Methods**


**Notes**
* We define the `self.event_record` as a list of tuples instead of having separate lists for the event and the time. This is because constructing and appending a tuple is faster than two appends.