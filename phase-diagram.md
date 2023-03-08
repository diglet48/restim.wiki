# Phase diagram

The phase diagram is used as a 2D representation of the generated signal:

![phase diagram](images/phase-diagram.png)

A position in the phase diagram represents one particular sensation:


| position                                              | effect                                                                 | 
|-------------------------------------------------------|------------------------------------------------------------------------|
| ![phase diagram](images/phase-diagram-at-neutral.png) | Strong sensation in neutral electrode, weak sensation other electrodes |
| ![phase diagram](images/phase-diagram-at-right.png)   | Strong sensation in right electrode                                    |
| ![phase diagram](images/phase-diagram-at-left.png)    | Strong sensation in left electrode                                     |
| ![phase diagram](images/phase-diagram-at-center.png)  | Strong sensation in all electrodes                                     |         
| ![phase diagram](images/phase-diagram-arbitrary.png)  | Strong sensation in neutral and left electrodes, weak right            |

The software generates the left and right audio channel based on the position. 

The position can be controlled with funscripts.

# Technical details

The position is expressed in the coordinates alpha and beta. 
The center is (0, 0). Alpha is towards the neutral electrode, beta is perpendicular, 
with the positive to the left. Only values inside the circle are valid. 
See the details tab in the software for the precise translation of position to audio.