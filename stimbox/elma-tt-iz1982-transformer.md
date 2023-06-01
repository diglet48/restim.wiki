My transformer is an [Elma TT iz1892](https://www.conrad.com/p/elma-tt-iz1892-impedance-4-16-primary-voltage-0625-125-25-50-10-v-content-1-pcs-516104) transformer.

# Static measurements

On the primary side, static measurements are as follows:

| Winding | Resistance<br/>(sample #1) | Resistance<br/>(sample #2) | Windings |
|--------:|---------------------------:|---------------------------:|---------:|
|      4Ω |                     0.56 Ω |                     0.55 Ω |       18 |
|      8Ω |                     0.66 Ω |                     0.61 Ω |       30 |
|     16Ω |                     0.83 Ω |                     0.81 Ω |       48 |

Secondary

| Winding | Resistance<br/>(sample #1) | Resistance<br/>(sample #2) | Windings |
|--------:|---------------------------:|---------------------------:|---------:|
|     10W |                      110 Ω |                      117 Ω |      300 |
|      5W |                      157 Ω |                      168 Ω |      400 |
|    2.5W |                      220 Ω |                      234 Ω |      600 |
|   1.25W |                      318 Ω |                      336 Ω |      725 |
|  0.625W |                      469 Ω |                      492 Ω |      900 |

There seems to be quite some variance between samples on the secondary winding.

I use the 4Ω and 10W winding, for a ratio of 16.66

# Dynamic measurements

A property of transformers is that their impedance depends on the frequency of the signal. 
I measured the impedance of some windings on sample #1 with a signal generator and scope.

10w winding:

| Frequency | Contacts open | 22 ohm parallel |
|----------:|--------------:|----------------:|
|     50 Hz |         180 Ω |           178 Ω |
|    100 Hz |         298 Ω |           292 Ω |
|    200 Hz |         507 Ω |           533 Ω |
|    500 Hz |        1412 Ω |          1278 Ω |
|  1,000 Hz |        3063 Ω |          2388 Ω |
|  2,000 Hz |        7769 Ω |          3531 Ω |
|  5,000 Hz |       19509 Ω |          4390 Ω |
| 10,000 Hz |        8157 Ω |          3531 Ω |
| 20,000 Hz |        2795 Ω |          2290 Ω |
| 50,000 Hz |         393 Ω |           410 Ω |

![transformer impedance image](stimbox/images/transformer-impedance-10w.png)

The fact that the parallel resistor flattens the impedance curve can be seen as a good thing
for three-phase arrangements, but most of the effect occurs at frequencies too high for stimming.

4Ω winding:

|        hz | Contacts open |
|----------:|--------------:|
|     50 Hz |         2.1 Ω | 
|    100 Hz |         3.9 Ω | 
|    200 Hz |         7.3 Ω | 
|    500 Hz |        15.8 Ω | 
|  1,000 Hz |        26.7 Ω | 
|  2,000 Hz |        44.7 Ω | 
|  5,000 Hz |        59.6 Ω | 
| 10,000 Hz |        27.6 Ω | 
| 20,000 Hz |         8.1 Ω | 
| 50,000 Hz |         3.9 Ω | 

![transformer impedance image](stimbox/images/transformer-impedance-4ohm.png)

The ratio between resistance high/low is approximately 16.66^2.