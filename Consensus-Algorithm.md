The consensus algorithm is represented via a function which must be implemented. See [[1]](https://github.com/RukNdf/DCASim/blob/main/simple/sim.py#L41), [[2]](https://github.com/RukNdf/DCASim/blob/main/pseudo-paxos/pseudo-paxos.py#L28), and [[3]](https://github.com/RukNdf/DCASim/blob/main/multipaxos/multipaxos.py#L223). The function receives three parameters, the [node](https://github.com/RukNdf/DCASim/wiki/Node) an event happened to, the [event](https://github.com/RukNdf/DCASim/wiki/Events), and the [debug function](https://github.com/RukNdf/DCASim/wiki/DebugF) which can be used to debug the algorithm or to show what the algorithm is doing as the simulation runs. 

A common way to structure the function is to give each node a type, then during each call the node first get separated by type(e.g. leader, replica), then by the type of the event(e.g p1a, propose), to then process the event as a node of that type should. 

As the function gets send by parameter the name can be arbitrary. 

```alg(node, event, debugF)```

- [Node](https://github.com/RukNdf/DCASim/wiki/Node)

The node object. The default object only requires nodes to have a name and a connection. 

For the sake of simplicity and readability it's advised to set the parameters that will be used during simulation in the same function that initializes the topology, such as initializing lists as empty lists and attributes that might be checked before being set to None. 

- [Event](https://github.com/RukNdf/DCASim/wiki/Events)

The event that happened to the node. The default Msg object only requires a destination and type.

As event objects must be unique (an event with an identifier I can only be created and only be received once) all attributes should be set during initialization and it shouldn't be necessary to preinitialize attributes. 

- [debugF](https://github.com/RukNdf/DCASim/wiki/DebugF)

The [debug function]https://github.com/RukNdf/DCASim/wiki/DebugF). 

It can be used during implementation to debug the code and should be used in a finalized algorithm to explain the execution to the user. 

## Functions
The base file contains certain functions to make the implementation simpler and more readable. 

- `duplicateMSG(orig)`

Returns a duplicate of a Msg object with all parameters equal but with a new unique _id. 

- `addDelayedEvent(event, t)`

Sets the event to happen after t time units.

- `addMsgEvent(event, src, dst)`

Adds sends a Msg event from the source to the destination, using the proper latency as a a delay. Src must be a node but dst can either be a node or a name. 

- `broadcast(node, event, duplicate=duplicateMSG)`

Broadcast the event to all nodes connected to node. Requires a duplicate function to properly duplicate the event with a new id (by default uses duplicateMSG). 

- `conditionalBroadcast(node, event, excludeFunc, duplicate=duplicateMSG)`

Uses an exclude function to only broadcast to the connected nodes that pass the function. excludeFunc receives a possible destination node object and returns a boolean. 

Can be used with a lambda function. e.g. `conditionalBroadcast(node, event, lambda n : n.type == 'acceptor')` to only broadcast to acceptors.