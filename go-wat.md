# Background
go-wat is a prototype to describe the basic structure of the needed components for linking models together and running them in sequence in a nested Monte-Carlo to support risk analysis for water resources related problems. The project is based on the plugin api defined by HEC-WAT, but simplified to illustrate the minimum api to support the core functionality of the HEC-WAT model logic.

# Components
The majority of the complexity of the elements that support the interaction of the plugin api.

## Plugin API
The plugin api in this project has been simplified as far as reasonably practicable. There are three interfaces that can be implemented, they are designed to possibly be implemented in concert.
### Computable
This is the primary necessary implementation for amy plugin included in the program order to define how an event is computed. The computable interface defines the following interfaces:
* Name
* Compute
* InputLinks
* OutputLinks
### Event generator
The event generator is necessary for the Stochastic Simulation configuration and it defines the interfaces necessary to generate the event time windows across a lifecycle. 
* GenerateEvents

