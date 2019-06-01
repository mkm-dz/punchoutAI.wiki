Welcome to the punchoutAI wiki!
Hi, thanks for being interested in this project. I started this Bot for educational purposes and after investing some time on it I believe other people can benefit from it. Have fun and feel free to ask any questions.

**I will not accept any Pull Request that contains references to ROMs or ROM's save states**

# Prerequisites
* Python 3.6 (higher versions may work)
* Tensorflow (tested with 1.13.1)
* Keras (tested with 2.2.4)
* Numpy (tested with 1.16.4)
* Gym (tested with version 0.10.5)

# The emulator
The emulator side is based on an implementation made by the Gyroscope team, I modified it to:
* Create a server and a client for the emulator, the client reads the commands given by the **RunBot.py** script and the server sends the state to the same script. Details on why I followed this design are below.
* Reads from specific memory locations (health, hearths, id, action)
* Executes commands from python, **We need X amount of frames between the moment we send the commands and the moment we can read the state, this is because the movement takes around 21 frames.** So if press A we will wait 21 frames until Mac executes the punch and we will need to wait another 21 frames until Mac is back to the initial position). The emulator follows the heuristic below.
    * A game reset and resume has priority over the commands
    * Mac will finish any movement if it was already executing (new movements will not be executed yet)
    * If The opponent is starting an action and Mac is not moving: we send our status to the server (enemy is attacking)
    * If we are waiting for an opponent action to end and mac was still: we send our status to the server (enemy just finish attacking)
    * New moves from Mac are being executed (they will be finished on the next frames) and the status will be sent to the server when Mac finishes moving.

# Python Client & Server
For the python side there are two components that handle the communication with the Emulator a client and a server. I decided to go with two different pipes instead of one mostly because I was observing random delays that were affecting some measurements. The client (emulator) sends the state to the Python server and pauses the game until it receives a reply. The python server parses the state and returns to the client(emulator) a action. The client (emulator) receives the action, resumes the game and executes it.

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
**This part can mostly be improved, I'm not an AI expert and this was one of the first hands on I had with Reinforced Learning**

A basic Keras agent that uses:
* A sequential model
* Initiliazed with some values I found were recommended ones.

The idea on the agent is that it predicts only when a random number falls above a specified threshold (_self.exploration_rate_, decaying at _self.exploration_decay_ and with a minimum of _self.exploration_min_) using the _act_ function.

The keras agent understands _actions_ as a decimal where:
* The first digit represent the timing (time to wait before executing the command): 0 low (5 frames), 1 medium(11 frames), 2 high(18 frames)
* The second digit represents the button which is being pushed (0 None, 1 A, 2 B, 3 Start)
* The third digit represent the directional pad pressed (0 None, 1 Up, 2 Right, 3 Down, 4 Left)
So 214 would be:(wait 15 frames then _Left+A_) and 120 would be (wait 11 frames then _B_)
This mapping is created by the _createMapping_ method and saved as a positional array.

Whenever keras predicts it gives you this two decimal number and whenever it remembers it expects this two decimal number

# RunBot
The glue for all the parts, I saw some people using environment to keep everything together, I decided to do it in this way as it helps my mental model (keep everything separated). The basic logic is:
1. Create the environment, the agent and the server. 
1. Wait until the server is marked as ready
1. Send the reset command to the emulator (start fresh the round)
1. Resume the emulator, it will pause after 21 frames, at that point read the state (_state_ var).
1. Send this state to the keras agent to get the recommended _action_ (it will be random at first)
1. Send this action to the emulator and wait to see the results from that move
1. Use setState with the state that you got on the previous step to calculate the reward associated to moving to that state and if this is a final state
1. Make the agent remember: [the initial state, which action you made, which reward was calculated, what state that action put you into, if this is a final state]
1. Repeat from step 4 until the round is over