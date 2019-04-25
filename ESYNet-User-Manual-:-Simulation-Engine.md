ESYNet utilizes event-driven simulation engine to perform cycle-accurate simulation. In this capter, we first introduce the conception of event-driven simulation. After that, we introduce how ESYNet implements the simulation engine.

# Event-driven Simulation

Event is a abstraction of simulation operation. For example, 

The core of event-driven simulation engine is an event queue. The event queue