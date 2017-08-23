> Beware! Work in progress.

Hypebus allows developers to add other adapters for different APIs other than using the default CUMTD API. This documentation aims to describe the standard interfaces that will be used in the [[Transit]] service.

## Adapter
An adapter is an Angular service that implements [[TransitAdapterInterface]]. All data retrievals within the app will be done through [[Transit]], which will then invoke certain [[TransitAdapterInterface]] methods from the adapter.

## Basic workflow
![Workflow](https://rawgit.com/derek1906/hypebus/master/workflow.svg)

## Note on Promises
Angular Promises are used in the majority of the code. To avoid issues, use [Angular's `$q`](https://code.angularjs.org/1.5.0/docs/api/ng/service/$q) instead of [ES6+ Promises](http://www.ecma-international.org/ecma-262/6.0/#sec-promise-objects) or any other then-able objects.