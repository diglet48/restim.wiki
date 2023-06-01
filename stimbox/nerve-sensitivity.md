
We attempt to answer the question: if we have two signals with different carrier frequency, how
should the volume be adjusted to ensure the signals feel equally strong?

# The test

I wrote a simple program to A/B test different signals. One signal was always a 1000hz sine wave,
and the other signal was random in the range 600-1500hz. I adjusted the volume until both
signals felt similar in intensity.

![carrier freq vs volume](stimbox/images/carrier-freq-vs-volume.png)

Lower frequency signals require a boosted volume to feel similar. This is likely caused by the
high-pass filter in my box and should not be generalized to other boxes. Other stimmers report
opposite results.

Next, I measured the current for the calibrated signals:

![carrier freq vs current](stimbox/images/carrier-freq-vs-amps.png)

| freq | Current |
|------|---------|
| 600  | 21.5 mA |
| 700  | 22.0 mA |
| 800  | 23.5 mA |
| 900  | 24.5 mA |
| 1000 | 25.0 mA |
| 1200 | 27.0 mA |  
| 1400 | 28.5 mA |


Conclusion: the nerves are more sensitive to low-frequency signals. 
Doubling of frequency requires 25-30% more current for the same subjective intensity.

How is it possible that the current is higher at 1400hz than at 1000hz, despite the same volume?
Skin resistance depends on frequency.
 