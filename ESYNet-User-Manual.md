# Content

* [Overview](#Overview)
* [Command Line](https://github.com/wangeddie67/ESYSim/wiki/ESYNet-User-Manual-:-Command-Line)
* [Simulation Engine](https://github.com/wangeddie67/ESYSim/wiki/ESYNet-User-Manual-:-Simulation-Engine)
* [Network Generator](https://github.com/wangeddie67/ESYSim/wiki/ESYNet-User-Manual-:-Network-Generator)
* [Simulation Control](https://github.com/wangeddie67/ESYSim/wiki/ESYNet-User-Manual-:-Simulation-Control)
* [Traffic Generator](https://github.com/wangeddie67/ESYSim/wiki/ESYNet-User-Manual-:-Traffic-Generator)
* [Network Platform](https://github.com/wangeddie67/ESYSim/wiki/ESYNet-User-Manual-:-Network-Platform)
* [Router Module](https://github.com/wangeddie67/ESYSim/wiki/ESYNet-User-Manual-:-Router-Module)
* [Network Interface Module](https://github.com/wangeddie67/ESYSim/wiki/ESYNet-User-Manual-:-Network-Interface-Module)
* [Benchmark and Event Trace](https://github.com/wangeddie67/ESYSim/wiki/ESYNet-User-Manual-:-Event-Trace)
* Integration Interface
* Fault Injection and Build-in Self-Test

# Overview

ESYNet is a cycle-accuracy network-on-chip simulator. It is integrated into ESYSim as the interconnection architecture. Branch `esynet` provides the basic version of ESYNet. 

ESYNet provides many options so that ESYNet can be used to simulate a wide of situations. Moreover, ESYNet provides the flexibility to be modified for irregular or custom situations.

- **Topology**. ESYNet supports regular topologies, including switch, ring, 2D-mesh/torus and diamension mesh/torus. The network can be defined by options. ESYNet can also accept irregular topologies defined by network configuration 
file. The irregular topology can be drawn in VisualNoC.

- **Routing algorithm**. ESYNet provides built-in routing algorithms for different topologies. Moreover, ESYNet provides table-based routing algorithm so that user can implement custom deterministic routing algorithm without 
modify the simulator. At last, ESYNet provides the ability to add new routing algorithm within the simulator, which is useful for dynamic routing algorithm.

- **Switch Methods**. ESYNet provides wormhole switch for all topologies. Flits can be delivered only if there is any free slot in the neighbor. To avoid deadlock, ESYNet also provides virtual-cut switch for ring topology only. Packets cannot be injected into the ring unless there is enough continuous free slots.

- **Flow control**. ESYNet support credit-based flow control methods. A router know the number of free slots in the input buffers of its neighbors.

- **Arbiter**. ESYNet implements three different arbiters, which are random arbiter, round-robin arbiter and matrix arbiter.

- **Event trace**. ESYNet can record the simulation procedure into a event trace file, which can be used by VisualNoC to replay the simulation. Also, ESYNet support on-line simulation replay.

### Install and Compile

Download the code from github. There are two ways to get the environment. First way is to download full ESYSim project.

```shell
git clone https://github.com/wangeddie67/ESYSim.git
```

The other way is to download the `esynet` branch only.

```shell
git clone -b esynet https://github.com/wangeddie67/ESYSim.git
```

After downloading, enter `esynet` folder and run Makefile.

```shell
cd ESYSim/esynet
make
```

After compiling, the execuate file `esynet` can be found in the folder `esynet/bin`. Run `esynet` directly to verfiy installation.

```shell
cd ESYSim/esynet/bin
./esynet
```

Doxygen is necessary to generate the implement document. Run following command in the direction of `ESYSim`.

```shell
mkdir -p docs
doxygen doxygen_esynet
```
Generated document can be found in `docs/esynet`. Open `docs/esynet/html/index.html` to view the document in web viewer.