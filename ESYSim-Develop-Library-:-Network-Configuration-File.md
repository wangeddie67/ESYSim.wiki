The network configuration is described by the network configuration file. This file is accepted by ESYNet and VisualNoC. Moreover, it is part of the System-on-Chip configuration file. The parameters are organized in XML format. The file extension must be `.netcfg`.

Several methods can generate and modify the network configuration file. 
- The network configuration file can be created and modified as a text file.
- ESYNet can generate a network configuration file for a regular network structure. The routers are homogeneous in regular network structures. 
- A seperate tool, netcfgeditor, is provided to create and modify the network configuration file for regular or irregular network structure.
- VisualNoC provides graphic interface to create regular and irregular network structure intuitively.

# Network Configuration File

The network configuration file has file extension of `.netcfg`. The parameters are organized in XML format.

## File Head

The file head and top level tag are as follow:

```XML
<?xml version="1.0" encoding="UTF-8" ?>
<networkcfg>
    Network configuration parameters.
</networkcfg>
```

## Network Configuration Parameters

Paramters to define network configuration are as follow:

```XML
<networkcfg>
    <topology>2</topology>
    <size size="2">
        <data index="0">4</data>
        <data index="1">4</data>
    </size>
    <template_router_cfg>
        Router configuration paramters.
    </template_router_cfg>
    <template_ni_cfg>
        NI configuration parameters.
    </template_ni_cfg>
    <router_cfg size="16">
        <data index="0">
            Router configuration paramters of router 0.
        </data>
        <data index="1">
            Router configuration paramters of router 1.
        </data>
        ...
    </router_cfg>
    <ni_cfg size="16">
        <data index="0">
            NI configuration parameters of NI 0.
        </data>
        <data index="1">
            NI configuration parameters of NI 1.
        </data>
        ...
    </ni_cfg >
</networkcfg>
```

- `topology`: Specify the network topology by integar value. The map between integar value and topology is as follow.

| Value | Enumerate | Topology | Diamension |
| ---- | ---- | ---- | ---- |
| `0` | `NT_SWITCH` | Single switch | 0 |
| `1` | `NT_RING` | Double ring | 1 |
| `2` | `NT_MESH_2D` | 2D Mesh | 2 |
| `3` | `NT_TORUS_2D` | 2D Torus | 2 |
| `4` | `NT_MESH_DIA` | Diamensional Mesh | >=1 |
| `5` | `NT_TORUS_DIA` | Diamensional Torus | >=1 |
| `6` | `NT_IRREGULAR` | Irregular topology | 1 |

- `size`:
- `template_router_cfg`:
- `template_ni_cfg`:
- `router_cfg`:
- `ni_cfg`:

## Parameters


