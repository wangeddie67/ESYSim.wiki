## Benchmark Trace and Event Trace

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

### Output Benchmark Trace
Event queue can generate the benchmark trace for other simulation. The function 
to dump benchmark trace is only available if option `-input_trace_enable` is 
disabled. Thus, event queue can dump the benchmark trace of traffic generated 
by traffic profiles or injected by integration API.

Option `-output_trace_file_name` specifies the output benchmark file. It is not 
necessary to provide file extension name because output stream will add the 
file extension name. Event queue dumps the benchmark trace in binary format. If 
option `-output_trace_file_text_enable` appears, ESYNet generates two files 
with same file name but different file extension name. Option 
`-output_trace_buffer_size` specifies the buffer size for output stream.
```sh
-output_trace_enable -output_trace_buffer_size <integar> -output_trace_file_name <file path without extension>
```
or
```sh
-output_trace_enable -output_trace_file_text_enable -output_trace_buffer_size <integar> -output_trace_file_name <file path without extension>
```

`EsynetEventQueue` provides the pointer (`EsynetEventQueue::mp_outputtrace`) to 
output stream `EsyDataFileOStream< EsyDataItemBenchmark >`. During the 
simulation, event queue dumps the traffic by writing `ET_PACKET_INJECT` events 
to output stream. The function to create and open output stream can be found in 
construction function `EsynetEventQueue::EsynetEventQueue`; the function 
to dump traffic trace can be found in simulation function 
`EsynetEventQueue::simulator`; the function to close and delete output stream 
can be found in destruction function `EsynetEventQueue::~EsynetEventQueue`.