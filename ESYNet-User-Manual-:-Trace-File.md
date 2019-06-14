ESYNet uses two kinds of trace files, including benchmark trace file and event trace file. The benchmark trace file records the traffic during the simulation. The event trace file is used to record the operations during the simulation.

ESYSim provides a general interface `EsyDataItemIStream` and `EsyDataItemOStream` to read and writing trace file. See []() for details.

- [Event Trace File](#Event-Trace-File)
- [Benchmark Trace File](#Benchmark-Trace-File)

# Event Trace File

The event trace file records all the operations during the simulation. VisualNoC can replay the simulation in the visualization platform and analyze the feature of the network based on the event trace file.

## Item Format

The format of the event trace file is defined in `EsyDataItemEventTrace`, which provides almost the same fields with `EsynetEvent`. One item should provide the following fields.

| Fields | Data type | Note |
| ---- | ---- | ---- |
| `EsyDataItemEventTrace::m_time` | `double` | Occupation time of theevent, in the simulation cycle. |
| `EsyDataItemEventTrace::m_type` | `char` | Type code of the event. |
| `EsyDataItemEventTrace::m_src` | `short` | Source router or NI. |
| `EsyDataItemEventTrace::m_src_pc` | `char` | Source physical channel. |
| `EsyDataItemEventTrace::m_src_vc` | `char` | Source virtual channel. |
| `EsyDataItemEventTrace::m_dst` | `short` | Destination router or NI. |
| `EsyDataItemEventTrace::m_dst_pc` | `char` | Destination physical channel. |
| `EsyDataItemEventTrace::m_dst_vc` | `char` | Destination virtual channel. |
| `EsyDataItemEventTrace::m_flit_id` | `char` | Unique id of packet. |
| `EsyDataItemEventTrace::m_flit_size` | `short` | The number of flit in the packet. |
| `EsyDataItemEventTrace::m_flit_type` | `char` | Type of flit. |
| `EsyDataItemEventTrace::m_flit_src` | `short` | Source router id of flit. |
| `EsyDataItemEventTrace::m_flit_dst` | `short` | Destination router id of flit. |
| `EsyDataItemEventTrace::m_flit_flag` | `short` | Flag of one flit. |
| `EsyDataItemEventTrace::m_start_time` | `short` |  Generation time of the packet. |

Limited by the data size, the event trace supports 32768 Routers and NIs ($2^15$), as well as 128 physical channels or virtual channels ($2^7$), which is far beyond necessary.  

## Event List

During the simulation, except the events driving the simulation (EVG, ROUTER, WIRE, CREDIT, NIREAD), simulation components generate many events to record the simulation operations. These events are injected into the event queue as well.

- ET_FLIT_RECEIVE. A router receives a flit. The source of the event is empty (-1) while the destination of the event is specified. The flit of the event is the received flit. See `EsynetRouter::receiveFlit`.
- ET_FLIT_SWITCH. A router delivers a flit from one input port specified by the source of the event to one output port specified by the destination of the event. The flit of the event is the delivered flit. See `EsynetRouter::flitOutbuffer`.
- ET_FLIT_SEND. A router sends out a flit. The source of the event is specified while the source of the event is empty (-1). The flit of the event is the sent flit. See `EsynetRouter::flitTraversal`.
- ET_PACKET_INJECT. A NI injects a packet. The source and destination of the event are filled by the source and destination NI of the packet, respectively. The flit of the event is the head flit of the packet. See `EsynetNI::injectPacket`.
- ET_PACKET_ACCEPT. A NI receives a packet. The source and destination of the event are filled by the source and destination NI of the packet, respectively. The flit of the event is the last flit of the packet. See `EsynetNI::receivePacket`.
- ET_ROUTING. Routing decision. The source and destination of the event specify the requirement from input to output ports. The flit of the event is the first flit in the input buffer. See `EsynetRouter::routingDecision`.
- ET_ROUTING_END. Clear routing decision. The source and destination of the event specify the requirement to clear. The flit of the event is the first flit in the input buffer. Before recording new routing decisions, old routing decisions from the same virtual channel must be cleared. See `EsynetRouter::routingDecision`.
- ET_ASSIGN. Virtual channel allocation grant. The source and destination of the event specify the granted requirement from input to output ports. The flit of the event is empty. See `EsynetRouter::vcArbitration`.
- ET_ASSIGN_END. Clear virtual channel allocation grant. The source and destination of the event specify the released grant from input to output ports. The flit of the event is empty. See `EsynetRouter::flitOutbuffer`.
- ET_VC_STATE. The status of one virtual channel changes. The source and destination of the event are the same, which specify the virtual channel. The field of the source NI and the destination NI in the flit is used to store the old status and new status, respectively.  See `EsynetRouter::receiveFlit`, `EsynetRouter::routingDecision`, `EsynetRouter::vcArbitration`, `EsynetRouter::swArbitration`, and `EsynetRouter::flitOutbuffer`

Event queue pops these events out from the event queue and generates event trace items by copying necessary fields from the event structure to the event trace item. Then, the generated event trace items are written to the event trace file. See [Event-Handler-Flow](https://github.com/wangeddie67/ESYSim/wiki/ESYNet-User-Manual-:-Simulation-Engine#Event-Handler-Flow) for more information.

## Output Event Trace

The event queue generates the event trace if option `-event_trace_enable` appears. Option `-event_trace_file_name` specifies the output event file. It is not necessary to provide the file extension name because the output trace stream will add the file extension name. By default, the output trace stream dumps the event trace in binary-format. If option `-event_trace_file_text_enable` appears, the output trace stream also dumps the event trace in text-format. The event trace stream generates two files with the same file name but different file extension names. Option `-event_trace_buffer_size` specifies the buffer size for the output trace stream.
```sh
-event_trace_enable -event_trace_buffer_size <integar> -event_trace_file_name <file path without extension>
```
or
```sh
-event_trace_enable -event_trace_file_text_enable -event_trace_buffer_size <integar> -event_trace_file_name <file path without extension>
```

`EsynetEventQueue` provides the pointer (`EsynetEventQueue::mp_outputtrace`) to the output trace stream `EsyDataFileOStream< EsyDataItemBenchmark >`. The function to create and open the output trace stream can be found in construction function `EsynetEventQueue::EsynetEventQueue`; the function to dump traffic trace can be found in simulation function `EsynetEventQueue::simulator`; the function to close and delete the output trace stream can be found in destruction function `EsynetEventQueue::~EsynetEventQueue`.


# Benchmark Trace File

The benchmark trace file records the injected packets in the order of injection time. The benchmark trace file can be used to rebuild the same traffic pattern for different simulation. Moreover, VisualNoC can analyze the feature of traffic based on the benchmark trace file.

The traffic generator reads a benchmark trace file and injects packets for each item. The event queue writes a benchmark trace file.

## Item Format

The format of the benchmark trace file is defined in `EsyDataItemBenchmark`. One item should provide the following fields.

| Fields | Data type | Note |
| ---- | ---- | ---- |
| `EsyDataItemBenchmark::m_time` | `double` | Packet injection time, in simulation cycle. |
| `EsyDataItemBenchmark::m_src` | `short` | Source NI id. |
| `EsyDataItemBenchmark::m_des` | `short` | Destination NI id. |
| `EsyDataItemBenchmark::m_size` | `short` | Number of flit. |

Limited by the data size, the benchmark trace supports 32768 NIs ($2^15$) which is far beyond necessary.  

## Input Benchmark Interface

The network generator can inject packets according to a benchmark trace file if option `-input_trace_enable` appears. Meanwhile, options to specify the traffic profile and the packet injection rate are disabled. 

Option `-input_trace_file_name` specifies the input benchmark file. It is not necessary to provide file extension name because output stream will add the file extension name. By default, the input trace stream parses the trace file in binary-format. If option `-input_trace_file_text_enable` appears, the input trace stream parses the trace file in text-format. Option `-input_trace_buffer_size` specifies the buffer size for the input trace stream.
```sh
-input_trace_enable -input_trace_buffer_size <integar> -input_trace_file_name <file_path_without_extension>
```
or
```sh
-input_trace_enable -input_trace_file_text_enable -input_trace_buffer_size <integar> -input_trace_file_name <file_path_without_extension>
```

`EsynetPacketGenerator` provides the pointer (`EsynetPacketGenerator::m_tracein`) to the output trace stream `EsyDataFileIStream< EsyDataItemBenchmark >`. During the simulation, the packet generator reads items from the benchmark trace file. If the injection time of the item is earlier than the current simulation cycle, the packet generator generates an EVG event for this item to inject this packet into the network. The function to create and open the input trace stream can be found in construction function `EsynetPacketGenerator::EsynetPacketGenerator`; the function to read traffic trace can be found in the function to generate packets `EsynetPacketGenerator::generatePacket`; the function to close and delete output stream can be found in destruction function `EsynetPacketGenerator::~EsynetPacketGenerator`.


## Output Benchmark Interface

The event queue generates the benchmark trace if option `-input_trace_enable` misses but option `-output_trace_enable` appears. Thus, the event queue can dump the benchmark trace of traffic generated by traffic profiles or injected by the integration APIs.

Option `-output_trace_file_name` specifies the output benchmark file. It is not necessary to provide file extension name because output stream will add the file extension name. By default, the output trace stream dumps the benchmark trace in binary-format. If option `-output_trace_file_text_enable` appears, the output trace stream also dumps the benchmark trace in text-format. The output trace stream generates two files with same file name but different file extension name. Option `-output_trace_buffer_size` specifies the buffer size for the output trace stream.
```sh
-output_trace_enable -output_trace_buffer_size <integar> -output_trace_file_name <file path without extension>
```
or
```sh
-output_trace_enable -output_trace_file_text_enable -output_trace_buffer_size <integar> -output_trace_file_name <file path without extension>
```

`EsynetEventQueue` provides the pointer (`EsynetEventQueue::mp_outputtrace`) to the output trace stream `EsyDataFileOStream< EsyDataItemBenchmark >`. During the simulation, the event queue dumps the traffic by writing ET_PACKET_INJECT events to the output trace stream. ET_PACKET_INJECT event is generated by the NI module to record the generated packets. The function to create and open the output trace stream can be found in construction function `EsynetEventQueue::EsynetEventQueue`; the function to dump traffic trace can be found in simulation function `EsynetEventQueue::simulator`; the function to close and delete output stream can be found in destruction function `EsynetEventQueue::~EsynetEventQueue`.
