## Network Platform

ESYNet provides `EsynetFoundation` as the network platform. The network 
platform collects routers and NIs in the network. In the construction function 
`EsynetFoundation::EsynetFoundation`, routers and NIs are built according the 
network configuration `EsynetConfig`. Configuration can be specified by either 
options or a network configuration file.

Routers are stored in STL vector `EsynetFoundation::m_router_list` and NIs are 
stored in STL vector `EsynetFoundation::m_ni_list`. The index in the vector is 
the id of the router or the NI. If one variable presents the id of both router 
and NI, the NIs are labeled after routers. For example, for 4x4 network, 0-15 
present routers and 16-31 present NIs.

The event queue calles `EsynetFoundation` to handle events. Event queue 
provides different founds to handle different events.
- `EsynetFoundation::receiveEvgMessage` handles `EVG` events. This function 
calls the NI specified by `EsynetEvent::srcId` to inject one packet. If the 
`EVG` event does not specified packet id, this function assignes one to the new 
packets. Moreover, the packet generator only specifies the source and 
destination NI but routers forward packets according to the source and 
destination router. This function does such transform. 
- `EsynetFoundation::receiveRouterMessage` handles `ROUTER` events. This 
function calls the routers and NIs to perform pipeline operation. If the 
pipeline period specified by `ROUTER` event is 1.0, all NIs are called to 
perform pipeline. The routers with the pipeline period of 1.0 are called as 
well. Meanwhile, packet generator, statistics unit, and information propagation 
are called. If the pipeline period specified by `ROUTER` event is not 1.0, only 
the rouers with the same pipeline period as `ROUTER` event are called.
- `EsynetFoundation::receiveWireMessage` handles `WIRE` events. This function 
calls the router or NI specified by `EsynetEvent::desId` to inject the flit in 
`EsynetEvent::flit`. Meanwhile, this function calls the router or NI specified 
by `EsynetEvent::srcId` to clear the status of link. `EsynetEvent::srcId` and 
`EsynetEvent::desId` encodes the id of routers and NIs in one variable.
- `EsynetFoundation::receiveCreditMessage` handles `CREDIT` events. This 
function calls the router or NI specified by `EsynetEvent::desId` to set the 
credit specified by `EsynetFlit::flitId` of `EsynetEvent::flit`.
`EsynetEvent::srcId` and `EsynetEvent::desId` encodes the id of routers and NIs 
in one variable.
- `EsynetFoundation::generateNIReadEvent` handles `NIREAD` events. This 
function calls the NI specified by `EsynetEvent::srcId` to accept one packet.

Network platform also provides the traffic generator 
`EsynetFoundation::m_packet_generator` to generate new packets according 
traffic profiles specifed by options or the benchmark trace file. The traffic 
generator is called only once every cycle so that packets can be injected in 
the correct time. 

Network platform also provides the statistics unit 
`EsynetFoundation::m_statistic` to control latency and throughput measure 
procedure. The statistics unit counts the injected and accepted packets every 
cycle and updates the measurement status. See [](). 

Esynet emplies several hierarchy statistics unit. Each router and NI has their 
own statistics unit. Power module for each router also has statistics 
variables. When the simulation finish, the statistics unit of network platform 
collects the statistics variables from routers, NIs and power modules to get 
the statistics result for the entire network. 
`EsynetFoundation::simulationResults` collects statistics results and print 
results to standard output. 

Because Esynet does not provides global pointers of routers and NIs, which 
means one router or NI cannot access another router or NI directly. The 
information propagation between routers and NIs must be handled by network 
platform. `EsynetFoundation::informationPropagate` is used to copy variables 
from one router or NI to another router or NI. Currently, this function is 
empty. The major concern of such design lies that users should have a intuitive 
way to find out how much information are delivered between routers and NIs and 
how much hardware overhead to propagate such information.

