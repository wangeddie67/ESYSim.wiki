The network configuration is described by the network configuration file. This file is accepted by ESYNet and VisualNoC. Moreover, it is part of the System-on-Chip configuration file. The parameters are organized in XML format. The file extension must be `.netcfg`.

Several methods can generate and modify the network configuration file. 
- The network configuration file can be created and modified as a text file.
- ESYNet can generate a network configuration file for a regular network structure. The routers are homogeneous in regular network structures. 
- A seperate tool, netcfgeditor, is provided to create and modify the network configuration file for regular or irregular network structure.
- VisualNoC provides graphic interface to create regular and irregular network structure intuitively.

# Network Configuration File

The network configuration file has file extension of `.netcfg`. The parameters are organized in XML format.

## File Head

The XML head should specify the `version` and `encoding` as follow:

```XML
<?xml version="1.0" encoding="UTF-8" ?>
```

## Network Configuration Parameters

The top level defines network configuration parameters.

```XML
<networkcfg>
    <topology>2</topology>
    <size size="2">
        <data index="0">4</data>
        <data index="1">4</data>
    </size>
    <template_router_cfg>
        ...
    </template_router_cfg>
    <template_ni_cfg>
        ...
    </template_ni_cfg>
    <router_cfg size="16">
        <data index="0">
            ...
        </data>
        <data index="1">
            ...
        </data>
        ...
    </router_cfg>
    <ni_cfg size="16">
        <data index="0">
            ...
        </data>
        <data index="1">
            ...
        </data>
        ...
    </ni_cfg >
</networkcfg>
```



## Parameters


