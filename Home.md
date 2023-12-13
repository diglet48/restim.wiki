# Connecting to Restim

Restim only generates the signals. It relies on other applications to receive funscript data. Here are the options:

1. Buttplug. Synchronize video with [ScriptPlayer](https://github.com/FredTungsten/ScriptPlayer) or [FapTap.net](https://faptap.net). Refer to the [[Buttplug setup instructions|buttplug-setup]].

2. Multifunplayer. Synchronize video with [MultiFunPlayer](https://github.com/Yoooi0/MultiFunPlayer). This is currently the only way to play multi-axis scripts. Refer to [[MultiFunPlayer setup instructions|mfp-setup]].

3. Direct UDP connection. For use with [ToySerialController](https://github.com/Yoooi0/ToySerialController) for usage in VAM (Virt-A-Mate). See [Post on milovana](https://milovana.com/forum/viewtopic.php?p=346424#p346424) for troubleshooting.


Once you managed to connect Restim to one of these applications, 
the [[quickstart|quickstart]] explains how to customize the signal.  

# Basics

* [[Quickstart|quickstart]].
* [[Phase diagram|phase-diagram]], explains how the graphic works.

# Stim theory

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

