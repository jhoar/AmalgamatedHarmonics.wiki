This module is a sampled noise source with variable rate slews between samples.

[[https://github.com/jhoar/AmalgamatedHarmonics/blob/master/doc/sln.jpg|alt=SLN]]

HOLD: Trigger to sample the noise source
SPEED: Speed of the slew between samples
SLOPE: Slope of the slew between slews, from linear (full counter-clockwise) to expontential (full clockwise)
COLOUR: White (counter-clockwise), pink (1/f, centre), Brownian (or red - 1/f^2, clock-wise)
OUT: Sampled/slewed voltage
NOISE: The raw noise signal

The noise algorithm is from Bogaudio's Noise module, and the slew implementation from the Befaco Slew Limiter, with identical rise/fall speeds.