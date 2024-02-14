# Video Sync with Restim

Restim has built-in support for funscripts and several video players. See [[Connecting restim to video player|connect-restim-to-video-player]].


# Connecting external applications to Restim

Restim can communicate with various other applications.

1. Buttplug. Synchronize video with [ScriptPlayer](https://github.com/FredTungsten/ScriptPlayer) or [FapTap.net](https://faptap.net). Synchronize games with estim with any buttplug-compatible game. Refer to the [[Buttplug setup instructions|buttplug-setup]].

2. Multifunplayer (windows only). Synchronize video with [MultiFunPlayer](https://github.com/Yoooi0/MultiFunPlayer). Useful if you want to sync multiple toys at the same time. Refer to [[MultiFunPlayer setup instructions|mfp-setup]].

3. Direct UDP connection. For use with [ToySerialController](https://github.com/Yoooi0/ToySerialController) for usage in VAM (Virt-A-Mate). See [Post on milovana](https://milovana.com/forum/viewtopic.php?p=346424#p346424) for troubleshooting.


Once you managed to connect Restim to one of these applications, 
the [[quickstart|quickstart]] explains how to customize the signal.  

# Basics

For new users feeling lost.

* [[Quickstart|quickstart]].
* [[Phase diagram|phase-diagram]], explains how the graphic works.

# Stim theory

For nerds like me.

* [[Nerve activation|nerve-activation]] how does electricity translate to sensations? What is the relationship between signal intensity, pulse width (or carrier frequency) and amplitude? Should we use monophasic or biphasic pulses? How do we bias the signal towards sensory nerve or muscle activation?
* [[Pulse rate|pulse-rate]] We generated an action-potential, great! How often should the stimulus be repeated? How do we prevent skin burns?
* [[Skin resistance|skin-resistance]] how high is skin resistance? It turns out the answer depends on many factors.
* [[Threephase effects|threephase-effects]] what are threephase effects? What can we do with N signal generators that we can't do with one? Can we fake threephase effects on hardware with only one signal generator?
* [[Bits and pieces|bits-and-pieces]] some topics that didn't fit anywhere else.

TODO: electrode placement, safety.

# Hardware stuff

* [[Stimbox measurements|stimbox]]

# Research notes

For developers.

* [[Technical documentation|technical-documentation]]
* [[Hardware calibration|hardware-calibration]]

