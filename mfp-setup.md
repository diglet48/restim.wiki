# MultiFunPlayer (MFP) setup

## MFP Installation Guide  ##
[[MFP Installation Guide | Installation-Guide]]

Restim automatically starts a websocket server on startup. To connect with MultiFunPlayer, 
add a new websocket output with address `ws://localhost:12346/`

Restim requires 2D coordination data, `xxx.alpha.funscript` and `xxx.beta.funscript`.
MultiFunPlayer can load these files automatically, use this device setup:

![Multifunplayer screenshot](images/MFP-screenshot-1.png)

In a pinch, you can also load 1d funscripts and use MFP to generate the second axis automatically. 
