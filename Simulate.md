Main function. 

Has an internal discrete clock that starts at 0 and increases by one after each step. At each step all events of that time are sequentially processed until there are no events left. 

Nodes can generate new events while processing but those events must be set to happen at t+1 or later. 

Returns a log of the simulation. 

## Parameters
```simulate(initialEventList, topology, topDict, alg, debugF=noDebug, clean=True)```

- initialEventList

Initial eventList
- topology

List of all [node objects](https://github.com/RukNdf/DCASim/wiki/Node)
- topDict

Dictionary of all [nodes](https://github.com/RukNdf/DCASim/wiki/Node) with the node name as the key
- alg

Consensus algorithm function

- debugF

[Debug function](https://github.com/RukNdf/DCASim/wiki/DebugF)

- clean

Boolean, cleans the eventList of all invalid keys. Shouldn't be needed with proper implementations. 