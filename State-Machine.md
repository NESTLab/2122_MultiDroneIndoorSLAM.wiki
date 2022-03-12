# Overview
The goal of the robot swarm is mapping an indoor environment whilst periodically dumping the latest floor plan to the initialization point (known as data-dumping). As a team, the robots organize at a meeting point to reach consensus of the mapped environment, choose a robot to data-dump, and select the next meeting point. Upon dismissal, the robots explore in different directions to map as much area as possible before navigating to the next meeting point.

Each robot is assigned a role upon initialization. They are either an `explorer`: in charge of frontier exploration, or a `relay`: dumping data-dumping after each meeting. There are no constraints on the number of robots assigned to each role, as long as there exists at least one explorer and one relay in the swarm.

The job of the state machine is to define the functions for each state and handle transitions between states. This relationship can be shown most easily with a graph.

![State Machine](https://user-images.githubusercontent.com/20875599/158003469-a41dc5d0-d712-4321-b6a3-4d6f15fabec7.png)






