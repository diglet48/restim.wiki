For our purposes, the following transformer specifications are important:

* isolation rating 
* frequency response
* DC resistance
* winding ratio
* core saturation

The isolation spec can usually be found in the datasheet.

The frequency response of audio transformers is usually adequate for e-stim.

The rest of the information is usually omitted. The DC resistance can
be measured easily enough, but the winding ratio and saturation
are not so simple.


When reading the spec sheet of transformers, they'll usually give the
impedance. This is not the transformer impedance, but rather
the use case the transformer was designed for. The winding ratio
is the square root of the impedance ratio.
For our purposes the advertised impedance is quite useless.

# Test setup for winding ratio and saturation

Requires an oscilloscope and a few basic components, 
a voltage source, capacitor and pushbutton.

The idea is to generate a square waveform (here from 0 to 5V)
with the pushbutton, measure the voltage response on both sides.
The input is the low-voltage side, and the output the high-voltage side.

![](images/transformer/transformer-test-setup.jpg)

![](images/transformer/elma-tt-10w-saturation.png)

The winding ratio is the voltage ratio at the start of the pulse (about $37V / 5V = 7.4$). It differs from the datasheet winding ratio of 6.25, a common sight.

The saturation is the area under the yellow curve, about $0.25 Vs$ (volt-seconds), just count the number of squares. 
It scales by the cross-section of the core and (linearly) by the number of windings.


For typical e-stim applications, a winding ratio between 5 and 15 is used,
the ideal ratio depends on the drive circuit characteristics.
A lower ratio is usually more efficient, but requires higher driver voltages.

Typical saturation for well-designed boxes is around $5000V\mu s$ to $30000V\mu s$.
High enough to pack a punch, not so high to require bulky parts or be dangerous.

# tests

* [Xicon transformers](xicon-transformers)
* [elma TT IZ1892](elma-tt-iz1982-transformer)
* [Block 230v safety transformer](block-230v-transformer)
* [Wurth electronics transformers](wurth-electronics-transformers)
* [Bourns transformers](bourns-transformers)