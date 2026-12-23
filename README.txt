Centralized Simple Routing Controller w/ Simulated Topology Events

The Routing Controller and Forwarding Table Builder of cpe.java were built by Daniel Lugo-Thielen Jr. as a part of CSUS's CSC 138 (Computer Network Fundamentals) course.
ForwardingTests.java, TopologySimulator.py, and helper sections of cpe.java were provided by Professor Daryll Posnett, who gave his permission to share and publish his code alongside my own student work.

//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

What this project contains/provides:

- A topology simulator and repeatable test scenarios.
- Socket handling, message framing, parsing, and typed topology events.
- A thread-safe graph with topology-update and snapshot operations.
- A working Dijkstra solver that returns distances and predecessors.
- Route and forwarding-table data types, a publication interface, and verification support.
- Timing and event-reporting helpers.
- A routing controller and table builder that work together to: 
		construct an initial forwarding state, 
		apply topology events using the network graph's operations, 
		coordinate a graph snapshot and route computation, 
		and assemble + publish the complete forwarding result in a human-readable manner.

Router IDs stand in for destinations.
		
What this project does not contain/provide:
		
NOT a full routing protocol, just a model program that turns changing network topology into updated forwarding decisions. Does NOT implement OSPF flooding, BGP, gNMI, IP-prefix lookup, a packet 
forwarding engine, etc. 

//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

To Build & Run: (required Java 21 JDK and Python 3.10) (or newer)

# Terminal 1: from the directory containing the supplied files

java --source 21 cpe.java 8080

# Terminal 2: after READY port=8080 appears

python3 TopologySimulator.py --port 8080

#

Make sure to start a fresh engine before each simulator run. Disconnecting the simulator does not reset the topology; the running engine accepts only one initialization.

//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////

To Run the Focused Builder Tests:

# Terminal 1: from the directory containing cpe.java and ForwardingTests.java

javac --release 21 cpe.java ForwardingTests.java
java ForwardingTests

#

These tests use known solver results without starting sockets or invoking the controller. Each of the nine cases reports independently; failures do not hide later cases. The process exits nonzero 
if any case fails.

//////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////