The Progress module is a chord sequencer. 

[[https://github.com/jhoar/AmalgamatedHarmonics/blob/master/doc/progress.jpg|alt=Progress]]

It is derived from the SEQ3 sequencer, so many of the basic functions work identically to SEQ3. If you are not familiar with the way that SEQ3 works (unlikely), now it the time to find out, because I am not going to explain that her, rather focus on the new function of Progress.

It has two basic modes of operation: Chord Mode and Mode Mode. If there is nothing plugged into the Root and Mode inputs, it work is Chord mode, and the three rows of dials select the root node of the chord for each step, the chord itself and the inversion of the chord (1st and 2nd inversions are supported). The chord set for each step can be seen on the display to the right of the module. If the inversion is selected, it is indicated in parentheses.

The next row down are the standard step controls of SEQ3, but in Progress, these are initialised to 'On' by default.

Below that are the individual gate outputs and the master gate output, which has been moved from the upper part of the module. In Progress, the gates default to 'CONTINUOUS' mode, but this can be altered through the context menu.

The chords themselves are sent out through the outputs in the top right; there are six outputs, which is conveniently the same number of inputs to the Arpeggiator module... For chords with less than six notes, the empty 'slots' are filled with repeats of the chord, starting at the lowest note (which might or might not be the tonic note, depending on the inversion).

In Mode Mode, the module gets the root note from the ROOT input. Rather than selecting root notes, you select scale degrees (I-VII) and Progress uses the MODE input to determine whether the chord quality is major, minor or diminished and to determine the available chords. As you sweep through the modes or root notes, you'll probably see the chord set change, which is due to the chord quality for that scale degree changing depending on the root note or mode.

In Mode Mode, the root note and mode is display on the right hand side, at the scale degree (I-VII, major, minor or diminished) selected for each row displayed in square brackets.

## List of Chords

Progress supports a fair number of chord; here is the full list in the order in which they can be found. Note that in Mode Mode, the quality is already determined, so the chords available are limited to the Major (1 - 70), Minor (71 - 90) or Diminished (91 - 98) chord sets.

1.	M	
2.	M♯5
3.	M♯5add9	
4.	M13
5.	M6
6.	M6♯11
7.	M6/9
8.	M6/9♯11	
9.	M7♯11
10.	M7♯5
11.	M7♯5sus4	
12.	M7♯9♯11	
13.	M7add13	
14.	M7♭5
15.	M7♭6
16.	M7♭9
17.	M7sus4	
18.	M9
19.	M9♯11
20.	M9♯5
21.	M9♯5sus4	
22.	M9♭5
23.	M9sus4	
24.	Madd9
25.	Maj7
26.	M♭5
27.	M♭6
28.	Msus2
29.	Msus4
30.	Madd♭9	
31.	7	
32.	9	
33.	11
34.	13
35.	11♭9
36.	13♯9
37.	13♭5
38.	13♭9
39.	13no5
40.	13sus4	
41.	69♯11
42.	7♯11
43.	7♯11♭13	
44.	7♯5
45.	7♯5♯9
46.	7♯5♭9
47.	7♯5♭9♯11	
48.	7♯5sus4	
49.	7♯9
50.	7♯9♯11	
51.	7♯9♭13	
52.	7add6
53.	7♭13
54.	7♭5
55.	7♭6
56.	7♭9
57.	7♭9♯11	
58.	7♭9♯9
59.	7♭9♭13	
60.	7no5
61.	7sus4
62.	7sus4♭9	
63.	7sus4♭9♭13
64.	9♯11
65.	9♯5
66.	9♯5♯11	
67.	9♭13
68.	9♭5
69.	9no5
70.	9sus4
71.	m	
72.	m♯5
73.	m11
74.	m11A5
75.	m11♭5
76.	m6
77.	m69
78.	m7
79.	m7♯5
80.	m7add11	
81.	m7♭5
82.	m9
83.	♯5
84.	m9♭5
85.	mMaj7
86.	mMaj7♭6	
87.	mM9
88.	mM9♭6
89.	m♭6M7
90.	m♭6♭9
91.	dim
92.	dim7
93.	dim7M7	
94.	dimM7
95.	sus24
96.	augadd♯9	
97.	madd4
98.	madd9.	