![](https://github.com/vorugantia/asist-env/blob/master/docs/sparky_graph_layout.png)

The graph we propose was based off of a [search & rescue map built in Minecraft](https://github.com/vorugantia/asist-env/blob/master/docs/sparky_minecraft_layout.png) (developed by another research group.) The Minecraft map was translated into a graph in the following fashion:

![](https://github.com/vorugantia/asist-env/blob/master/docs/ASIST%20Map%20Graph%20Representation.png)

## Basic definitions

* There are three types of nodes: room node (blue), portal node (orange), victim node (yellow for "critical" victims, green for "non-critical" victims)

* The numeric values of the edges connecting nodes represent the distance between nodes

* Portal nodes connect rooms to each other and also connect to the different elements of rooms (i.e. any victims in the room, or any adjacent portals that lead to other rooms.) There is a pair of portal nodes for each door in the Minecraft map - each one represents one side of the door and is connected to the elements of one room. Therefore, going from room to room looks like: 

<p align="center"> room 1 &#8594; portal 1/2 &#8594; portal 2/1 &#8594; room 2 </p>

* Objective is to triage as many victims (visit yellow/green nodes) as possible within a "time limit", (this would be a threshold determined by cost function - see reinforcement learning page.) In the Minecraft SAR scenario, players have 10 minutes to rescue all victims, and the critical victims die after 5 minutes have elapsed. We try to emulate these conditions in our graph environment.

## Code organization

The graph data structure and class functions are all located in the [`graph` folder](https://github.com/vorugantia/asist-env/tree/master/AsistEnv/asist_env/graph). We currently use the `Graph` class from `graph/__init.py`, as well as the definitions in `graph/Nodes.py`.

* Our `Graph` class inherits from the [NetworkX Graph class](https://networkx.github.io/documentation/networkx-1.9.1/_modules/networkx/classes/graph.html). It also contains methods for adding the different kinds of nodes, connecting them, adjusting their attributes, etc.

* `graph/Nodes.py` contains classes for the three kinds of nodes: `RoomNode`, `PortalNode`, `VictimNode`


TODO: where do we initialize the graph in code (environment.py), and where does the Minecraft map data come from.
