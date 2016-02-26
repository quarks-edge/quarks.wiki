# Quarks Etiao Runtime
## Introduction
Quarks provides a runtime [_etaio_](http://quarks-edge.github.io/quarks/docs/javadoc/index.html?quarks/runtime/etiao/package-summary.html) to execute Quarks applications.
Etiao executes a data flow graph consisting of _oplets_ connected by _streams_. A _stream_ is an endless sequence of _tuples_ or data items.

Each oplet in a  data flow graph is a stream processor, with three common types:
* Source oplet : Sources (originates) streams typically creating tuples from sensors etc.
* Intermediate oplet : Processes tuples on its input(s) and submit tuples to it output(s) based upon its processing.
* Sink oplet : Sinks (terminates) a stream by processing its tuples and sending them to an external system, such as an IoT scale message hub for further analytics by back-end systems.

Here's a simple example of a pipeline of four oplets, a source, S, say reading data from a sensor. S feeds a filter F that discards tuples of no interest. F is connected to M, a map operation that maps (transforms) each input tuple from F to a different tuple that is then consumed by the sink (or termination) oplet T.

ADD AN IMAGE

_Note: Other runtimes may be contributed in the future, there is no requirement for there to be a single runtime for Quarks._
## Oplets

An [_oplet_](http://quarks-edge.github.io/quarks/docs/javadoc/index.html?quarks/oplet/Oplet.html) is a stream processor that can have 0-N input ports and 0-M output ports. Tuples on streams connected to an oplet's input port are delivered to the oplet for processing. The oplet submits tuples to its output ports which results in the tuples being present on the connected streams.

As far as the runtime is concerned an _oplet_ is generally a black box.

## Etiao

Etiao is a micro-kernel runtime with the premise that _EveryThing Is An Oplet_.

Thus the philosophy is that the runtime remains very simple, and any new functionality is implemented by new oplets and addition of new or existing oplets to the graph. So the generic oplet programming model itself is used to provide additional functionality.

The Etiao runtime performs this fundamental functionality:
* Support execution of a connected graph of oplets including start, stop and in the future pause, resume.
* Support a direct single connection between a oplet output port and another oplet's input port. Namely fan-out and fan-in is not supported by the runtime itself, but instead by oplets.
* Support submission of a tuple to an oplet's output port is processed by the connected downstream oplet as an input tuple, on the same thread. Again threading models are implemented by oplets inserted into the graph, not the runtime.
* Support unconnected input and output ports for an oplet.
* Support exception handling - probably more work needed here.

### Additional functionality

Additional functionality is added through the addition of oplets to the graph, in one of two ways.
* A higher level api may implement a single logical function by inserting one or more oplets into the graph 

### Threading model
The threading model for execution is actually driven by operators.