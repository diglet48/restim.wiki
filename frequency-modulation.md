## Carrier frequency

E-stim signals can be generated with various frequencies, called the carrier frequency.
This is generally in the range of 500Hz to 1000Hz. Very low or very high frequencies can
be dangerous. Some DIY stim boxes even have hardware that filters these frequencies.

A low frequency signal penetrates deeper into the skin, and can thus stimulate deeper nerves.

During testing, I found that lower frequency signals feel more diffuse. This can be a bad
thing, because it makes it more difficult to keep the electricity away from sensitive nerves.
It can also be a good thing, it all depends on the electrode placements. Anyway, the difference
was small. I was unable to notice any differences in 3D effect during a short test run.

For restim, I noticed that a change in frequency also requires a change in calibration 
parameters and volume. This makes it very difficult to create funscripts that vary the 
carrier frequency but still have consistent volume. For this reason controlling the 
carrier frequency via funscript does not seem to be useful.


## Amplitude modulation

E-stim works by stimulating the nerve endings with electricity to convince them to fire
signals, but the nerves don't have infinite bandwidth. Although the carrier frequency
might be 900Hz, the nerves can fire at maybe 50Hz. The exact limit varies per body part.
A lot of power ends up getting wasted.

By multiplying the carrier signal with a modulating waveform, we can solve this problem.

![Amplitude modulation image](images/amplitude-modulation.png)

At low modulation frequencies such as 10Hz, the neurons fire in unison which generates a
painful sensation. Higher modulation frequencies cause a more random neuron firing pattern 
which feels smoother, this also increases the firing rate of the neurons. At even higher 
frequencies, the neuron firing rate eventually decreases.

In my testing, the signal starts to feel smooth at around 50Hz.

Additional reading: https://gitlab.com/mantrid0/mpgenerator/-/blob/master/Readme.md#the-theory  
Scientific paper on this subject: https://www.frontiersin.org/articles/10.3389/fnins.2018.00783/full

## Multiple carrier signals

Some software uses multiple carrier signals, such as 420Hz + 520Hz + 620Hz.
This is mathematically the same as amplitude modulation.



