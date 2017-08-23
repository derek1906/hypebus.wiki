Abstract class that allows the object to be "observable": Updates content and trigger a callback in an interval with a given delay.

Inherits [[Entity]].

## Abstract Properties
| Name        | Type              | Description
| ----------- | ----------------- | ---------------
| id          | string            | Observable id

## Abstract Methods
Refer to [[Entity]].

### `.clearObserve()`
Clear list of observers.

Returns: `none`

### `.observe(Function fn)`
Observe the object. `fn` will be invoked when the object has been updated with the returned value from `.update` passed in the first parameter.

Returns: `none`

### `.update()`
Updates the object.

Returns: _`Promise`_ Always reject. This function should be overrode by subclasses to return a resolvable promise.