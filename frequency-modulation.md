## Summary

When you are starting out, choose these settings:

* Carrier frequency: 700Hz  
* Frequency modulation: 50hz, 100% depth

After a few sessions, try:
* modifying the modulation frequency, try 40hz or 80hz
* modifying the carrier frequency. Try 500hz or 1000hz

When modifying the modulation frequency, the effect is quite obvious even at small adjustments. 
Modifying the carrier frequency is more subtle, 
try to remember how it felt in your last session and see if you can perceive a difference. 

## Deep dive: carrier frequency

E-stim signals can be generated with various frequencies, called the carrier frequency.
This is generally in the range of 500Hz to 1000Hz. 

![500hz carrier frequency](images/carrier-frequency-audacity.png)

Very low frequencies (particularly DC) can cause electrolysis which is very bad. 
Very high frequencies require special attention to prevent burns, modulation can prevent this (explained later).
Some DIY stim boxes even have hardware that filters these frequencies.


Changing the carrier frequency affects how easy the signal passes through the skin. 
At very low frequencies the skin has very high resistance, 
resistance decreases as the frequency increases.

![skin resistance vs frequency](images/skin-resistance-vs-frequency.png)
(Medical Instrumentation: Application and Design, John G. webster)

The higher the frequency of the signal, the easier it is to push a lot of current though a small area. 
The nerve endings also appear to be less sensitive to high frequency signals, because of this
you're more likely to turn up the signal too high and burn yourself.

Skin resistance also depends on electrode area and electrode material.

The frequency-resistance relationship has implications for the signal "depth". 
This is illustrated below:

![carrier-frequency-vs-depth](images/carrier-frequency-vs-depth.png)
(Volume conductor model of transcutaneous electrical stimulation with kilohertz signals)

Based on this source we can conclude:
* With low frequency signals, the voltage rapidly decreases as it
passes through the skin. The nerves close to the surface receive lots of stimulation, 
deeper nerves receive less. Not a lot of voltage makes it to the fat mass / muscles. 
* As the frequency increases, the voltage curve over the skin flattens out, nerve ending 
in the skin see the same voltage regardless of depth. More signal makes it though the skin
to the fat mass and muscles.

In summary, high frequency signals are useful for:
- Stimulating deeper nerves
- Stimulating muscles

Low frequency signals are useful for:
- Stimulating nerves close to the surface

In terms of hardware and threephase, changing the carrier frequency affects transformer 
impedance, which has a large effect on the threephase calibration parameters.
Also, various stimboxes have different frequency-volume characteristics. 
So even if you manage to create a funscript that modifies the carrier frequency and feels
nice on your hardware, it likely won't be portable to other hardware. 
This makes modifying the carrier frequency somewhat of a dead end, 
choosing a static carrier frequency avoids these problems.

### Pulse-based devices

Pulse-based devices that use square waveforms behave as if they have very high carrier frequency. 
This may explain a large part of the perceived difference between stereostim and pulse-based. 

## Deep dive: amplitude modulation

Earlier we gave an example of 500hz carrier frequency. You might assume that because we're
stimulating the nerve with a 500hz signal, it also fires 500 times per second. 
But what actually happens is that the nerve fires once, waits a while to reset, and then fires again. 
All this stimulation is basically a waste of energy, energy = burns = bad.
Too much stimulation can also lengthen the time it takes for the nerve to recover.

The solution is to stimulate the nerve with a short burst of 500hz signal, 
give the cells some time to rest, and then fire another burst of 500hz signal. 
This is called amplitude modulation.

![amplitude modulation example](images/carrier-frequency-modulation-audacity.png)

How fast should we fire these bursts? This depends on the body part and nerve type, the answer is probably around 100hz.
In my testing, modulation frequencies around 10hz feel really rough. 50hz feels very smooth, 
100hz feels maybe a bit smoother, but not much.

Restim offers various ways to control the modulation shape, this needs additional research.

It works different for muscles, also needs research.


Additional reading: https://gitlab.com/mantrid0/mpgenerator/-/blob/master/Readme.md#the-theory  
Scientific paper on this subject: https://www.frontiersin.org/articles/10.3389/fnins.2018.00783/full

### Multiple carrier signals

Some software uses multiple carrier signals, such as 420Hz + 520Hz + 620Hz. 
This is mathematically the same as amplitude modulation, just more confusing. See 
[product-to-sum](https://en.wikipedia.org/wiki/List_of_trigonometric_identities#Product-to-sum_and_sum-to-product_identities) 
formulas.


