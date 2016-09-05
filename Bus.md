Inherits `Observable`. Describes a bus.

| Property    | Type              | Description
| ----------- | ----------------- | ---------------
| id          | string            | Bus id
| headsign    | string            | Bus description. Usually the text on a bus headsign.
| location    | `LocationLiteral` | Lasted updated location for a bus.
| origin      | `Stop`            | The origin stop for a bus on a route.
| destination | `Stop`            | The destination stop for a bus on a route.

| Method                             | Returns  | Description
| ---------------------------------- | -------- | ---------------
| `.clearObserve()`                  | none     | Clear list of observers.
| `.observe(Function fn, Number ms)` | none     | Observe the the object every `ms` milliseconds.
| `.set(String key, String value)`   | none     | Set the value of `this.key` to `value`.
| `.set(Object keyValuePairs)`       | none     | For each `keyValuePair`, set the value of `this.key` to `value`.
| `.update()`                        | none     | Updates the object.