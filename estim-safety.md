I will preface by saying I am not an expert in electrostim safety. 
I looked over the internet for various resources in the hope it will be useful.


# Electrode corrosion

At the tissue-electrode interface, chemical reactions occur in order to transfer electric charge
into the skin. Under normal conditions with good quality materials and balanced waveforms, 
these byproducts are either harmless or quickly reversed. 
However, when using certain materials or unbalanced waveforms the electrode 
material can corrode and toxic byproducts can enter the skin.

For high-grade stainless steel, the reversible charge storage is approximately $40-50\mu C/\text{cm}^2$.
To avoid electrode corrosion, the net charge of the complete pulsetrain must never exceed
this threshold. 

Low-grade materials might corrode even without any electricity.

Source:

Electrical stimulation of excitable tissue: design of efficacious and safe protocols  
By Daniel R. Merrill, Marom Bikson, John G.R. Jefferys  
[Download link](https://scholar.google.com/scholar?hl=nl&as_sdt=2005&sciodt=0%2C5&cites=10867594465599094979&scipsc=&q=Electrical+stimulation+of+excitable+tissue%3A+design+of+efficacious+and+safe+protocols&btnG=)

# Other chemical tissue damage

One source says:

> The mechanisms for stimulation induced tissue damage
are not well understood. Two major classes of mechanisms
have been proposed. The first is that tissue damage is caused
by intrinsic biological processes as excitable tissue is overstimulated. 
This is called the mass action theory, and proposes that damage
occurs from the induced hyperactivity
of many neurons firing, or neurons firing for an extended
period of time, thus changing the local environment. Proposed mass
action mechanisms include depletion of oxygen
or glucose, or changes in ionic concentrations both intracellularly 
and extracellularly, e.g. an increase in extracellular potassium. 
In the CNS, excessive release of excitatory
neurotransmitters such as glutamate may cause excitotoxicity. 
The second proposed mechanism for tissue damage is
the creation of toxic electrochemical reaction products at
the electrode surface during cathodic stimulation at a rate
greater than that which can be tolerated by the physiological
system.
> 
> From: Electrical stimulation of excitable tissue: design of efficacious and safe protocols

Multiple sources refer to diagrams such as these:

![](images/safe-unsafe-charge-per-phase.png)

The governing equation is $log_{10}(Q/A) = k - log_{10}(Q)$ with $Q$ being the charge-per-phase 
in $\mu C$ and $A$ being the electrode area in $\text{cm}^2$. Value of $k$ should be chosen between 
$1.7$ and $2.0$, depending on your safety tolerance.

Running the numbers for a glans loop (surface area = $15 \text{cm}^2$) and $k=1.85$ gives a damage
threshold of $32.6\mu C/\text{phase}$. For pulses of $Q_0 = 10\mu C$ this indicates frequencies below
$623\text{Hz}$ result in damage. 
For pulses $Q_0 = 13.5\mu C$ (highest I've seen in testing for this electrode position) 
the minimum safe frequency is $935\text{Hz}$.

These calculations suggest normal e-stim frequencies/intensities are not safe.

### Relevant equations

maximum safe charge per pulse: $C = \sqrt{10^{k} * A}$ 

maximum safe pulsewidth: $\text{pulsewidth} = \frac{C - Q_0}{Q_0} * \tau$

minimum safe frequency: $\frac{1}{2 * \text{pulsewidth}}$ (sine waves).

$Q_0$ is a measure of signal intensity and $\tau$ a property of the nerves.
These can be calculated with the equations from [nerve activation](nerve-activation.md)


# Thermal

Electrostimulation causes tissue heating. Too much heat can result in burns. 

The symptoms are very comparable to normal burns. Usually minor burns heal in about a day, 
more serious cases take longer to heal.

One source states:

> The heating potential of an electrical stimulus is largely determined by
the rms current, almost independent of frequency. For a small finger touch 
contact of 25mm 2 , a perceptible thermal reaction is reached at 37mA-rms,
and a painful thermal reaction is reached at about 45mA-rms over the
frequency range 100Hz to 3 MHz (see Chatterjee et al., 1986 and Fig. 7.12).
Greater thresholds would apply to larger areas of contact.
> 
> In order to protect against thermal burns, UL recommended a limit of
25mA rms (UL, 1981); more recently, this recommended limit has been
increased to 70mA rms-a value consistent with that recommended by the
IEC for application to electrical equipment for measurement, control, and
laboratory use (IEC, 1990a). 
>
> Source: Applied Bioelectricity - From Electrical Stimulation to Electropathology

It is possible to reach the 70mA limit in long sessions. 
Hence, burns are a relatively common occurrence.

These things can help to reduce the probability of burns: 

* Don't stim for too long, especially when trying new electrode configurations.
* In general, pulsed waveforms are significantly more power-efficient than continuous waveforms. 
* For continuous signals, low frequency signals have better power efficiency. But be aware that lower frequency signals are more likely to cause electrochemical damage. The range of 500-1000Hz is a good starting point.
* For pulse-based signals, low duty cycle signals have better power efficiency. Try using narrower pulses (higher carrier frequency, shorter pulse width) or reduce the pulse frequency.
* Boxes like 312/2B go up to 300hz pulse frequency. Lower pulse frequency is more power efficient.
* Use higher quality electrodes.


# Fibrillation

My advice is to avoid electrodes across the chest. If you want to know the details read this source:

Applied Bioelectricity - From Electrical Stimulation to Electropathology.

# Electroporation

> Typically, the electric
field strength needed to rupture muscle cells or cause nerve damage must
exceed 100V/cm. Also, it has been noted that elevated temperature
increases the likelihood of electroporation. Studies in the peripheral nerve
of hogs show that no significant alterations in the evoked response occur
at current densities up to 167mA/cm2. This current density level results in
an electric field strength of 33.2V/cm, which is below the minimum level of
100V/cm cited by Gaylor et aI. (1989).
> 
> Source: Applied Bioelectricity - From Electrical Stimulation to Electropathology

Probably not a concern.