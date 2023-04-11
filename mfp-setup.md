## MultiFunPlayer (MFP) setup  ##

[[MFP Installation Guide | MFP-Installation]]

## Selecting video codec(s) ##

[[Installing Video Codecs | Installing-Video-Codecs]]

To install a video codec (player), click on the + button at the top right corner of the GUI and select a codec.

![MFP codecs](https://user-images.githubusercontent.com/103541409/231035798-0facd672-2504-4358-b7ec-debf0d229926.jpg)

## Add restim as a device ##
Note: Restim requires 2D coordination data, `xxx.alpha.funscript` and `xxx.beta.funscript`.
MultiFunPlayer can load these files automatically, use this device setup:
1. Click on the Settings Icon (Gear) on the top menu bar.
2. Click "Device" from the pop-up menu.
3. On the Selected Device line, click on the Clone Selected button.

![MFP devices](https://user-images.githubusercontent.com/103541409/231043161-6e5bddc0-47d9-4d6a-bbca-4d4e8d7aa0e6.jpg)

4. Change the cloned device name to restim, and click the green check button.
5. Edit the device page to look like:

![Multifunplayer screenshot](images/MFP-screenshot-1.png)

## Load L0 and L1 funscript files ##
Note: In order to load the funscript files, you must select a video file for the codec to play.  For the MVP codec, simply drag and drop a video file on the MVP player.  MFP defaults to the video folder to locate the corresponding funscript files.
1. Select (click) the L0 axis icon.
2. On the Axis line, click the file icon (first on the left).
3. Click Load from the pop-up menu.
4. Browse to the alpha funscript file and select.
5. Select the L1 axis icon, and repeat steps 2 - 4.

Note: In a pinch, you can also load 1d funscripts and use MFP to generate the second axis automatically. 

## Restim Websocket ##
Restim automatically starts a websocket server on startup. To connect with MultiFunPlayer, 
add a new websocket output with address `ws://localhost:12346/`
Note: The restim program must be up and running for MFP to connect to restim.
1. Click on the + at the bottom of the MFP GUI.
2. Select WebSocket from the pop-up menu.
3. Replace the default websocket address with 'ws://localhost:12346/`
4. Click the Connect arrow icon (>)





