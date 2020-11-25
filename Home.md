
# Single-Agent Combat

Welcome to the SingleAgentCombat wiki!
In this challenge you are required to supply a decision-making agent to win in a 1-on-1 combat in an urban area between
two ground vehicles.
You are given a digital-surface-map (or DSM) of an urban village.
There are two agents you (the blue agent) and the enemy (the red agent).

### Rules of the game

The rules of engagement are as follows:

1. Each agent begins a game with a random position.
2. At each step, the agent may move in one of 8 directions (top-right, right, bottom-right, bottom, stay, top, bottom-left, left, top-left)
3. At each step, the world queries each of the players for their actions, and moves them accordingly.
4. It then decides that the blue (red) agent won if two conditions are satisfied:
      (a) There is a LOS between blue and red
      (b) There exists a blue maneuver, such that if red stays put, there is no LOS
      (c) There is no red maneuver, such that if blue stays put, there is no LOS

In other words, blue wins, if it can force the red agent into a position, where he can "shoot" the red agent,
and hide behind a building, whereas the red agent is out in the open.
The game then defines a "terminal state" as a state where one agent wins, or both agents are at the same position.

5. Finally, the game provides a score to each agent.  The scoring is as follows: the victorious party receives 250 points
minus 5 * the number of moves, and the losing party receives -250 points plus the 5 * number of moves.
This, in order to maintain this as a zero-sum game.




