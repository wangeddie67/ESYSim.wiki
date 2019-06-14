ESYNet uses two kinds of trace files, including benchmark trace file and event trace file. The benchmark trace file records the traffic during the simulation. The event trace file is used to record the operations during the simulation.

ESYSim provides a general interface `EsyDataItemIStream` and `EsyDataItemOStream` to read and writing trace file. See []() for details.

- [Event Trace File](#Event-Trace-File)
- [Benchmark Trace File](#Benchmark-Trace-File)

# Event Trace File

The event trace file records the injected packets in the order of injection time. The network generator reads a benchmark trace file and injects packets for each item. The event queue writes a benchmark trace file.

### Output Event Trace

Event queeu can generate the event trace to record all flit movement and status 
updated during simulation. The event queue does not only contains the events 
which drive the simulation (`EVG`, `ROUTER`, `NIREAD`, `WIRE`, and `CREDIT`), 
but also other events to replay the simulation. The function to dump event 
trace is only available if option `-event_trace_enable` is enabled. 

Option `-event_trace_file_name` specifies the output event file. It is not 
necessary to provide file extension name because output stream will add the 
file extension name. Event queue dumps the event trace in binary format. If 
option `-event_trace_file_text_enable` appears, ESYNet generates two files 
with same file name but different file extension name. Option 
`-event_trace_buffer_size` specifies the buffer size for output stream.
```sh
-event_trace_enable -event_trace_buffer_size <integar> -event_trace_file_name <file path without extension>
```
or
```sh
-event_trace_enable -event_trace_file_text_enable -event_trace_buffer_size <integar> -event_trace_file_name <file path without extension>
```

`EsynetEventQueue` provides the pointer (`EsynetEventQueue::mp_outputtrace`) to 
output stream `EsyDataFileOStream< EsyDataItemBenchmark >`. During the 
simulation, event queue dumps the traffic by writing `ET_PACKET_INJECT` events 
to output stream. The function to create and open output stream can be found in 
construction function `EsynetEventQueue::EsynetEventQueue`; the function 
to dump traffic trace can be found in simulation function 
`EsynetEventQueue::simulator`; the function to close and delete output stream 
can be found in destruction function `EsynetEventQueue::~EsynetEventQueue`.


# Benchmark Trace File

The benchmark trace file records the injected packets in the order of injection time. The benchmark trace file can be used to rebuild the same traffic pattern for different simulation. Moreover, VisualNoC can analyze the feature of traffic based on the benchmark trace file.

The network generator reads a benchmark trace file and injects packets for each item. The event queue writes a benchmark trace file.

## Item Format

The format of the benchmark trace file is defined in `EsyDataItemBenchmark`. One item should provide the following fields.

| Fields | Data type | Note |
| ---- | ---- | ---- |
| `EsyDataItemBenchmark::m_time` | `double` | Packet injection time, in simulation cycle. |
| `EsyDataItemBenchmark::m_src` | `short` | Source NI id. |
| `EsyDataItemBenchmark::m_des` | `short` | Destination NI id. |
| `EsyDataItemBenchmark::m_size` | `short` | Number of flit. |

Limited by the data size, the benchmark file only supports 128 NIs. This limitation may be improved in the next version.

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

`EsynetEventQueue` provides the pointer (`EsynetEventQueue::mp_outputtrace`) to the output trace stream `EsyDataFileOStream< EsyDataItemBenchmark >`. During the simulation, the event queue dumps the traffic by writing `ET_PACKET_INJECT` events to the output trace stream. The function to create and open output stream can be found in construction function `EsynetEventQueue::EsynetEventQueue`; the function to dump traffic trace can be found in simulation function `EsynetEventQueue::simulator`; the function to close and delete output stream can be found in destruction function `EsynetEventQueue::~EsynetEventQueue`.
