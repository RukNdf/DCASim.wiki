The log file is the "non-formatted" result of the simulation. The log is a list of tuples with three value. 

`(time, event, source)`

Time is the time at which the event was either sent or received. Event is the event (which includes the destination node). Source is the source that caused/sent the event, or none if the event was being received at that time.   

e.g. 
` -init-> A` followed by `A -ev-> B` with a latency of 5u:

```
[(0, <init A>, None), 
 (0, <event ev to B>, A), 
 (5, <event ev to B>, None)]
```

## Formatting 
The base file has a function that formats the log file, grouping the send/receive operations and returning them in a dictionary mapping the id of each event to the resulting list.

Each list can have either 3 values if the event doesn't have a source, or 4 if it does. 

`[event, None, time_received]` or `[event, source, time_sent, time_received]`

e.g.
The previous log example would result in something like 

```
{'init': [<init A>, None, 0], 
 'ev':   [<event to B>, A, 0, 5]}
```