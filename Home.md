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


# Gym Environment

# Keras Agent

# RunBot
