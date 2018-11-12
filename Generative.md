Generative is a toolkit of functions intended to support generative music. It is an LFO, clock and random gate/trigger generator, noise generator and all that combined into a source of random voltages.

[[https://github.com/jhoar/AmalgamatedHarmonics/blob/master/doc/generative.jpg|alt=Generative]]

The upper section - the top two rows - is an LFO and noise source. 

* FREQ sets the frequency of the LFO. The LFO implementation is from LFO-2 from the Fundamental module pack.
* WAVE selects the waveform of the LFO, since we are using LFO-2 here, the selection is continuous, starting from a sine wave at the far left to, triangle, sawtooth, square wave and back to sine on the far right. There is a input, and the module will provide a smoothly varying waveform across all voltages. Plug a scope into the LFO output and explore
* FM allows frequency modulation, the FM source enters on the input jack and the dial controls the effect of the FM signal on the wave form
* AM allow amplitude modulation, the modulator enters on the input jack and the dial is the wet/dry mix between the base LFO and the modulator.

The result of these stages is output on the LFO output at the bottom left.

* The NOISE control is a wet/dry mix of the combined LFO and pink noise. All the way to the left is a clean signal and all the way to the right is pure noise. This mix is output on the MIXED output.
* The pure noise signal is output on the NOISE output.



