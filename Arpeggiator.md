## Arpeggiator MK.II

Taking into account none of the experience and lessons learned from Arpeggiator Mk.I, Amalgamated Harmonics presents the MK.II Arpeggiator. This module work in a similar way to the MK.I version, but with even more opportunities to get confused:

* The Arpeggiator plays a sequence, composed on 1 or more arpeggios, each arpeggio consisting of up to 6 notes.
* At the bottom there are 6 inputs which represent up to 6 pitches (1V/OCT) which will played in an arpeggio. If no input is provided, it will default to a single pitch at 0V. Otherwise, enpty inputs are ignored.
* The Arpeggio to be played is controlled by the Arp control, set through either the dial or CV input. The different current selection is displayed on thr control panel.
* A arpeggio will cycle a number of times according to the LEN input, which can be controlled by the dial or CV input.
* Each subsequent arpeggio after the first will be transposed. The transposition is controlled by the T.SCL control, which determines whether the transposition is in semi-tones, or intervals of the major or minor scale. The 'transposition size' is controlled by the controlled by the T. ST input, which can be positive (transposing up), negative (down), or zero (no transposition). There are different transposition patterns, controlled by the PATT control (CV or dial).
* If only one pitch input is provided, then the PATT control is effectively a different type of arpeggio which the module can play, derived from a single pitch.
* A sequence is triggered from a gate on the TRIG input. If the FIRE button is pressed, the sequence is triggered. If there is nothing connected to TRIG, the sequence free-runs, advanced by the CLK input
* The sequence is... err... sequenced from the CLK input 
* The output pitch is on the OUT output (1V/OCT), with a gate fired on the GATE 
* When an arpeggio completes, a trigger is fired on the EOC output, and similarly when the whole sequence completes there is trigger on the EOS output. These triggers happen simultaneously with the last note of the arpeggio or sequence.
* The LOCK button locks the pitch, arpeggio and pattern settings to the value in the current arpeggio, both within the running sequence and after. When unlocked the pitches will be scanned at the start of every cycle 

The diaplay shows the current setup.

It is quite recommended to put the OUT output into the SCOPE module (or JW's Full Scope) to get an idea of what the module is actually doing.

[[https://github.com/jhoar/AmalgamatedHarmonics/blob/master/doc/arp2.jpg|alt=Arpeggiator MK.II]]

In summary:

* P1 - P6: Input pitches; these will be scanned left to right and form the notes to be played in each cycle. Empty inputs are ignored
* ARP: Arpeggio to play over the input pitches
* PATT: Transposition pattern
* T. SCL: Transposition scale semi-tones (Chromatic), Major or Minor scale
* T. ST: Transposition steps; intervals to transpose on each repetition. Zero gives no transpostion, just repeats the arpeggio
* LEN: Number of repetitions
* CLK: Input clock for the arpeggio
* TRIG: Input gate to trigger the sequence
* FIRE: One-shot trigger of the sequence
* LOCK: Lock the pitches, SEQ and ARP setting, including the randomised notes

* OUT: Output sequenced note (1V/OCT)
* GATE: Output gate fired for each sequenced note
* EOC: Output gate fired when a cycle ends
* EOS: Output gate fired when the whole series of cycles is finished

## Arpeggiator MK.I

Need some more predictable variety in your patches? Why not try the Arpeggiator from Amalgamated Harmonics? Guaranteed 17.5% more music per hour.

This module is a great companion to the Progress chord sequencer.

An overview of how this module works:

* The Arpeggiator plays a sequence, composed on 1 or more arpeggios, each arpeggio consisting of up to 6 notes.
* At the bottom there are 6 inputs which represent up to 6 pitches (1V/OCT) which will played in an arpeggio 
* The ARP switch controls whether the pitch are played left-to-right (L-R), right-to-left (R-L) or a random selection of the pitches and selected (RND). In the RND position pitches can be repeated. Empty inputs are ignored.
* A arpeggio will cycle a number of times according to the STEPS input, which can be controlled by the knob or CV input that overrides the control
* Each subsequent arpeggio after the first will be shifted by the number of semi-tones controlled by the DIST input. The shift is either up or down depending on the setting of the SEQ switch; ASC shifts the arpeggio up, DSC shifts the arpeggio down and RND shifts the arpeggio up or down 50/50; in this position it is a random walk. Again, the knob can be used to set the value or a CV input used, which overrides the knob setting 
* A sequence is triggered from a gate on the TRIG input. If the FIRE button is pressed, the sequence is triggered. If there is nothing connected to TRIG, the sequence free-runs, advanced by the CLK input
* The sequence is... err... sequenced from the CLK input 
* The output pitch is on the OUT output (1V/OCT), with a gate fired on the GATE 
* When an arpeggio completes, a trigger is fired on the EOC output, and similarly when the whole sequence completes there is trigger on the EOS output. These triggers happen simultaneously with the last note of the arpeggio or sequence.
* The LOCK button locks the pitches, SEQ and ARP settings to the value in the current arpeggio, both within the running sequence and after. When unlocked the pitches will be scanned at the start of every cycle 

A small display shows the active STEPS and DIST in the currently active sequence, with the values being read from the inputs shown in square brackets. The active values of the SEQ and ARP parameters are also shown.

[[https://github.com/jhoar/AmalgamatedHarmonics/blob/master/doc/arp.jpg|alt=Arpeggiator]]

In summary:

* P1 - P6: Input pitches; these will be scanned left to right and form the notes to be played in each cycle. Empty inputs are ignored
* STEPS: Number of repetitions of a cycle (max 16), manual control or CV
* DIST: Number of semi-tones used for shifting pitches between arpeggio cycles (max 10), manual control or CV
* ARP: Scan the pitches left-to-right (L-R) or right-to-left (R-L), or a random selection of pitches  (RND)
* SEQ: Shifts the arpeggio up (ASC), down (DSC) or randonly up or down (RND)
* CLK: Input clock for the arpeggio
* TRIG: Input gate to trigger the sequence
* FIRE: One-shot trigger of the sequence
* LOCK: Lock the pitches, SEQ and ARP setting, including the randomised notes

* OUT: Output sequenced note (1V/OCT)
* GATE: Output gate fired for each sequenced note
* EOC: Output gate fired when a cycle ends
* EOS: Output gate fired when the whole series of cycles is finished


