This chapter introduces the router architecture in ESYNet.
* [Router Architecture](#Router-Architecture)
* [Router Pipeline](#Router-Pipeline)
* [Routing Algorithm](#Routing Algorithm)
* [Arbiters](#Arbiters)

# Router Architecture

# Router Pipeline

# Routing Algorithm

# Arbiters

Arbiters are implemented in the routers for virtual channel allocation and switch arbitration. There are several popular arbiters. See `Pinciple and Pratice of Interconnection Networks` for defail introduction.

ESYNet provides `EsynetArbiter` to implement an arbiter, which is declared and implemented in `esynet_arbiter.h` and `esynet_arbiter.cc`. Each instance of `EsynetArbiter` corresponding to an abiter. 

`EsynetArbiter` provides three kinds of arbiters, including random arbiter (`ARBITER_RANDOM`), Round-Robin arbiter (`ARBITER_RR`), and matrix arbiter (`ARBITER_MATRIX`). The arbitration algorithm and the size of arbiter is determined by the construction function.
```C++
EsynetArbiter( ArbiterType type, int size );
```

The arbiter makes the grant according to the request and the status of the arbiter. The status of the arbiter is stored in `EsynetArbiter` and the request is set by `setRequest` function. `setRequest` can set the request by a vector of boolean signals `reg` or set the request of the signal specified by `a`. `EsynetArbiter` gives out the index of granted signals by `grant` function.
```C++
void setRequest( const vector< bool > & req );
void setRequest( int a );
int grant();
```

| NOTE: `grant` function updates the status of the arbiter. Even with the same request, the output of two time of `grant` functions can be different. |
| --- |

In the view of one arbiter, it only recognizes the request signals. But in the view of the router, the arbiter makes decision among virtual channels or physical channel. Thus, `EsynetArbiter` provides the ability to make connection between virtual channels and the request signals.
```C++
void setInputPortMap( const EsyNetworkCfgRouter & router_cfg );
void setOutputPortMap( const EsyNetworkCfgRouter & router_cfg );
```
According to the map between virtual channels and request signals, `EsynetArbiter` can set the request from one virtual channel as well as give out the virtual channel which gets grant directly.
```C++
void setRequest( const VCType & a );
VCType grantVc();
```

## 
