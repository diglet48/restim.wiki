
## Circuit diagrams

Here is a simplified view of a one-phase circuit:

![img.png](stimbox/images/circuit-1phase-1.png)

The 1k resistor represents the skin resistance, there is one resistor for the positive lead
of the channel and one for the negative lead.

A transformer is a voltage source with an internal resistance, simplified as:

![img.png](stimbox/images/circuit-1phase-2.png)

The 4k resistor represents the internal resistance of the transformer.

For three-phase:

![img.png](stimbox/images/circuit-3phase-1.png)

for 5-phase:

![img.png](stimbox/images/circuit-5hpase-1.png)

## Solution

We want to know: given that the voltage over the transformers is $V_1, V_2, ... V_{N-1}$ ,
what is the current $I_1, I_2, .... I_n$ over the resistors.

We denote the skin resistance by $s$ and transformer impedance by $t$.

Single channel:

$$\begin{bmatrix}V_1 \\ 0 \end{bmatrix} = 
    \begin{bmatrix}-s & s+t \\
                   1 & 1 \\ \end{bmatrix} *  
    \begin{bmatrix}I_1 \\ I_2 \end{bmatrix}
$$

three-phase:

$$\begin{bmatrix}V_1 \\ V_2 \\ 0 \end{bmatrix} = 
    \begin{bmatrix}-s & s+t & t \\
                   0 & -s & s+t  \\
                   1 & 1 & 1 \\ \end{bmatrix} *  
    \begin{bmatrix}I_1 \\ I_2 \\ I_3 \end{bmatrix}
$$

four-phase:

$$\begin{bmatrix}V_1 \\ V_2 \\ V_3 \\ 0 \end{bmatrix} = 
    \begin{bmatrix}-s & s+t & t & t \\
                   0 & -s & s+t & t \\
                   0 & 0 & -s & s+t  \\
                   1 & 1 & 1 & 1 \\ \end{bmatrix} *  
    \begin{bmatrix}I_1 \\ I_2 \\ I_3 \\ I_4 \end{bmatrix}
$$

five-phase:

$$\begin{bmatrix}V_1 \\ V_2 \\ V_3 \\ V_4 \\ 0 \end{bmatrix} = 
    \begin{bmatrix}-s & s+t & t & t & t\\
                   0 & -s & s+t & t & t\\
                   0 & 0 & -s & s+t & t  \\
                   0 & 0 & 0 & -s & s+t  \\
                   1 & 1 & 1 & 1 & 1 \\ \end{bmatrix} *  
    \begin{bmatrix}I_1 \\ I_2 \\ I_3 \\ I_4 \\ I_5 \end{bmatrix}
$$

Note that $$I_1 + I_2 + ... I_{n} = 0$$



# Different resistor values

So far we have assumed the skin resistance is the same across all electrodes. 
This can easily be modified:

$$\begin{bmatrix}V_1 \\ V_2 \\ V_3 \\ V_4 \\ 0 \end{bmatrix} = 
    \begin{bmatrix}-s_1 & s_2+t & t & t & t\\
                   0 & -s_2 & s_3+t & t & t\\
                   0 & 0 & -s_3 & s_4+t & t  \\
                   0 & 0 & 0 & -s_4 & s_5+t  \\
                   1 & 1 & 1 & 1 & 1 \\ \end{bmatrix} *  
    \begin{bmatrix}I_1 \\ I_2 \\ I_3 \\ I_4 \\ I_5 \end{bmatrix}
$$

The challenge is to create a user interface that allows the user to modify these variables
without getting confused. 

For single-channel, there is nothing that can be adjusted so that's easy. For three-phase, 
there are two independent variables (if we ignore volume), which is easy to visualize in a 2D 
phase diagram. For more phases, it becomes a lot harder.

# Calibration, minimize free variables.

> warning: technical rambling ahead, not useful for general audience

As mentioned earlier, one-phase has no calibration variables (just volume).
Three-phase has two, four-phase has three, five-phase has four. How do we find these?

The trick is to perform dimensionality reduction, we do this with the alpha-beta 
transform matrix. I will first show the properties of this matrix, show how it works, and 
finally one can construct an alpha-beta transform matrix for an atbitrary
number of phases. 

The alpha-beta transform was originally designed for the analysis of three-phase circuits,
the trick is that there are three phases, but they sum to zero, so there are only two free 
variables. The matrix (for three-phase) consists of three 2-D vectors that are maximally 
distant from each other.

$$T_{\alpha\beta\gamma} = \begin{bmatrix}
    1 & 0 & c \\
    -0.5 & \sqrt{3}/2 & c \\
    -0.5 & -\sqrt{3}/2 & c \\ \end{bmatrix}$$
$$\text{with } c = \text{some constant}$$

The properties of this matrix are such that:

$$ \begin{bmatrix}I_1 \\ I_2 \\ I_3 \end{bmatrix} = \\
  T_{\alpha\beta\gamma} * \\
  \begin{bmatrix}\alpha \\ \beta \\ 0 \end{bmatrix}$$




# Measurements

>> Need new measurements

# High frequency noise...

The following experiment was performed with a three-phase circuit, left channel
was driven by a 0vrms signal from TPA3116 and the right channel by a sine wave from signal generator.

The signal generator on the right side generates some induced voltage on the left side. 
The TPA3116 tries to control the voltage back to 0, this causes ~260khz noise with 100mv 
amplitude. This can be easily filtered on the high side with a 10-100nf ceramic cap. 

Below are some scope images, taken at the high side of the left transformer while the
right transformer is controlled by the signal generator. 
From top to bottom: amp off, amp on, amp on + 100nf cap. Note the low voltage
used in the test setup magnifies the noise, in actual use the amplitude of the
noise is only ~2% of the signal. Consensus seems to be that this doesn't matter.

Although the TPA3116 aggressively tries to drive the left channel down to zero, 
the actual effect is minor and may only change the actual skin current by 1 or 2%.

![scope view](stimbox/images/threephase-backdrive.png)