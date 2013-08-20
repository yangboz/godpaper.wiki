Version 0.00, last updated June 11, 2013.
by Knight Zhou(Yangbo).

This work is licensed under the Creative Commons Attribution-NoDerivs-NonCommercial License.

To view a copy of this license, visit [http://creativecommons.org/licenses/byndnc/1.0](http://creativecommons.org/licenses/byndnc/1.0)

Additional license terms:

# Preface

This book was written for both professional AS3 programmers and chess game players.
I have try to write this book, my first book in English to strive to improve my poor English and in-confidence of my heart(heart innocence to who supported me, inspired me, those code gurus that lighten the road to success). 

"
To every Jane and Joe programmer,chained to their computer, burning the midnight oil,striving to make a dream come true!
"

## Acknowledgements

# Introduction

## Notes

#Chapter 1.Finite State Machine

##Model explanation:

A finite state machine is a device,or a model device,which has a finite number of states it can be in at any given time and can operate on input to either make transitions from one state to another or to cause an output or action to take place.A finite state machine can only be in one state at any moment in time.

##Traditional explanation:

A finite state machine (FSM) or finite state automaton (plural: automata), or simply a state machine, is a model of behavior composed of a finite number of states, transitions between those states, and actions. It is similar to a "flow graph" where we can inspect the way in which the logic runs when certain conditions are met. A finite state machine is an abstract model of a machine with a primitive internal memory.

##Chapter 1.1 Introduction

Games need an AI architecture that supports the straightforward creation and reuse of complex character behaviors. 

Since most games rely on custom scripts for non-player characters (NPCs), only plot-essential NPCs are scripted, resulting in repetitive behaviors for other NPCs. 

Since collaboration is hard to script, it is rare for NPCs to interact with each other. 

Behaviors are hand-scripted, nonresumable, and dependent on the game engine. With each layer of realism, complexity increases and the tools fail.

We identify five features that behaviors should exhibit. 

A behavior should be **responsive **(react quickly to the environment), **interruptible **(suspendible by other behaviors or events), **resumable **(continue from the point of interruption), **collaborative** (initiate and respond to joint behavior requests), and **generative** (easy to create by nonprogrammers).

We show how our AI architecture supports all five features simultaneously. 

This tutorial combines an architectural solution to traditional game AI challenges: interruptible, resumable, responsive, and collaborative behaviors with high-level behavior constructs accessible to game designers with no programming knowledge to significantly reduce the content bottleneck for behavior creation.

##Chapter 1.2 Code snippet:
##Chapter 1.3 Supplmentary interpretation:
##Chapter 1.4 Supple Interpretation:

### Extensions:

Ref:http://blog.lookbackon.com/?page_id=301

Ref:http://blog.lookbackon.com/?paged=9

Github:https://github.com/yangboz/as3FiniteStateMachine

#Chapter 2.Fuzzy Logic System

#Chapter 3.Searching

#Chapter 4.Evaluation

#Chapter 5.Artificial Neural Networks

#Chapter 6.Machine Learning

#Bibliography

#Index.