ESYNet provides `EsynetNI` to module the network interface (NI). 

- [Architecture](#Architecture)
- [Function Flow](#Function-Flow)

# Architecture

The network interface lies between the process element and the router. It provides the end-to-end function (transmission layer function), including generating and accepting packets. 

The network interface contains two data paths, which are named the injection path and the ejection path. The injection path consists of one unlimited injection buffer to store the injected flits. When a packet is injected, the NI generates all flits for this packet and stores these flits into the injection buffer. Because the injection buffer has unlimited entry, it is not necessary to implement the buffer control logic. The credit of the connected virtual channel in router controls the write port of the injection buffer. If there is any space in the connected virtual channel (the credit channel is larger than 0), the first flit in the injection buffer can be pop out. If the packet injection rate is much larger than the network capacity, more and more packets are blocked in the injection buffers of NIs during the simulation.

The ejection path consists of one ejection buffer as well. The size of the ejection buffer is specified by option `-ni_buffer_size`. The received flits are stored in the ejection buffer at first. The time to pop out flits is determined by option `-ni_interrupt_delay` and integration APIs. 

Option `-ni_interrupt_delay` specifies the delay in the ejection buffer before reading out received flit. The delay simulates the time for the processing unit to response the interrupt from the NI. The interrupt of receiving a packet when NI receives the last flit. The interrupt response function needs a period of time before reading out the packet from buffer. The option specifies the duration.

At one cycle, a NI can receive at most one flit and eject at most one flit. Flits are stored in the ejection buffer. When the ejection buffer is full, no more flit can be moved from the connected router to the NI.

If option `-ni_interrupt_delay` is 0, flits are ejected directly without through the ejection buffer. Otherwise, one NIREAD event is generated when the NI receives a flit. The response time of this NIREAD event is the sum of the current time and option `-ni_interrupt_delay`. The destination of this NI read event is the NI to receive the flit. When the NI response a NIREAD event, the first flit in the ejection buffer is moved out.

If the packet only contains one flit, the packet is ejected when the flit is moved out from the ejection queue. If the packet contains multiple flits, the packet is ejected when the tail flit is moved out from the ejection queue. 

The latency of one packet covers from the time when the packet is injected into the NI to the time when the packet is ejected from the NI. Thus, the latency of one packet contains the time during when the packet is blocked in the injection channel and the packet is piped in the ejected channel.

# Function Flow

This section describes the function of the NI module briefly to help users to understand and code.

## Handle EVG event

`EsynetNI::injectPacket` is the entry to handle EVG event. The function receives the head flit provided by the event structure. 
- Generate flits for the new packet. The first flit or the only flit is marked as the head flit. The last flit is marked as the tail flit.
- Generate ET_PACKET_INJECT event. The source and destination address store the NI address.
- Increase the counter of injected packets, and update the start and stop time of injection.

## Handle WIRE event

`EsynetNI::receiveFlit` is the entry to handle WIRE event (to receive flit). The function receives the delivered flit. There are two different flows whether NI interruption is enabled.

If the NI interruption is disabled (option `-ni_interrupt_delay` is 0), the received flit is accepted directly without through the ejection queue.
- Update credit to the connected port. The credit value is forced to 10 if the NI interrupt is disabled.
- If the last flit of the packet is received, generate ET_PACKET_ACCEPT event. The source and destination address store the NI address. The flit structure stores the last flit. Store the event in both the event queue and the acception list. The network platform can get accepted packets by accessing the acception list.
- If the flit reaches a wrong destination, ignore the flit. Thus, the count of injected packets and accepted packets does not match if there are packets which are delivered to the wrong destination.
- Increase the counter of accepted packets, and update the start and stop time of acception.

If the NI interruption is enabled (option `-ni_interrupt_delay` is greater than 0), the received flit is injected into the ejection queue.
- Push flit into the ejection queue.
- Update credit to the connected port. The credit value is the actual number of free entries in the ejection queue.
- If the last flit of the packet is received, raise NI interruption by generating NIREAD event. The response time of the new NIREAD event is the sum of the current time and the delay of NI interruption.

## Handle CREDIT event

`EsynetNI::receiveCredit` is the entry to handle CREDIT event. The function receives the virtual channel and the credit value. The function sets the credit value of the specified virtual channel. The credit value is used by the flow control.

## Handle ROUTER event

`EsynetNI::niSimPipeline` is the entry to handle ROUTER event.

- If the injection queue is not empty, send out the first flit in the injection queue. The topology configuration determines the destination port of the packet. The destination virtual channel is forced to 0. Flow control should also be considered. If the credit value is 0, block flit in the injection queue.

## Handle NIREAD event

`EsynetNI::receiveNiInterrupt` is the entry to handle NIREAD event. The function simulates the interrupt handler function to receive a whole function. 

- Loop the ejection queue to get a complete packet.
- Generate ET_PACKET_ACCEPT event. The source and destination address store the NI address. The flit structure stores the last flit. Store the event in both the event queue and the acception list. The network platform can get accepted packets by accessing the acception list.
- If the flit reaches a wrong destination, ignore the flit. Thus, the count of injected packets and accepted packets does not match if there are packets which are delivered to the wrong destination.
- Increase the counter of accepted packets, and update the start and stop time of acception.
- Update credit to the connected port. The credit value is the actual number of free entries in the ejection queue.

