In DCASim the topology is made out of interconnected nodes. 

Each node is an [object](https://github.com/RukNdf/DCASim/blob/main/base.py#L84), with an unique name and *con*. 

*Con* is a dictionary of node names to latency, with latency being a number or a function. If it's a number that number gets used as the latency. If it's a function that function is called with the node object and the name of the destination node and the result is used as the latency instead. Currently the minimum latency supported is 1 time unit. 

The [simulation](https://github.com/RukNdf/DCASim/wiki/Simulate) function expect two topology parameters, a list of all nodes in the topology and a dictionary of those same nodes with the key being the name of each node.

The base file has a node object included but as it's [python](https://github.com/RukNdf/DCASim/wiki/Python) any object with valid name and con attributes works.

## Example

The following code demonstrates how to initialize a topology and the necessary structures to access it. It manually creates everything which is simpler but not ideal. For the purposes of simulation it's often preferable to automatize this process and initiate the topology using [constants](https://github.com/RukNdf/DCASim/blob/main/multipaxos/multipaxos.py#L22) or [reading from files](https://github.com/RukNdf/DCASim/blob/main/simple/top.py). 

```
#use the base node object
from base import Node
#initialize topology as a list
topology = []
#create one node with each name
for name in ('A','B','C'):
 #Initialized node object with a name and concatenates it to the topology list
 topology += [Node(name)]

#initialize topology dictionary
topD = {}
#iterate through nodes and add them to the dictionary
for node in topology:
 topD[node.name] = node

#manually insert latency values
topD['A'].con['B'] = 7
topD['A'].con['C'] = 5
#
topD['B'].con['A'] = 7
topD['B'].con['C'] = 10
#
topD['C'].con['A'] = 5
topD['C'].con['B'] = 10

#we now have the topology list "topology"
```
This code generates the following topology. 

![](https://raw.githubusercontent.com/RukNdf/DCASim/main/Wiki/topology.svg)

Note that there's no distinction between the nodes besides the name, and while you could use the name to differentiate between the types (e.g. proposer-A and acceptor-B in a paxos topology) it's advised to use additional attributes instead. 

E.g. 
```
node = Node('A')
node.type = 'leader'
```
rather than
```
node = Node('leader-A')
```