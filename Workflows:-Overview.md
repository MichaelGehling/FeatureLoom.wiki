# Workflows
The Workflows facet provides features to implement business logic by using a sequential flow of conditioned actions, state transitions and waiting points. A workflow component consists of a **state machine** and a **context** containing all the data of the workflow. 

A workflow state machine is build from one or more **states**. In contrast to a classic finite state machine, each state consists of a number of sub-states, called **steps**. The steps of a state are always executed in sequential order. A step can either be an **action** executing specific code, a **waiting point** that interrupts execution and waits for a trigger to continue or a **transition** to another state. Additionally a state can have a **condition** that decides if it is executed or skipped, it is even possible to define an if-else-sequence with different options to be executed in one step.

The Statemachine is defined as a class derived from the class `StateMachine<T>` where T is the context class that must implement the interface IStatemachineContext. In case of a workflow the context is the respective Workflow class itself, which must be derived from the class `Workflow<T>` where T must be a Statemachine, so both classes, the concrete workflow-class and the concrete statemachine-class, reference each other as their generic type. Additionally, the statemachine-class should be defined inside the workflow-class to gain access to the private members of the workflow aka the context.

That might sound quite confusing, but an example will make it clear:

```csharp
public class MyWorkflow : Workflow<MyWorkflow.MyStateMachine>
{
    // Put here all the data of the workflow as members

    public class MyStateMachine : StateMachine<MyWorkflow>
    {
        protected override void Init()
        {
            // Define and initialize the statemachine here!
        }
    }
}
```