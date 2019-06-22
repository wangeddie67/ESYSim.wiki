ESYNet provides `EsynetRouter` to model a traditional 5-stage pipeline router.

- [Router Architecture](#Router-Architecture)
- [Routing Algorithm](#Routing-Algorithm)
- [Arbiter](#Arbiter)
- [Power Model](#Power-Model)
- [Function Flow](#Function-Flow)

# Router Architecture

## Data Path

The data path of a router can be described as input channels and output channels connected by a crossbar. Flits can be forwarded from any input ports to any output ports. The number of input ports and output ports is the same, and they are specified by option `-phy_number` or by a network configuration file. 

Input ports have several virtual channels. The number of virtual channels for one physical channel can be specified by option `-vc_number` or a network configuration file. By default, each physical channel has one virtual channel. In some content, the default configuration is called no virtual channel as well.

Input virtual channel holds an input buffer. The size of the input buffer can also be specified by option `-in_buffer_size` or a network configuration file. 

Output ports do not have virtual channels. The output port can also have a 
buffer specified by `-out_buffer_size` or a network configuration files. However, the output buffers are not used currently as the result of switching method and flow control method. Output ports also hold the status of the connecting link.

Each router has one crossbar to deliver packets between input ports and output ports. The size of the crossbar is determined by the physical channels or the total number of input virtual channels, which is selected by option. If the size of the crossbar is the same as the number of physical channels, only one virtual channel from each physical channel can occupy the crossbar. Otherwise, all virtual channels from all physical channels have the opportunity to occupy the crossbar.

## Control Path

The control path is also called pipeline in many contents. The router pipeline covers the procedure for one packet from the input buffer to one output port. `EsynetRouter` describes a traditional 5-stage pipeline router. The flit is pushed into the input buffer when the flit is received by one router. The pipeline starts when the head flit arrives at the top of the input buffer. Then, the packet goes through 5 steps, includes routing calculation (RC), virtual channel allocation (VC), switch arbitration (SA), switch traversal (ST), and link traversal (LT). After that, the packet has been sent out. Each step is seen as one stage in the pipeline. For wormhole switch method, the head flit needs to go through all 5 steps, while the body and tail flit only go through SA, SW, and LT steps.

Routing calculation (RC) calculates the forward direction of the packets, which is presented by the next-stage router and the virtual channel. One packet can require more than one direction. For example, one packet can require two different next-stage routers; or one packet can require two different virtual channels of the same next-stage router.

Virtual channel allocation (VA) assigns the packets with one virtual channel in *the next-stage router*. To clear understand VA and distinguish between VA and SA, please keep in mind that VA allocates the virtual channels in the *next-stage router*. The arbitration procedure has two steps. In the first step, the virtual channels in the next-stage router provide a grant to the packet to show which packet can be assigned. In the second step, the packet selects one grant if it receives multiple grants. If one packet only requires one forward direction by RC, the second step are not useful.

Switch arbitration (SA) selects one flit to occupy the crossbar and the output port. If the size of the crossbar is as same as the number of physical ports, SA needs two steps. The first step selects one virtual channel from all assigned virtual channel of one port. The second step selects one input ports from all port requiring the same next-stage router. If the size of the crossbar is as same as the number of all virtual channels, SA only needs one step to selects one virtual channel from the virtual channels requiring the same next-stage router.

The flit with the grant from SA delivers through the crossbar during switch traversal (ST) stage. In link traversal (LT) stage, the flit in the output port delivers to the output link.

Please see []() for the details of the implementation.

# Routing Algorithm

The routing algorithm provides the forward direction of one packet in the current router, which is a very hot topic in the field of NoC design. The routing algorithm needs the geometry information of the network, and the location of the source router, destination router as well as the current router. The routing algorithm is classified as a deterministic routing algorithm if the forward direction for the packets with the same source, destination, and current address. Moreover, to achieve better goals (e.g., congestion-aware, fault-aware), adaptive routing algorithm makes the decision not only based on the geometry and location but also based on the incoming direction, congestion status, faulty status, and even test status.

`EsynetRouter` provides the pointer to the function of routing algorithms. These functions must follow the same declaration format as a member of `EsynetRouter`.
```c++
void (EsynetRouter::*m_curr_algorithm)(long des, long src, long s_ph, long s_vc);
```
The routing algorithm determines the output port and the virtual channel in the next router based on the id of the source router, the destination router as well as the incoming direction. Because the routing algorithm function is the member function of the router module, the routing algorithm can get the id of the current router through the router module. Moreover, the routing algorithm can access the status of the current router by accessing the member variables. For example, DyXY routing algorithm uses credit value to select the direction with less congestion. 

The forward directions are stored by `EsynetRouter::addRouting`. If the routing decisions have not been registered by `EsynetRouter::addRouting`, the packet cannot be forward.

## Built-in Routing Algorithms

ESYNet provides famous and common routing algorithms for built-in topologies. The implied routing algorithm can be specified by option `-routing_alg`. Moreover, ESYNet provides the table-based routing algorithm to support deterministic routing algorithms for various topologies. 

Before explaining the principles of built-in routing algorithms, some terms are defined here.
- In the ring topology, the upward direction connects to the router with larger id, while the downward direction connects to the router with smaller id. For example, the upward direction of router 1 connects to router 2, and the downward direction connects to router 0. The upward direction of router N-1 connects to router 0, and the downward direction of router 0 connects to router N-1 if the size of the network is N.
- In the 2D or multiple-dimension topology, the upward direction and the downward direction is defined on the specified dimension. The upward and downward direction connects to the router with the larger and smaller id on the defined dimension, respectively. Take the router (1,2) in a 4x4 torus network as an example. The upward direction on dimension 0 is the router (1,3), and the downward direction on dimension 0 is the router (1,1). The upward direction on dimension 1 is the router (2,2), and the downward direction on dimension 1 is the router (0,2).
- In 2D/3D topology, dimensions are renamed by the geometry.
  - X-Axis: the first dimension;
  - Y-Axis: the second dimension;
  - Z-Axis: the third dimension.
- In 2D topology, the direction is defined by north, northwest, northeast, south, southwest, southeast, west, and east. 
  - North: keep X-Axis, and decrease Y-Axis;
  - Northwest: decrease X-Axis, and decrease Y-Axis;
  - Northeast: increase X-Axis, and decrease Y-Axis;
  - South: keep X-Axis, and increase Y-Axis;
  - Southwest: decrease X-Axis and increase Y-Axis;
  - Southeast: increase X-Axis and increase Y-Axis;
  - West: decrease X-Axis, and keep Y-Axis;
  - East: increase X-Axis, and keep Y-Axis.
- The ports connecting to the network interface are called local ports.

### Single Ring

Single ring routing algorithm (option `-routing_alg` is `SingleRing`) only uses one direction in the ring. The packets which have arrived at the destination router are forwarded to the local port, and other packets are all forward to upward direction.
Packets can be assigned to all virtual channels on the upward direction. 

See `EsynetRouter::algorithmSingleRing`.

### Double Ring

Double ring routing algorithm (option `-routing_alg` is `DoubleRing`) uses both upper direction and downward direction. Packets select direction according to the distance between the source router and the destination router in different directions. For example, a packet transmits from router 1 to router 6 in a network with 8 routers. The distance in the upward direction is  5 (1, 2, 3, 4, 5, 6) while the distance in the downward direction is 3 (1, 0, 7, 6). Therefore, the packet is forward to the downward direction. Packets can be assigned to all virtual channels.

See `EsynetRouter::algorithmDoubleRing`.

### XY 

XY routing algorithm (option `-routing_alg` is `XY`) is the most basic deterministic routing algorithm for 2D mesh topology.  Packets go along the X-Axis first until the router with the same row of the source router and same column of the destination router. Then packets turn to Y-Axis and forward until the destination router. XY is a deadlock-free routing algorithm. Packets can be assigned to all virtual channels.

See `EsynetRouter::algorithmXY`.

### TXY 

TXY routing algorithm (option `-routing_alg` is `TXY`) is very similar to XY. Packets go along the X-Axis first until the router with the same row of the source router and same column of the destination router. Then packets turn to Y-Axis and forward until the destination router. The difference between XY and TXY lies in that packets can select the direction on X- or Y-Axis with shorter distance in TXY because torus topology provides the links between the routers on both boundaries. Each row and column of torus topology is a double ring. The direction on X- or Y-Axis is selected as same as the routing algorithm for the double ring. Packets can be assigned to virtual channel 0.

See `EsynetRouter::algorithmTXY`.

### DyXY

DyXY routing algorithm (option `-routing_alg` is `DyXY`) is a dynamic congestion-aware routing algorithm. If the destination router is on the north, south, west, or east of the current router, packets forward to the destination router along X-Axis or Y-Axis. If the destination router is on the northwest, northeast, 
southwest, or southeast of the current router, packets have two possible directions, one for each dimension. Routing algorithm selects the direction with less congestion which means higher credit value. 

DyXY is not a deadlock-free routing algorithm naturally. To avoid deadlock, the north port and south port must have two virtual channels. Packets are assigned to a different virtual channel according to the relative position of the destination router and the source router. If the destination router is on the east, northeast, and southeast of the source router, packets are assigned to virtual channel 0 on the north and south direction. If the destination router is on the west, northwest, and southwest of the source router, packets are assigned to virtual channel 1 on the north and south direction. Therefore, the network has been divided into 2 subnetworks, and packets are assigned to different subnetworks. Published work [] has proved that the subnetworks can avoid deadlock.

See `EsynetRouter::algorithmDyXY`.

#### Diamension Mesh 

Diamension mesh routing algorithm (option `-routing_alg` is `DiaMesh`) is the 
extension of XY routing algorithm. Packets are move along each axis until the 
router with same index on the axis.  Packets can be assigned to all virtual 
channels.
See `EsynetRouter::algorithmDiaMesh`.

Take the packet from router 0 to router 27 in 4x4x4 mesh network as example. 
The coordinate of the source and destination router is (0,0,0) and (3,2,1) 
respectively. The first number in the turple is the index on axis 0, and so on. 
The packet starts from router (0,0,0), and move along the axis 0 to router 
(3,0,0). Then, the packet turns to axis 1, and move to router (3,2,0). At last, 
the packet turns to axis 2, and move to router (3,2,1).

#### Diamension Torus

Diamension torus routing algorithm (option `-routing_alg` is `DiaTorus`) is the 
extension of TXY routing algorithm. Similarly with diamension mesh routing 
algorithm, Packets are move along each axis until the router with same index on 
the axis. The difference lies in that axis, packets can select the direction on
axis with shorter distance because torus topology provides the links between 
the routers on both boundary.  Packets can be assigned to all virtual channels.
See `EsynetRouter::algorithmDiaTorus`.

#### Table-based

Table-based routing algorithm (option `-routing_alg` is `Table`) is used to 
define a deterministic routing algorithm for any topology. It presents the 
routing algorithm in a look-up table (`EsynetRouter::m_routing_table`), which 
is indexed by the destination router and stores the output ports and virtual 
channels. 

```C++
std::vector< std::vector< std::pair< long, esynet::EsynetVC > > >
```
The routing table has two label of index. The first index is the destination 
router. The second index is different possible forward direction based on 
source address. The first field of items in the table is the source router and 
the second field of items in the table is forward direction. If the direction 
is not related to the source router, the first field should fill with `-1`. 
Otherwise, the first field should fill with the source router. 
See `EsynetRouter::algorithmTable`.

The routing table is specified by option `-routing_table`. The routing table 
file is a text file. Each line in the text file presents one item in the 
routing table. Each line has following fields:

- The router id. Specifies the router of this item. It must be a valid router 
id.
- The destination router. It must be a valid router id.
- The source router. If the forward direction are not related to the source 
router, this field can be `-1`. Otherwise, it must be a valid router id.
- The output physical channel. 
- The input virtual channel in next router.

It must be addressed that the source address of items with the same destination 
router must cover all the source router. Therefore, there is either one item 
with source router as `-1` to specify the same forward address for all source 
routers, or there are items as same as the number of routers to specify the 
forward address for all source routers individually. 

### Arbiter

Arbiters are implemented in the routers for virtual channel allocation and 
switch arbitration. There are several popular arbiters. See "Principles and 
Practices of Interconection Networks" for defail introduction.

ESYNet provides `EsynetArbiter` to implement an arbiter. Each instance of 
`EsynetArbiter` corresponding to an abiter.

`EsynetArbiter` provides three kinds of arbiters, including random arbiter, 
Round-Robin arbiter, and matrix arbiter (ARBITER_MATRIX). The type of arbiter 
is determined by option `-arbiter`. The arbitration algorithm and the size of 
arbiter is determined by the construction function.

The arbiter makes the grant according to the request and the status of the 
arbiter. The status of the arbiter is stored in `EsynetArbiter` and the request 
is set by `EsynetArbiter::setRequest` function. `EsynetArbiter::setRequest` can 
set the request by a vector of boolean signals reg or set the request of the 
signal specified by a. `EsynetArbiter` gives out the index of granted signals 
by `EsynetArbiter::grant` function.

Grant function also updates the status of the arbiter. Even with the same 
request, the output of two time of grant functions can be different. In the 
view of one arbiter, it only recognizes the request signals. But in the view of 
the router, the arbiter makes decision among virtual channels or physical 
channel. Thus, `EsynetArbiter` provides the ability to make connection between 
virtual channels and the request signals. According to the map between virtual 
channels and request signals, `EsynetArbiter` can set the request from one 
virtual channel as well as give out the virtual channel which gets grant 
directly.

`EsynetRouter` provides four groups of arbiters. 
`EsynetRouter::m_vc_input_arbiter` and `EsynetRouter::m_vc_output_arbiter` are 
used in virtual channel allocation.
- `EsynetRouter::m_vc_input_arbiter` finds out the grant for the virtual 
channels require the same virtual channel in the neighbor router. The 
requirements are provided by routing algorithm.
- `EsynetRouter::m_vc_output_arbiter` finds out the virtual channel in the 
neighbor router which should be assigned with the virtual channel. The 
requirements are provided by the result of `EsynetRouter::m_vc_output_arbiter`. 
If a packet can be forward to multiple directions (different virtual channels 
or physical channels), it is possible that the packet gets multiple grants from 
virtual channel in the neighbor routers. Thus, it is necessary to select one 
from these grant.

`EsynetRouter::m_port_input_arbiter` and `EsynetRouter::m_port_output_arbiter` 
are used in switch arbitration.
- `EsynetRouter::m_port_input_arbiter` finds out which input virtual channel 
can be delivered through crossbar.
- `EsynetRouter::m_port_output_arbiter` finds out which physical channel can 
use link.

#### Random arbiter

Random arbiter chooses one request randomly. The choose is made by random 
generator `EsynetSRGenFlatLong`. Random arbiter does not store any status. 
Grant clears all request signals. If there is no valid request signal, grant 
return `-1`.

#### Round-Robin arbiter

Round-Robin arbiter loops all the request signals in a certain order until a 
valid request signal. For the next time, it loops from the grant signal of last 
time. In this way, all the request signals have their chance to be assigned 
highest priority. The fairness of Round-Robin arbiter is weaker than matrix 
arbiter, but it sill be reasonable acceptable. Moverover, Round-robin arbiter 
is simpler.

`EsynetArbiter` stores the last grant signal in 
`EsynetArbiter::m_state_vector`, which is a 1-D vector of boolean. The item for 
last grant signal is set by True.

Grant function loops all the request signals from the last grant signal stored 
in `EsynetArbiter::m_state_vector`. The first valid request signal is assigned 
as grant signal. If there is no valid request signal, grant return `-1`.

`EsynetArbiter` provides the ability to assign highest or lowest priority to a 
port by changing the value of D-FF. If one signal is set with highest priority, 
the loop for next arbitration starts from the special signal; if one signal is 
set with lowest priority, the loop for next arbitration starts from the next 
signal to the special signal. It is very critical that the assigned priority 
only valid for next time of arbitration because the granted request signals 
must be assigned with lowest priority after arbitration. Thus, the user-defined 
priority should be set again after each arbitration.

#### Matrix arbiter

Matrix arbiter is named after the matrix array of D-FF to store the arbiter 
register. The D-FF in row `i` and column `j` indicates that request `i` takes 
priority over request `j`. The main idea behinds the allgorithm is that the 
last granted signals should be assigned to the lowest priority while the 
priority of other request signals keep the same. The details and example of 
matrix arbiter can be found in book "Principles and Practices of Interconection 
Networks".

`EsynetArbiter` stores the status of D-FF in matrix array in 
`EsynetArbiter::m_state_matrix`, which is a 2-D matrix of boolean. 

Grant function loops all the request signals to find the grant signals meet 
following condition: no valid request signal has higher priority over the grant 
signal. In other word, if the grant signal is `a`, 
`m_state_matrix[i][a]` for valid request `i` must be all False. If no request 
signal meets such a condition, grant funcion returns `-1`.

After finding the grant signals, grant function updates D-FF. Grant function 
clears all the D-FF in the same row as the grant signals and set the D-FF in 
the same column as the grant signals. In this way, the priority of the grant 
signal drops the lowest.

`EsynetArbiter` provides the ability to assign highest or lowest priority to a 
port by changing the value of D-FF. It is very critical that the assigned 
priority only valid for next time of arbitration because the granted request 
signals must be assigned with lowest priority after arbitration. Thus, the 
user-defined priority should be set again after each arbitration.

### Switch

ESYNet supports a typical wormhole switch methods. Different from the 
store-and-forward and virtual-cut method, packets can be forward to next router 
as long as the packets arrive at the top of input buffer. One packet can be 
distributed into several routers. The key points to implement wormhole switch 
methods as follow.

- Head flit builds up a channel between the input virtual channel and the 
input virtual channel in next router. Other flits follow the channel. The 
channel is released after the tail flits have been delivered. 
- One link between routers can be shared by several virtual channels. If one 
virtual channel is blocked due to flow control, other virtual channel can 
occupy the link.

Wormhole switch methods work effectively for the topology without ring (torus 
topology can be seen as a collection of rings). Moreover, wormhole switch 
methods work for all topology if packets only have 1 flit. However, if packets 
have more than 1 flit, wormhole switch leads to deadlock in the topology with 
ring. 

ESYNet provides another switch methods which is called `Ring` for the topolgy 
with ring. The packets on the ring are switched as wormhole switch method. If 
they arrive the destination, they can be forwarded to network interface as 
wormhole switch method as well. However, the packets from network interface 
must wait until there is enough space to accept the packets on the ring. For 
eaxmple, a new packet from a network interface has 5 flits. Such a packet is 
blocked in the input buffer of physical port 0 until the input buffer in the 
next router has 5 free entries. Then, the new packet can get grant and the 
router forwards the packet into the ring. The router gets the number of free 
entires in the input buffer of neighbor router by credit, as seen 
[Flow Control](#Flow Control).

### Flow Control

ESYNet provides credit-based flow control. Credit means the free slots in the 
input buffers of neighbor routers. The credit value is hold in the output 
ports. Each virtual channel has their own credit value. 

The initialization value of credit is as same as the size of input buffer. 
When the router sends out one flit to its neighbor, credit decreases by 1 
because the delivered flit wil occupy one entry in the buffer. When the 
neighbor router moves one flit from the input port to the output port, the 
neighbor router generates one `CREDIT` event with the new credit value because 
the delivered flit will free one entry in the buffer.

Credit is used in several places in the pipeline. First, credit is used by 
congestion-awared routing algorithm, like DyXY. In DyXY, packets goes to NE, 
NW, SE and SW have two possible directions. The direction with larger credit is 
select because the direction has less congestion.

Second, during switch arbitration, credit is used to check whether there is 
enough free slot in the neighbor router to accept a new flit. If there is only
1 virtual channel in the input port in the neighbor router, flits are blocked 
if the credit is 0. If there are more than 1 virtual channels in input ports in 
the neighbor router, the flits assigned to the virtual channel with credit 
value of 0 are skipped during switch arbitration and flits assigned to other 
virtual channel can still deliver through the crossbar and the link.

Third, during virtual channel allocation, credit is used to block the packets 
from network interface if there is not enough free slots in the ring. To avoid 
deadlock, packets cannot be injected into the ring unless there is enough space 
to accept the whole packets. Only if the credit value is larger than or equal 
to the size of a new packet from network interface, the packet can get grant. 

### Power Module

`EsynetRouter` also provides a power unit based on Orion 2.0. The power unit 
accumlates the energy consumption during the simulation. At the end of 
simulation, the power consumption is calculated by diving the energy 
consumption with simulation time.

ESYNet accumulates five different events, including writing input buffer, 
reading input buffer, crossbar traversal, link traversal and arbitration. The 
power consumption is calculated by the formula `$E = \alpha C V^2$`. 
`C` and `V` is constant value related to technology and circuit architecture. 
It is not suppest to change the `C` and `V` defined in `esynet_global.h`. 
`\alpha` is calculated by compare the signal with previous time. One changed 
signal leads to a piece of power consumption, otherwise, signal consumpts no 
energy. 

