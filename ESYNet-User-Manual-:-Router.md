This chapter introduces the router architecture in ESYNet.
* [Router Architecture](#Router-Architecture)
* [Router Pipeline](#Router-Pipeline)
* [Routing Algorithm](#Routing-Algorithm)
* [Arbiters](#Arbiters)

# Router Architecture

ESYSim implies tranditional and flexible router architecture. The features include:

ESYSim implies traditional 5-stage pipeline: routing calculation (RC), virtual channel allocation (VA), switch arbitration (SA), flit traversal (FT) and link traverasl (LT).                                                                                                                                                                                 

## How to modify the pipeline

The pipeline is defined in `EsynetRouter::routerSimPipeline`. This function calls the function for each stage. By default, the functions are called in the reversal order, LT/FT/SA/VA/RC. Thus, it needs 5 cycles for the head flit of one packet to pass through the router. 

This is a basic skill to simulate pipeline. The hardware of each stage can be described as below: Combination logics with inputs from one group of registers and store the outputs of the combination logics to another groups of registers. In software module, hardware registers are replaced by variables and combination logics are replaced by functions. However, variables do not have the function to seperate inputs and outputs as real registers. The outputs of real registers do not change until clock edges but the variables are changed immediately. The later stage is simualted earilar so that the later stage can operate based on the result from previous cycle because the variables has not change. Meanwhile, function can store the output to the variables directly because the later stage has finished.

If user wants to modify the pipeline by merging several stages together, user can adjust the pipeline by reordering the functions. For example, for the simple one-stage router, RC/VA/SA/FT are merged into one stage. To build one-stage router, LT is called first, then RC/VA/SA/FT are called in the orignial order so that flit can pass through these four stages in one cycle.

# Routing Algorithm

All routing algorithm functions should be member of `EsynetRouter` and follow the same definition
```C++

```

# Arbiters

Arbiters are implemented in the routers for virtual channel allocation and switch arbitration. There are several popular arbiters. See *"Principles and Practices of Interconection Networks"* for defail introduction.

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

## Random arbiter

Random arbiter chooses one request randomly. The choose is made by random generator `EsynetSRGenFlatLong`. Random arbiter does not store any status. `grant` clears all request signals.

If there is no valid request signal, `grant` return `-1`.

## Round-Robin arbiter

Round-Robin arbiter loops all the request signals in a certain order until a valid request signal. For the next time, it loops from the grant signal for last time. In this way, all the request signals have their chance to be assigned highest priority. The fairness of Round-Robin arbiter is weaker than matrix arbiter, but it sill be reasonable acceptable. Moverover, Round-robin arbiter is simpler.

`EsynetArbiter` needs to store the last grant signal in `m_state_vector`. `m_state_vector` is a 1-d vector of boolean for Round-Robin arbiter. The item for last grant signal is set by `True`. 

`grant` function loops all the request signals from the last grant signal stored in `m_state_vector`. The first valid request signal is assigned as grant signal. If there is no valid request signal, `grant` return `-1`. 

`EsynetArbiter` provides following functions to assign highest or lowest priority to a port by changing the value of D-FF. It is very critical that the assigned priority only valid for next arbitration because the next signal to the granted request signals must be assigned with highest priority. Thus, the user-defined priority should be set again after each arbitration.
```C++
void setHighestPriority( int port );
void setHighestPriority( const VCType & port );
void setLowestPriority( int port );
void setLowestPriority( const VCType & port );
```
If one signal is set with highest priority, the loop for next arbitration starts from the special signal; if one signal is set with lowest priority, the loop for next arbitration starts from the next signal to the special signal.

## Matrix arbiter

Matrix arbiter is named after the matrix array of D-FF to store the arbiter register. The D-FF in row `i` and column `j` indicates that request `i` takes priority over request `j`. The main idea behinds the allgorithm is that the last granted signals should be assigned to the lowest priority while the priority of other request signals keep the same. The details and example of matrix arbiter can be found in *"Principles and Practices of Interconection Networks"*. 

`EsynetArbiter` needs to store the D-FF in matrix array in `m_state_vector`. `m_state_vector` is a 2-d vector of boolean for Matrix arbiter. `m_state_matrix[i][j]` indicates the D-FF in row `i` and column `j`. 

`grant` function loops all the request signals to find the grant signals meet following condition: no valid request signal has higher priority over the grant signal. In other word, if the grant signal is `a`, `m_state_matrix[i][a]` for valid request `i` must be all `False`. If no request signal meets such a condition, `grant` funcion returns -1.

After found the grant signals, `grant` function updates D-FF. `grant` function clear all the D-FF in the same row as the grant signals and set the D-FF in the same column as the grant signals. In this way, the priority of the grant signal drops the lowest. 

`EsynetArbiter` provides following functions to assign highest or lowest priority to a port by changing the value of D-FF. It is very critical that the assigned priority only valid for next arbitration because after arbitration, the granted request signals must be assigned with lowest priority. Thus, the user-defined priority should be set again after each arbitration.
```C++
void setHighestPriority( int port );
void setHighestPriority( const VCType & port );
void setLowestPriority( int port );
void setLowestPriority( const VCType & port );
```

## How to added one new kind of arbiter

It is suggest to follow such flow to add one new kind of arbiter:
* Add one code in `EsynetArbiter::ArbiterType` for the new kind of arbiter.
* Design a way to store the arbiter status. Add code in construction function to create the status registers.
* (Options) Add functions to change the status registers. For example, priority adjust functions for matrix arbiters.
* Most important, add code in `grant` function to make the decision and update the status register.

# Power model

ESYNet integrates Orion 2.0 to calculate the power of routers. The source code of Orion is provided in folder `orion_power_beta_mar2003`. The power model is also event-driven. When special events occur, power model records the event once and accumlate the energy consumption. For example, when the router receives one flit, the power model accumlates the energy consumption by writting buffer. When the flit request output port, the power model accumlates the energy comsumption to arbitrate once.

`EsynetRouterPower` provides the interface to Orion 2.0 power model and also store the energy consumption of the router. 