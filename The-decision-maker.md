

The code is comprised of 3 main components:
1. The environment - which simulates the actual battle, moves the pieces, declares the winner, counts the steps, etc.
2. the entity - which represents the agents physical properties (basically, its position)
3. The decision-maker - which is the "brains" of the entity - and decides on its actions at each step.

The decision maker is a module which given a state of a game, decides on the best course of action for its agent.
The state is just a class representing my position, and the enemy's position:

`class State(object):`

    `def __init__(self, my_pos: Position, enemy_pos: Position):`

        `self.my_pos = my_pos`
        `self.enemy_pos = enemy_pos`

The AgentAction is just a class containing all possible moves by the agent:

class AgentAction(IntEnum):

    TopRight = 1
    Right = 2
    BottomRight = 3
    Bottom = 4
    Stay = 5
    Top = 6
    BottomLeft = 7
    Left = 8
    TopLeft = 9


The competing teams must supply the environment with a decision maker.
It is an abstract class with 3 methods that must be implemented:

update_context(): which receives a new state from the world, the integer reward associated with that state, and a boolean variable
indicating whether this state is a terminal state.
get_action() - which receives the current state and returns the best course of action for the agent
and set_initial_state() used to initialize the decision maker with the state at the first round.



class AbsDecisionMaker(metaclass=abc.ABCMeta):


    def update_context(self, new_state: State, reward: Tuple[int, int], is_terminal):

        pass

    def get_action(self, state: State)-> AgentAction:

        pass

    def set_initial_state(self, state: State):

        pass