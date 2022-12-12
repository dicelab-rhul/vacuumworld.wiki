# The **VacuumWorld** Abstraction

<p align="justify">
<b>VacuumWorld</b> is a simulator for a specific grid environment. In this environment cleaning agents move around, clean up dirt and communicate with each other. The environment is a grid of <code>n x m</code> discrete locations, where <code>n, m >= 1</code>. For simplicity, in this course we will be looking at worlds where <code>n = m</code>, and <code>3 <= n <= 13 </code>. The parameter <code>n</code> is referred to as the grid size. Each location is characterised by its coordinates, which consist of a pair of integers <code>(x, y)</code> with the origin <code>(0, 0)</code> at the top-left corner. Think of the  <code>x</code> coordinate as an identifier for columns and the <code>y</code> coordinate as an identifier for rows. Each grid location may contain an agent, a dirt or both. An example grid is given below:
</p>

<div align="center">
[[images/grid.png]]
</div>

## Dirt
<p align="justify">
A dirt is a passive object that is characterised by its colour - green or orange. Dirts can be cleaned (removed from the grid) by cleaning agents and created (placed in the grid) by user agents.
</p>

<div align="center">
<img src=https://github.com/dicelab-rhul/vacuumworld/blob/main/vacuumworld/res/locations/dirt/green_dirt.png>
<img src=https://github.com/dicelab-rhul/vacuumworld/blob/main/vacuumworld/res/locations/dirt/orange_dirt.png>
</div>

## Actors

### Cleaning Agents
<p align="justify">
Autonomous actors that are capable of performing <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Actions">actions</a> within the environment. An agent is characterised by its colour - white, green or orange. It is the job of agents to clean the grid of any dirt that may be present. Orange agents are able to clean only orange dirt, green agents, only green dirt, and white agents, both orange and green dirt. An agent can perform one physical action (e.g. move) and one communicative action (speak) per cycle.
</p>
<div align="center">
<img src=https://github.com/dicelab-rhul/vacuumworld/blob/main/vacuumworld/res/locations/agent/green.png>
<img src=https://github.com/dicelab-rhul/vacuumworld/blob/main/vacuumworld/res/locations/agent/orange.png>
<img src=https://github.com/dicelab-rhul/vacuumworld/blob/main/vacuumworld/res/locations/agent/white.png>
</div>

### Users
<p align="justify">
Autonomous actors that move around the grid and instead of cleaning, make the grid dirty. A user may drop orange or green dirt on its current location.
</p>
<div align="center">
<img src=https://github.com/dicelab-rhul/vacuumworld/blob/main/vacuumworld/res/locations/agent/user.png>
</div>

<p align="justify">
Both cleaning and user agents autonomy arises from a decision making procedure that will be discussed in more detail <a href="https://github.com/dicelab-rhul/vacuumworld/wiki/Cycle">here</a>.
</p>