Abstract class that allows the object to be "observable": Updates content and trigger a callback in an interval with a given delay.

##Abstract Properties
| Name        | Type              | Description
| ----------- | ----------------- | ---------------
| id          | string            | Observable id

##Abstract Methods
###`.clearObserve()`
Clear list of observers.

Returns: `none`

###`.observe(Function fn, Number ms)`
Observe the the object every `ms` milliseconds.

Returns: `none`

###`.set(String key, String value)`
Set the value of `this.key` to `value`.

Returns: `none`

###`.set(Object keyValuePairs)`
For each `keyValuePair`, set the value of `this.key` to `value`.

Returns: `none`

###`.update()`
Updates the object.

Returns: `none`