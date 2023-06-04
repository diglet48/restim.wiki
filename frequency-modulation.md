## Summary

Carrier frequency 500-1000Hz, doesn't really matter what you choose.

Frequency modulation around 50Hz or higher for smooth signals, lower for harsh signals.

## Carrier frequency

E-stim signals can be generated with various frequencies, called the carrier frequency.
This is generally in the range of 500Hz to 1000Hz. Very low or very high frequencies can
be dangerous. Some DIY stim boxes even have hardware that filters these frequencies.

Changing the carrier frequency has the following effects:
- Skin resistance is lower at higher frequencies.
- Higher frequencies go less deep into the skin, so it mostly stimulates the nerves at the surface.
- The nerves are less sensitive to higher frequencies, so you need more power for the same intensity. More power, lower resistance, concentrated at a smaller area near the surface of the skin, means burn are more likely with high frequency signals.
- For three-phase, change in frequency requires a change in calibration parameters.

I find that frequencies above 1000hz aren't noticeably different from 1000hz, but do result in
more frequent burns / red skin. For this reason I recommend sticking to frequencies below 1000hz.

Because some parameters depend on the carrier frequency, changing the carrier
frequency with funscripts can lead to unpredictable effects. For some hardware increasing the
frequency results in higher subjective volume, for other hardware it might be the opposite.

## Amplitude modulation

E-stim works by stimulating the nerve endings with electricity to convince them to fire
signals. But the nerves have limited bandwidth, around 50Hz (differs per body part). 
If we try to stimulate the nerves with a constant firing of 900Hz, we just end up
wasting a lot of energy for nothing.

By multiplying the carrier signal with a modulating waveform, we can solve this problem.

![Amplitude modulation image](images/amplitude-modulation.png)

At low modulation frequencies such as 10Hz, the neurons fire in unison which generates a
painful sensation. Higher modulation frequencies cause a more random neuron firing pattern 
which feels smoother, this also increases the firing rate of the neurons. If the modulation
frequency is too high, neuron inhibition occurs which decreases the firing rate.

In my testing, the signal starts to feel smooth at around 50Hz.

Additional reading: https://gitlab.com/mantrid0/mpgenerator/-/blob/master/Readme.md#the-theory  
Scientific paper on this subject: https://www.frontiersin.org/articles/10.3389/fnins.2018.00783/full

## Multiple carrier signals

Some software uses multiple carrier signals, such as 420Hz + 520Hz + 620Hz.
This is mathematically the same as amplitude modulation, see 
[product-to-sum](https://en.wikipedia.org/wiki/List_of_trigonometric_identities#Product-to-sum_and_sum-to-product_identities) 
formulas.


