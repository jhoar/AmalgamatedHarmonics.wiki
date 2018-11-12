Galaxy is a semi-random chord generator. The arms of the galaxy are chord qualities (i.e, Major, Minor, Major 7, etc). The stars in each arm are specific chords, starting with C close to the galactic centre and ascending chromatically to B at the edge of the galaxy.

This visualisation was inspired by a paper by Alexander Kachkaev et al ([[http://www.staff.city.ac.uk/~sa746/Kachkaev-et-al-2014-Visualising-Chord-Progressions.pdf]]).

[[https://github.com/jhoar/AmalgamatedHarmonics/blob/master/doc/galaxy.jpg|alt=Progress]]

The input at the centre of the galaxy receives a trigger; on triggering the currently selected chord moves up around the galaxy by up to 2 arms in either direction, and up or down the currently selected scale by up to two notes. The chord inversion is randomly selected each time from the root, 1st or 2nd inversion.

The root note of the scale is selected by the ROOT dial; C is selected with the dial turned to the far left, B at the far right. 

The pitches of the chord are output in the P1-P6 outputs. Since the chords outputted by the module consist of 3 or 4 notes, the 'Repeat Note' context menu entry which allows the user to iterate through how the module treats the 'empty' outputs. The notes of the chord are repeated started from the root note of the chord, either an octave lower, the same octave, an octave higher or randomly choosing octaves.

Release Notes:

- This module is the quite likely to evolve a lot in the future. It is not quite obvious how to make it useful and musical but not be (too) predictable. 
- Ignore the 'Scale' option. It's broken at the moment.
- The next version of the module with allow an input control on ROOT and provide some feedback on the note selected.
- The next version will add an input to control the root note and also add control via a mode a la Fifths and Fourths.
- At the moment the selection of inversions gives equal weight to all inversions, but probably will change to a 60/30/10 weighting (or 50/30/20 or whatever)


