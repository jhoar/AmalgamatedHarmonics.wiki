This module is an implementation of the Circle of Fifths, intended to help drive the Progress and Scale Quantizer modules.

[[https://github.com/jhoar/AmalgamatedHarmonics/blob/master/doc/Circle.png|alt=Fifths and Fourths]]

The module has a ROOT and MODE input and dials, and output the ROOT and MODE to drive other modules such as the Progress and Scale Quantizer modules.

The selected root note and module are displayed above; the base note in the circle of fifths is shown in red.

At the top of the module are the ROTL (ROTate Left) and ROTR (ROTate Right) inputs; when the module receives an trigger on these inputs, the current position on the circle is moved left (anticlockwise) or right (clockwise) and the ROOT output changes accordingly. If a trigger in received in both the ROTL and ROTR inputs, the position is reset to the base position.

The ROOT inputs and outputs have two modes, V/Oct or Classic. In V/Oct mode the normal 1V/Oct scaling is used. In Classic mode, the scaling is 1V/Note. This is selectable through the context menu.

The module can be switched in Chromatic mode through the right-button context menu. In this mode, the ROOT input is interpreted as the standard 1V/OCT.