
## Simulation Control

There are several ways to control the simulation procedure. 

### Simulation Length

Option `-sim_length` determines the total simulation cycle. Simulation length 
is the base method to control the simulaton. Without other setup, the 
simulation lasts as long as option `-sim_length`. 
```sh
-sim_length <double>
```

### Injected Packets

The second way is injected packets. Option `-injected_packet` determines the 
total number of packets during the simulation. Network platform counts the 
injected packets and accepted packets every cycle. If the number of injected 
packets reaches `-injected_packet`, the traffic generator stops. If all 
injected packets have been accepted, the simulation stops. 
```sh
-injected_packet <integar>
```

If the specified value is `-1`, the simulation is not controlled by injected 
packets.

### Latency and Throughput Measurement

The third way to control the simulation is latency and throughput measurement. 

By default, the simulation provides the average latency and average throughput. 
Average latency equals to the ratio of the sum of latency of accepted packets 
and the number of accepted packets. Average throughput equals to the ratio of 
the number of accepted packets and the simulation cycle. However, the average 
latency and average throughput are not very accurate because the latency of 
packets and throughput of network increases since the flits accumulate at the 
begin of simulation. The duration is called *warming-up phase*. Then, latency 
and throughput maintains stable, which can be called *stable phase*. At last, 
after all packets has been injected from the network, the latency and 
throughput decreases. The duration of last phase call be called 
*retired phase*.

The standard procedure to measure latency and throughput should pick a duration 
from the stable phase to get the accurate value. Option `-warmup_packet` 
specifies the number of packets to skip during warming-up phase. Option 
`-latency_measure_packet` specifies the number of packets marked for latency 
measurement. Option `-throughput_measure_packet` specifies the number of 
packets counted for throughput measurement. If option `-latency_measure_packet` 
is -1, the latency measure is disabled. If option `-throughput_measure_packet` 
is -1, the throughput measure is disabled.
```sh
-warmup_packet <integar> -latency_measure_packet <integar> -throughput_measure_packet <integar>
```

After the number of injected packet reaches the option `-warmup_packet`, 
standard measurement procedure for latency starts. Later injected packets are 
marked for latency measurement. The number of marked packets is determined by 
option `-latency_measure_packet`. After all marked packets have been accepted, 
the measurement procedure finishes. The network latency equals to the totally 
latency of all marked packets divides the number of marked packets. 

After the number of accepted packet reaches the option `-warmup_packet`, 
standard measurement procedure for throughput starts. The start time is 
recorded. Then, when the number of accepted packet beyonds the sum of option 
`-warmup_packet` and `-throughput_measure_packet`, the measurement procedure 
stops. The stop time is recorded as well. The difference between the recorded 
start time and stop time illustrates how long the network can accept enough 
packets specified by `-throughput_measure_packet`. The network throughput 
equals to the accepted packets during the recorded time divides the recorded 
time.

Because the Network platform updates the status of measurement every cycle. 
Thus, the number of actual marked packets may be larger than option 
`-latency_measure_packet` while the number of actual recorded packets for 
throughput measurement may also be larger than option 
`-throughput_measure_packet`.

If latency measure and throughput measure are both enabled 
(`-latency_measure_packet >= 0` and `-throughput_measure_packet >= 0`), the 
simulation is controlled by the measurement procedure. If both measurement 
procedure of latency and throughput finish, the simulation stops because the 
important results have provided. If either latency measure or throughput 
measure is enabled, the simulation does not controlled by the measurement 
procedure.

