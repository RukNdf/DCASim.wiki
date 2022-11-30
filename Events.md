Events in DCASim are an abstraction of anything that can happen to a node, be it the initialization of a server or a message sent from one node to another. Any events must have a destination, the node the event happens to; a type, an identifier describing what kind of event it is; and an unique identifier which is used to differentiate between otherwise similar instances of events.

The base file includes the [Msg](https://github.com/RukNdf/DCASim/blob/main/base.py#L10) object, which is an implementation of an event object with an automatically generated ID. 

The simulator expects the events to be in the eventList, a dictionary which maps the time (an int N >= 0) to the list of events. Timesteps without any events can be omitted from the list. 

## Example

The following example initializes an eventList with one message of type "init" being received by node A at the start of the simulation and a similar message being received by nodes B and C 5 time units later. 

```
#use default msg object
from base import Msg
#create event, Msg initialization receives destination and type as parameters 
ev1 = Msg('A','init')
ev2 = Msg('B','init')
ev3 = Msg('C','init')

#initializes eventList dictionary with ev1 as the only event at time 0 and ev2 at time 5
eventList = {0:[ev1], 5:[ev2, ev3]}
```

Note that as the keys are just keys they don't need to be added in order. 