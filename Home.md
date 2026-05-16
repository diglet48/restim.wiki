# Video Sync with Restim

Restim has built-in support for funscripts and several video players. See [[Connecting Restim to video player|connect-restim-to-video-player]].

# Connecting external applications to Restim

Restim can be controlled from third-party applications.

1. Buttplug. Synchronize video with [ScriptPlayer](https://github.com/FredTungsten/ScriptPlayer) or [FapTap.net](https://faptap.net). Synchronize games with estim with any buttplug-compatible game. Refer to the [[Buttplug setup instructions|buttplug-setup]].

2. Multifunplayer (windows only). Synchronize video with [MultiFunPlayer](https://github.com/Yoooi0/MultiFunPlayer). Useful if you want to sync multiple toys at the same time. Refer to [[MultiFunPlayer setup instructions|mfp-setup]].

3. Direct UDP connection. For use with [ToySerialController](https://github.com/Yoooi0/ToySerialController) for usage in VAM (Virt-A-Mate). See [Post on milovana](https://milovana.com/forum/viewtopic.php?p=346424#p346424) for troubleshooting.

# Basics

For new users feeling lost.

* [[Quickstart|quickstart]].
* [[Phase diagram|phase-diagram]], explains how the graphic works.

# Stim theory

For nerds like me.

* [[Glossary|glossary]] Just to make sure we're on the same page.
* [[Nerve activation|nerve-activation]] how does electricity activate nerves? What is the relationship between signal intensity, pulse width (or carrier frequency) and amplitude? Should we use monophasic or biphasic pulses? How do we bias the signal towards targeting a specific nerve type?
* [[Pulse rate|pulse-rate]] We generated an action-potential, great! How often should the stimulus be repeated?
* [[Skin resistance|skin-resistance]] How high is skin resistance? It turns out the answer depends on many factors.
* [[Threephase effects|threephase-effects]] What is threephase? What about N-phase?
* [[Volume ramp|volume-ramp]] When turning up the power there are onset effects, how should these be handled?
* [[E-stim safety|estim-safety]] Highly technical information on damage mechanisms.

# Electrodes

* [[Conductive rubber|conductive-rubber]], properties of.
* [[Sticky pads|sticky-pads]], properties of.
* [[Electrode design|electrode-design]] Stinging, how to reduce it with smart electrode construction.
* [[Dorsal nerve|dorsal-nerve]] Some electrode placements generate a sharp pain that's not near the stimulating electrodes, why is that?

TODO: electrode placement.

# Edging sensors

Ongoing research into edging algorithms.

* [[sensors|edging-sensors]] Overview of various biofeedback sensors.
* [[literature|edging-literature]] What can we learn from literature about sensor readings?
* [[sensor data|edging-sensor-data]] Data I collected with cheap sensors.

# Software

For people interested in the math behind signal generation.

* [[Software basics|software-basics]] The basic concepts about signal generation and calibration.
* [[Software algos|software-algos]] Different versions of the Restim signal generation algorithm.

# Hardware stuff

* [[Transformers|transformers]] Measurements on transformers.
* [[Stimbox measurements|stimbox]]
* [[Commercial stim hardware|commercial-hardware]]. Some thoughts on the 2B and MK-312, and the way forward...
