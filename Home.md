Welcome to the punchoutAI wiki!

# The emulator

# Python Client & Server
For the python side there are two components that handle the communication with the Emulator a client and a server. I decided to go with two different pipes instead of one mostly because I was observing random delays that were affecting some measurements. The client sends commands to the emulator (next Mac move) and the server receives the information from the emulator(data before/after each move)

## Client
The client object most important feature is the _template_ variable. This JSON object represents:
* p1: The P1 controller input
* p2: The P2 controller input (not used can be removed)
* type: The type of command being sent: "buttons" (tell the emulator to execute the P1 input),"resume" (tells the emulator to continue execution if paused), "reset", (tells the emulator to reset it state and load the save state)
* savegamepath: Specifies a path to a save state on the game, this state should be just before the referee signals the start of the fight.

The remaining code is just a websocket implementation

## Server
The server listens to emulator states. When a command is received it puts the parsed state in a public variable that is listened by the runBot (and used as a semaphore for a pretty basic thread sync implementation)

# Gym Environment
A _gym_ environment that creates the context for the agent:
* init: Initializes the observation space with the following observations that represent the games memory state: id of opponent, action the opponent is executing, remaining time on the round, boolean is the round over?, number of hearts, result (in case round is over is true), ability to throw punches (Mac is not stunned)

* step: is used to calculate  the casted state, the reward that you will get **for moving INTO the casted state** and if that state is a final state (done)
* reset: resets the environment variables to the initial values
* seed: NOT USED
* render: NOT USED
* setState: set the received object as the current environment state
* computeState: receives a state and calculates if this state will put in a final state (done) it also casts the state to a state that Keras can understand
* computeReward: calculates the reward on the current state, the environment holds some variables to calculate the context in the fight:
  *  The score will increase if mac hits his enemy, mac failed a punch if the number of hearts is less than the previous number
  *  if the number of hearts is a fixed value (-1000) it means is the round start
* computeDone: returs true if the round is over

# Keras Agent

# RunBot
The glue for all the parts, I saw some people using environment to keep everything together, I decided to do it in this way as it helps my mental model (keep everything separated). The basic logic is:
1. Create the environment, the agent and the server. 
1. Wait until the server is marked as ready
1. Send the reset command to the emulator (start fresh the round)
1. Resume the emulator, it will pause after 5 frames, at that point read the state (_state_ var).
1. Send this state to the keras agent to get the recommended _action_ (it will be random at first)
1. Send this action to the emulator and wait to see the results from that move
1. Use setState with the state that you got on the previous step to calculate the reward associated to moving to that state and if this is a final state
1. Make the agent remember: [the initial state, which action you made, which reward was calculated, what state that action put you into, if this is a final state]
1. Repeat from step 4 until the round is over