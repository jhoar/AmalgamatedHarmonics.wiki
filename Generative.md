Generative is a toolkit of functions intended to support generative music. It is an LFO, clock and random gate/trigger generator, noise generator and all that combined into a source of random voltages.

[[https://github.com/jhoar/AmalgamatedHarmonics/blob/master/doc/generative.jpg|alt=Generative]]

The upper section - the top two rows - is an LFO and noise source. 

* FREQ sets the frequency of the LFO. The LFO implementation is from LFO-2 from the Fundamental module pack.
* WAVE selects the waveform of the LFO, since we are using LFO-2 here, the selection is continuous, starting from a sine wave at the far left to, triangle, sawtooth, square wave and back to sine on the far right. There is a input, and the module will provide a smoothly varying waveform across all voltages. Plug a scope into the LFO output and explore