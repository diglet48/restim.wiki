## MultiFunPlayer (MFP) setup  ##

[[MFP Installation Guide | MFP-Installation]]

## Installing video codec(s) ##
To install a video codec (player), click on the + button at the top right corner of the GUI and select a codec.
![MFP codecs](https://user-images.githubusercontent.com/103541409/231035798-0facd672-2504-4358-b7ec-debf0d229926.jpg)




Restim automatically starts a websocket server on startup. To connect with MultiFunPlayer, 
add a new websocket output with address `ws://localhost:12346/`

Restim requires 2D coordination data, `xxx.alpha.funscript` and `xxx.beta.funscript`.
MultiFunPlayer can load these files automatically, use this device setup:

![Multifunplayer screenshot](images/MFP-screenshot-1.png)

In a pinch, you can also load 1d funscripts and use MFP to generate the second axis automatically. 
