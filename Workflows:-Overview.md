# Workflows
The Workflows facet provides features to implement business logic by using a sequential flow of conditioned actions, state transitions and waiting points. A workflow component consists of a state machine and a data context containing the state of the workflow. 
## Core Features
* 

## The Statemachine
A workflow state machine is build from one or more **states**. In contrast to a classic finite state machine, each state consists of a number of sub-states, called **steps**. The steps of a state are always executed in sequential order. A step can either be an **action** executing specific code, a **waiting point** that interrupts execution and waits for a trigger to continue or a **transition** to another state. Additionally a state can have a **condition** that decides if it is executed or skipped, it is even possible to define an if-else-sequence with different options to be executed in a step.