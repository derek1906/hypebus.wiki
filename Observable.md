Abstract class that allows the object to be "observable": Updates content and trigger a callback in an interval with a given delay.

Inherits [[Entity]].

##Abstract Properties
| Name        | Type              | Description
| ----------- | ----------------- | ---------------
| id          | string            | Observable id

##Abstract Methods
Refer to [[Entity]].

###`.clearObserve()`
Clear list of observers.

Returns: `none`

###`.observe(Function fn, Number ms)`
Observe the the object every `ms` milliseconds.

Returns: `none`

###`.update()`
Updates the object.

Returns: `none`