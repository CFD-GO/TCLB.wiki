Geometry in CLB is defined by settings node types (flags) on nodes of the mesh.

### Node Types
Node type consists of several properties, these properties are organized in groups. Each node can have only one property from each group. For example a node can have type Wall from BOUNDARY group and Adiabatic from ADDITIONALS, but cannot have two types from the BOUNDARY group.

#### Programming
Node types are realized as bitwise combined flags in a variable NodeType. Simple way of dispatching on a specific group in [[Dynamics.c|Model description#Dynamics.c]]:
```c
    switch (NodeType & NODE_BOUNDARY) {
        case NODE_Solid:
        case NODE_Wall:
                BounceBack();
                break;
        case NODE_EVelocity:
                EVelocity();
                break;
        case NODE_WPressure:
                WPressure();
                break;
        case NODE_WVelocity:
                WVelocity();
                break;
        case NODE_EPressure:
                EPressure();
                break;
    }
```