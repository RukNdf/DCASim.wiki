Main function. 

Has an internal discrete clock that starts at 0 and increases by one after each step. At each step all events of that time are sequentially processed until there are no events left. 

Nodes can generate new events while processing but those events must be set to happen at t+1 or later. 

Returns a log of the simulation. 

## Parameters
```simulate(initialEventList, topology, topDict, alg, debugF=noDebug, clean=True)```

- initialEventList

&nbsp;&nbsp;  Initial [eventList](https://github.com/RukNdf/DCASim/wiki/Events)

&nbsp;
- topology

&nbsp;&nbsp; List of all [node objects](https://github.com/RukNdf/DCASim/wiki/Node)

&nbsp;
- topDict

&nbsp;&nbsp; Dictionary of all [nodes](https://github.com/RukNdf/DCASim/wiki/Node) with the node name as the key

&nbsp;
- alg

&nbsp;&nbsp; Consensus algorithm function

&nbsp;
- debugF

&nbsp;&nbsp; [Debug function](https://github.com/RukNdf/DCASim/wiki/DebugF), defaults to the bank [noDebug](https://github.com/RukNdf/DCASim/blob/main/base.py#L123) function 

&nbsp;
- clean

&nbsp;&nbsp; Boolean, cleans the eventList of all invalid keys. Shouldn't be needed with proper implementations. 