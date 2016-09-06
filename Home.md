> Beware! Work in progress.

Hypebus allows developers to add other adapters for different APIs other than using the default CUMTD API. This documentation aims to describe the standard interfaces that will be used in the [[Transit]] service.

##Adapter
An adapter is an Angular service that implements [[TransitAdapterInterface]]. All data retrievals within the app with be through [[Transit]], which will then invoke certain [[TransitAdapterInterface]] methods from the adapter.

##Basic workflow
[[https://github.com/derek1906/hypebus/blob/master/workflow.svg|alt=Workflow]]