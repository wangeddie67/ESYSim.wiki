ESYNet provides `EsynetNI` to module the network interface (NI). 

- [Architecture](#Architecture)
- [Function Flow](#Function-Flow)

# Architecture

The network interface lies between the process element and the router. It provides the end-to-end function (transmission layer function), including generating and accepting packets. 

The network interface contains two data paths, which are named the injection path and the ejection path. The injection path consists of one unlimited injection buffer to store the injected flits. When a packet is injected, the NI generates all flits for this packet and stores these flits into the injection buffer. Because the injection buffer has unlimited entry, it is not necessary to implement the buffer control logic. The credit of the connected virtual channel in router controls the write port of the injection buffer. If there is any space in the connected virtual channel (the credit channel is larger than 0), the first flit in the injection buffer can be pop out. If the packet injection rate is much larger than the network capacity, more and more packets are blocked in the injection buffers of NIs during the simulation.

The ejection path consists of one ejection buffer as well. The size of the ejection buffer is specified by option `-ni_buffer_size`. The received flits are stored in the ejection buffer at first. The time to pop out flits is determined by option `-ni_read_ready` and integration APIs. 

Option `-ni_read_ready` specifies the delay in the ejection buffer before reading out received flit. The delay simulates the time for the processing unit to response the interrupt from the NI. The interrupt of receiving a packet when NI receives the last flit. The interrupt response function needs a period of time before reading out the packet from buffer. The option specifies the duration.

At one cycle, a NI can receive at most one flit and eject at most one flit. Flits are stored in the ejection buffer. When the ejection buffer is full, no more flit can be moved from the connected router to the NI.

If option `-ni_read_ready` is 0, flits are ejected directly without through the ejection buffer. Otherwise, one NIREAD event is generated when the NI receives a flit. The response time of this NIREAD event is the sum of the current time and option `-ni_read_ready`. The destination of this NI read event is the NI to receive the flit. When the NI response a NIREAD event, the first flit in the ejection buffer is moved out.

If the packet only contains one flit, the packet is ejected when the flit is moved out from the ejection queue. If the packet contains multiple flits, the packet is ejected when the tail flit is moved out from the ejection queue. 

The latency of one packet covers from the time when the packet is injected into the NI to the time when the packet is ejected from the NI. Thus, the latency of one packet contains the time during when the packet is blocked in the injection channel and the packet is piped in the ejected channel.

# Function Flow

