## MultiFunPlayer (MFP) setup  ##

[[MFP Installation Guide | MFP-Installation]]

## Installing video codec(s) ##
To install a video codec (player), click on the + button at the top right corner of the GUI and select a codec.

![MFP codecs](https://user-images.githubusercontent.com/103541409/231035798-0facd672-2504-4358-b7ec-debf0d229926.jpg)

Use the similar steps / strategies as described in the MFP Installation Guide link for finding and installing video codecs.  MVP example:
1. Search (Google) "MVP codec".
2. Select an installation (Sourceforge is a good choice).
3. Download the latest version appropriate for your operating system.
4. Unzip the files.
5. Run the MPV.exe file
Note: Free software comes with a cost.  The user (you) must be a creative problem solver.  The MVP program files are compressed in a .7z format.  If you don't know how to unzip these files, then Google "how do I unzip .7z files?".  Answer: Use the free 7-Zip File Manager program.  So, download and install 7-Zip, and use it to unzip the MVP program package.  

## Restim Websocket ##

Restim automatically starts a websocket server on startup. To connect with MultiFunPlayer, 
add a new websocket output with address `ws://localhost:12346/`

## Add restim as a device ##
1. Click on the Settings Icon (Gear) on the top menu bar.
2. Click "Device" from the pop-up menu.
3. On the Selected Device line, click on the Clone Selected button.

![MFP devices](https://user-images.githubusercontent.com/103541409/231043161-6e5bddc0-47d9-4d6a-bbca-4d4e8d7aa0e6.jpg)

4. Change the cloned device name to restim, and click the green check button.
5. Edit the device page to look like:

![Multifunplayer screenshot](images/MFP-screenshot-1.png)

Restim requires 2D coordination data, `xxx.alpha.funscript` and `xxx.beta.funscript`.
MultiFunPlayer can load these files automatically, use this device setup:

In a pinch, you can also load 1d funscripts and use MFP to generate the second axis automatically. 
