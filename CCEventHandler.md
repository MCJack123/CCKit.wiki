An imaginary protocol/interface that [[CCApplication]] uses to handle events.
## Properties
* *string* name: A unique name for the object
* *string* class: The name of the class of object
* *table* events: The events this object listens to
    * *table* `<event name>`: The actions and objects to call on each event. See all events [on the CC wiki](http://www.computercraft.info/wiki/Os.pullEvent#Event_types).
        * *function* func: The function to call
        * *string* self: The name of this object
## Notes
This class does not actually exist: this is just a protocol that [[CCApplication]] uses when registering objects and handling incoming events. It probably would have been nice to think of this as an actual class, though.