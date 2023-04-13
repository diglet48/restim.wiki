## MultiFunPlayer (MFP) setup  ##

[[MFP Installation Guide | mfp-installation]]

## Selecting video players ##

[[Installing Video Players | installing-video-players]]

To install a video player, click on the + button at the top right corner of the GUI and select a player.

![MFP codecs](https://user-images.githubusercontent.com/103541409/231035798-0facd672-2504-4358-b7ec-debf0d229926.jpg)

## Add restim as a device ##
MultiFunPlayer can load these files automatically, use this device setup:
1. Click on the Settings Icon (Gear) on the top menu bar.
2. Click "Device" from the pop-up menu.
3. On the Selected Device line, click on the Clone Selected button.

![MFP devices](https://user-images.githubusercontent.com/103541409/231043161-6e5bddc0-47d9-4d6a-bbca-4d4e8d7aa0e6.jpg)

4. Change the cloned device name to restim, and click the green check button.
5. Edit the device page to look like:

![Multifunplayer screenshot](images/MFP-screenshot-1.png)

## Load L0 and L1 funscript files ##
* Note 1: Restim requires 2D coordination data, `xxx.alpha.funscript` and `xxx.beta.funscript`.
* The restim program can convert 1D funscript files to 2D coordinated data.
* [[Funscript Conversion | Funscript-Conversion]]
* Note 2: In order to load the funscript files, you must select a video file for the video player to play.  For the MVP player, simply drag and drop a video file on the MVP player window.  MFP defaults to the video folder to locate the corresponding funscript files.
1. Select (click) the L0 axis icon.
2. On the Axis line, click the file icon (first on the left).
3. Click Load icon from the pop-up menu.
4. Browse to the alpha funscript file and select.
5. Select the L1 axis icon, and repeat steps 2 - 3.
6. Browse to the beta funscript file and select.

Note: In a pinch, you can also load 1d funscripts and use MFP to generate the second axis automatically. 

## Restim Websocket ##
Restim automatically starts a websocket server on startup. To connect with MultiFunPlayer, 
add a new websocket output with address `ws://localhost:12346/`
* Note: The restim program must be up and running for MFP to connect to restim.
1. Click on the + at the bottom of the MFP GUI.
2. Select WebSocket from the pop-up menu.
![MFP websocket 1](https://user-images.githubusercontent.com/103541409/231049281-f7587c78-1ab4-4a52-9a67-f7a12f999103.jpg)

3. Replace the default websocket address with 'ws://localhost:12346/`
![MFP Websocket 2](https://user-images.githubusercontent.com/103541409/231049308-44c810bd-bd25-43f3-adbd-6b71e456861a.jpg)

4. Click the Connect arrow icon (>)

## Starting Video and funscripts playing through restim ##

Once you have completed the restim calibration and are satisfied with your individual settings:
* Click on the green MFP Play (>)  button at the top of the GUI and enjoy!
* Note: Feel free to tweak / adjust the restim calibrations as needed or desired.  This can be done on the fly while the video and estim signals are playing.  Just be careful not to overdrive the settings.
* If you decide to load a different video, make sure to "Clear" the alpha and beta funscript files before loading new ones.




