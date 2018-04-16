## Registry

The Registry module provides an interface to query the Process Registry for Station and Query Collector Processes implemented via the erlang pg2 module.  

The interface allows:
* Lookup of Station PID via station code.
* Registering a Station process (as a key value pair consisting of station code and station PID).
* Lookup of Query Collector PID via the Query ID associated with the Query Collector.
* Registering a Query Collector process (using the query ID and the Query Collector PID).
* Checking if a Query is stale or active (check if the Query is still Registered via Registry).

## pg2  
pg2 implements process groups allowing one to send a message to one or all group members. The groups database is visible as well as distributed across all connected erlang nodes hence giving a distributed Process Registry.  
The following functions of pg2 were used in the Registry implementation.  

* ```create/1```  
It is used to create an empty process group named using either the station code or query ID.
* ```join/2```  
It is used to add a process to a process group.
* ```get_members/1```
It is used to get the list of all processes in a process group (named using station code or query ID).
* 
* ```


