The routing algorithm provides the forward direction of one packet in the current router, which is a very hot topic in the field of NoC design. The routing algorithm needs the geometry information of the network, and the location of the source router, destination router as well as the current router. The routing algorithm is classified as a deterministic routing algorithm if the forward direction for the packets with the same source, destination, and current address. Moreover, to achieve better goals (e.g., congestion-aware, fault-aware), adaptive routing algorithm makes the decision not only based on the geometry and location but also based on the incoming direction, congestion status, faulty status, and even test status.

`EsynetRouter` provides the pointer to the function of routing algorithms. These functions must follow the same declaration format as a member of `EsynetRouter`.
```c++
void (EsynetRouter::*m_curr_algorithm)(long des, long src, long s_ph, long s_vc);
```
The routing algorithm determines the output port and the virtual channel in the next router based on the id of the source router, the destination router as well as the incoming direction. Because the routing algorithm function is the member function of the router module, the routing algorithm can get the id of the current router through the router module. Moreover, the routing algorithm can access the status of the current router by accessing the member variables. For example, DyXY routing algorithm uses credit value to select the direction with less congestion. 

The forward directions are stored by `EsynetRouter::addRouting`. If the routing decisions have not been registered by `EsynetRouter::addRouting`, the packet cannot be forward.

* [Built-in Routing Algorithms](#Built-in-Routing-Algorithms)
* [Table-based Routing Algorithm](#Table-based-Routing-Algorithm)
* [HOW TO](#HOW-TO)

# Built-in Routing Algorithms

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

## Single Ring

Single ring routing algorithm (option `-routing_alg` is `SingleRing`) only uses one direction in the ring. The packets which have arrived at the destination router are forwarded to the local port, and other packets are all forward to upward direction.
Packets can be assigned to all virtual channels on the upward direction. 

See `EsynetRouter::algorithmSingleRing`.

## Double Ring

Double ring routing algorithm (option `-routing_alg` is `DoubleRing`) uses both upper direction and downward direction. Packets select direction according to the distance between the source router and the destination router in different directions. For example, a packet transmits from router 1 to router 6 in a network with 8 routers. The distance in the upward direction is  5 (1, 2, 3, 4, 5, 6) while the distance in the downward direction is 3 (1, 0, 7, 6). Therefore, the packet is forward to the downward direction. Packets can be assigned to all virtual channels.

See `EsynetRouter::algorithmDoubleRing`.

## XY 

XY routing algorithm (option `-routing_alg` is `XY`) is the most basic deterministic routing algorithm for 2D mesh topology.  Packets go along the X-Axis first until the router with the same row of the source router and same column of the destination router. Then packets turn to Y-Axis and forward until the destination router. XY is a deadlock-free routing algorithm. Packets can be assigned to all virtual channels.

See `EsynetRouter::algorithmXY`.

## TXY 

TXY routing algorithm (option `-routing_alg` is `TXY`) is very similar to XY. Packets go along the X-Axis first until the router with the same row of the source router and same column of the destination router. Then packets turn to Y-Axis and forward until the destination router. The difference between XY and TXY lies in that packets can select the direction on X- or Y-Axis with shorter distance in TXY because torus topology provides the links between the routers on both boundaries. Each row and column of torus topology is a double ring. The direction on X- or Y-Axis is selected as same as the routing algorithm for the double ring. Packets can be assigned to virtual channel 0.

See `EsynetRouter::algorithmTXY`.

## DyXY

DyXY routing algorithm (option `-routing_alg` is `DyXY`) is a dynamic congestion-aware routing algorithm. If the destination router is on the north, south, west, or east of the current router, packets forward to the destination router along X-Axis or Y-Axis. If the destination router is on the northwest, northeast, 
southwest, or southeast of the current router, packets have two possible directions, one for each dimension. Routing algorithm selects the direction with less congestion which means higher credit value. 

DyXY is not a deadlock-free routing algorithm naturally. To avoid deadlock, the north port and south port must have two virtual channels. Packets are assigned to a different virtual channel according to the relative position of the destination router and the source router. If the destination router is on the east, northeast, and southeast of the source router, packets are assigned to virtual channel 0 on the north and south direction. If the destination router is on the west, northwest, and southwest of the source router, packets are assigned to virtual channel 1 on the north and south direction. Therefore, the network has been divided into 2 subnetworks, and packets are assigned to different subnetworks. Published work [] has proved that the subnetworks can avoid deadlock.

See `EsynetRouter::algorithmDyXY`.

## Dimension Mesh 

Dimension mesh routing algorithm (option `-routing_alg` is `DiaMesh`) is the extension of the XY routing algorithm. Packets are move along each axis until the router with the same index on the axis.  Packets can be assigned to all virtual channels.

Take the packet from router 0 to router 27 in 4x4x4 mesh network as an example. The coordinate of the source and destination router is (0,0,0) and (3,2,1), respectively. The first number in the tuple is the index on axis 0, and so on. The packet starts from the router (0,0,0), and move along the axis 0 to the router 
(3,0,0). Then, the packet turns to axis 1, and move to the router (3,2,0). At last, the packet turns to axis 2, and move to the router (3,2,1).

See `EsynetRouter::algorithmDiaMesh`.

## Dimension Torus

Dimension torus routing algorithm (option `-routing_alg` is `DiaTorus`) is the extension of TXY routing algorithm. Similarly to the dimension mesh routing algorithm, packets are move along each axis until the router with the same index on the axis. Packets can select the direction on axis with shorter distance because torus topology is formed by the rings on axes.  Packets can be assigned to all virtual channels.

See `EsynetRouter::algorithmDiaTorus`.

# Table-based Routing Algorithm

Table-based routing algorithm (option `-routing_alg` is `Table`) is used to define a deterministic routing algorithm for any topology.
Each router holds a look-up table to present the routing algorithm. Giving the source NI and the destination NI, a unique forward direction can be found out from the table. 

## Routing Algorithm Look-up Table

Router module provides `EsynetRouter::m_routing_table` to store the look-up table.
```C++
std::vector< std::vector< std::pair< long, esynet::EsynetVC > > >
```
The routing table has two levels of the index. The first level index is the destination NI. Thus, the number of items in the routing table must be the same as the number of NIs. In other words, each item in the routing table corresponds to one destination NI. 

Each item can consist of several forward directions for different source NIs. Thus, the second level of the index is just the index of a vector. The source NI to distinguish different forward addresses is filled in the first field of STL pair. If there is only one forward direction, the field of source NI should be filled with `-1`.

See `EsynetRouter::algorithmTable`.

## Routing Table File

The routing table file used by the table-based routing algorithm is specified by option `-routing_table`. The routing table file is a text file. Each line in the text file presents one item in the routing table. Each line has the following fields:

- The current router. Specify the current router of this line. It must be a valid router. This line is stored in the routing table of the specified router.
- The destination NI. It must be a valid NI. This field is used as the first level index of the routing table.
- The source NI. If the forward direction is not related to the source NI, this field can be `-1`. Otherwise, it must be a valid router. This field is used to distinguish the second level of the routing table.
- The output physical channel and the input virtual channel in the next router. These two fields are used to define the forward direction.

The routing table field must address the following rules. Otherwise, the simulator will fail.
- One item must be written in one line, and one line only has one item.
- The current router of all lines must cover all routers so that all routers can build their routing table.
- The destination NI of all lines with the same current router must cover all NI so that the destination NI can index the routing table.
- Either there is only one line for the same current router and the destination NI with the source NI of `-1`, or the source NI of all lines with the same current router and destination NI covers all NI. Thus, the routing table can provide the forward direction for all packets.

Here is an example of the routing table file. It is designed for a switch with 5 NIs. First column is 0 because there is only one router with id of 0. The second column covers all 5 NIs. The third column is `-1` because the forward direction does not depend on the source NI. The forth and fifth column are the output port and virtual channel.
```
0    0    -1    0    0
0    1    -1    1    0
0    2    -1    2    0
0    3    -1    3    0
0    4    -1    4    0
```

# HOW TO

## How to Add Custom Routing Algorithms


Before adding one custom routing algorithm, it is strongly suggested to review the code of the existing routing algorithms for similar topology.

Steps to add a custom routing algorithm.
- Design the routing algorithm and make up a unique name.
- Regist the routing algorithm in `EsynetRoutingAlg` in `esynet_global.h`. Add one item in the enumerate corresponding to the new routing algorithm.
- Regist the routing algorithm in `EsynetConfig`. Add the name of the routing algorithm as a valid value to option `-routing_alg` in `EsynetConfig::insertVariables` in `esynet_config.cc`. Modify the function `EsynetConfig::preDefineCheck` so that the configuration can pass check.
- Add a function for the routing algorithm in `EsynetRouter`. Add the declaration in `esynet_router_unit.h` and add the implementation in `esynet_router_unit.cc`.
- Regist the routing algorithm in `EsynetRouter`. Add one item in the switch-case structure in `EsynetRouter::EsynetRouter`. When the command line selects the added routing algorithm, the pointer to the new function can be assigned to `EsynetRouter::m_curr_algorithm`.
