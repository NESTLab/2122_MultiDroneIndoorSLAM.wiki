# Overview
The goal of the robot swarm is mapping an indoor environment whilst periodically dumping the latest floor plan to the initialization point (known as data-dumping). As a team, the robots organize at a meeting point to reach consensus of the mapped environment, choose a robot to data-dump, and select the next meeting point. Upon dismissal, the robots explore in different directions to map as much area as possible before navigating to the next meeting point.

Each robot is assigned a role upon initialization. They are either an `explorer`: in charge of frontier exploration, or a `relay`: dumping data-dumping after each meeting. There are no constraints on the number of robots assigned to each role, as long as there exists at least one explorer and one relay in the swarm.

## States
At a high level, below are the following states a robot may have:

- Idle
- Travel
- Data-Dump | Relay Only
- Meet
- Explore

The job of the state machine is to define the functions for each state and manage when transitions occur between states. Each state has three functions, triggered in the following order:

1. start
2. activate
3. stop

These functions initiate state-specific logic, for example:
```
Explore.start -> look for the next frontier point
Explore.activate -> navigate to the the point
Explore.stop -> update list of frontiers
```
However, all state-specific logic may only be delegated, not implemented, within the state machine. Utilizing service requests, external nodes should handle the specific tasks required for each state function.

## Transition
The ordering of states depends on the role of the robot.

#### Explorer
`Travel, Explore, Travel, Meet`

#### Relay
`Travel, Meet, Travel, Data-Dump`



