The facet DataFlows of the FeatureFlowFramework implements a concept to unify communication in a very flexible and performant way. It can equally be used within a component, to connect components or even remotely over different transport protocols.

DataFlow elements that can only send messages are called sources, elements that can only receive messages are called sinks. Connectors are combined DataFlow elements (sink and source) that can forward messages from one source to a sink.
In order to communicate via DataFlows, a route is defined from a source to a sink with an arbitrary amount of connectors in between. A route always starts with a source endpoint and ends with a sink endpoint.

Because every source can connect to many sinks and one sink can be connected to many sources (n:m-connectivity), mulitple routes can share some of their used elements.

`
var sender = new Sender();

var receiver1 = new Receiver();

var receiver2 = new Receiver();

var forwarder = new Forwarder();

sender.ConnectoTo(receiver1);

sender.ConnectoTo(forwarder).ConnectTo(receiver2);
`

