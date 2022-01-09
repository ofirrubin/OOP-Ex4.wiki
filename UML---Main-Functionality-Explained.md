Main functions and classes:

### Class Hierarchy
Each game requires a [player](#Player). Each player make his own choices and sends [agents](#Agent) to each Pokemon he desires to catch.
We also need some [GUI](#Graphics) in order to view the game progress. 

# Player
## Main functionality
Each player (a.k.a Ash) starts a game by getting the game info (i.e graph start point agents and pokemons).
Through out the game we handle each Pokemon available by allocating agents to it.

For every Pokemon added we will allocate an agent to it too, update the information and move the agents.
Each agent may handle many Pokemons to ease on other agents. 

There are many parameters to consider when choosing an agent, We're considering mostly the agent speed, the distance from the Pokemon and the cost. 

In order to calculate the agent information we implemented a class to represent each [agent](#Agent) and a function to calculate the est. time for an agent move go through edge.
![Image](https://github.com/ofirrubin/OOP-Ex4/blob/master/Demo/UML/Ash.png)

## Agent

### Main functionality
Agent represented by it's primitive values (speed, pos etc.) and stats such as path and allocated Pokemons.
Each agent is set to calculate hypothetical Pokemon catch est. time and manage (update) it's path.

![Image](https://github.com/ofirrubin/OOP-Ex4/blob/master/Demo/UML/Agent.png)

# Graphics
## Main functionality

The graphics is a follow up of the last assignment, tweaked and changed to follow agents position and pokemons too.
We linked the graphics to a player so that each time the player updates the information the graph will be updated too.
The graph also linked to the game run status accordingly.
We also added drawing images, stats and a soft-stop button.
![Image](https://github.com/ofirrubin/OOP-Ex4/blob/master/Demo/UML/Graphics.png)