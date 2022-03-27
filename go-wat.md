# Background
go-wat is a prototype to describe the basic structure of the needed components for linking models together and running them in sequence in a nested Monte-Carlo to support risk analysis for water resources related problems. The project is based on the plugin api defined by HEC-WAT, but simplified to illustrate the minimum api to support the core functionality of the HEC-WAT model logic.

# Components
The majority of the complexity of the elements that support the interaction of the plugin api.
## Model
A model defines a specific instance of some program and summarizes the necessary information to support a specific model.
* Name
* Plugin Name
* Model links
## Time Window
A time window defines a start and end time. It is used to define the LifeCycle time window and the event time windows passed to the plugins for computation.
## InputLink
An input link defines the information to describe an input boundary condition for a model. It generally describes the input necessary to have a model compute. It is defined by the following elements:
* Name
* Parameter
* Format

Where name helps distinguish the meaning of the input link. The parameter describes the parameter link input necessary, for instance flow, stage or temperature. The format defines the file format that the input is desired to be formatted in.
## OutputLink
An output link defines outputs provided by a model that other models might consume as inputs. It is defined by the following elements:
* Name
* Parameter
* Format
* LinkInfo
* Generating Plugin
* Generating Model

Where name helps distinguish the meaning of the output link. The parameter describes the output parameter, for instance flow, stage or temperature. The format defines the file format that the input is desired to be formatted in. The link info helps to define information about the link to provide more context to what the link info is. The generating model and plugin help provide context to the generation of the output.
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

