A literal representation of a [[StopsSet]]. A **StopsSetLiteral** is an array in which all elements are [[StopLiterals|StopLiteral]].

##Example
```
var stops_set_lit = [{
    id: "foo:bar:1",
    rootId: "foo",
    name: "Stop name",
    fullname: "Stop fullname",
    location: { lat: 0, lng: 0 },
    substops: []
}, {
    id: "foo:bar:2",
    rootId: "foo",
    name: "Stop name",
    fullname: "Stop fullname",
    location: { lat: 0, lng: 0 },
    substops: []
}];
```