ESYNet utilizes event-driven simulation engine to perform cycle-accurate simulation. In this capter, we first introduce the conception of event-driven simulation. After that, we introduce how ESYNet implements the simulation engine.

# Event-driven Simulation

Event-driven simulator consists of simulaton engine and simulation components. Simulation engine 

Event is a abstraction of simulation operation. During the simulation, simulator responses to a set of events. These events trigger the simulation components to do the operations to update the status and generate new events. For example, when a simulation component `A` gets a event `E1`, `A` calls function `A::eventHandler()` with `E` as input arguments to response the event. Function `eventHandler()` do the operations and update the status of `A`. This function also generates a event event `E2` to trigger next step of simulation.

The core of event-driven simulation engine is an event queue. The event queue