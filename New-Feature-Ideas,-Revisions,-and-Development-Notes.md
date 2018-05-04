# General

# Development Notes

# Direct Preparation

# Synchronic
## scripting
- in transpositions, for example: r(3, [0, 12 -12]) will repeat 0/12/-12 3 times, and then go on to whatever follows. display could show those 3 values, loop them (and perhaps bracket in some way to show grouping).
- in beat length multipliers, for example: e(7,12) would generate the Euclidean rhythm ([Toussaint](http://cgm.cs.mcgill.ca/~godfried/publications/banff.pdf)) [2 1 2 2 1 2 2]. Would be nice to generalize this function so you could set a range for output values and use it for any parameter (accents, for instance); e(7,12,0.5,-1) would generate [0.5 -1, 0.5 0.5 -1 0.5 0.5]. [Javascript code for this algorithm.](https://gist.github.com/withakay/1286731)
- in transposition, ha(60, [0,4,7]) would harmonize middle C with a major chord (harmonize absolute) whereas hr(60, [0,4,7]) would harmonize ALL C's with a major chord (harmonize rotate)
- etc...

# Nostalgic

# Global
1. https://ableton.github.io/link/



# Adaptive Tempo
1. Exponential Moving Average
1. range around current BPM
1. metric filter


# Tuning
1. adaptive tuning: some version of the spring tuning, which i think is attractive
-- prototyping in js with Aatish, using Toxiclib: https://github.com/hapticdata/toxiclibsjs.
-- port to C++ or try to embed js?
2. non-octave delimited custom tunings; anything other than 12 -- any size input custom scale, up to 88. or 61:-2
3. absolute tuning; each key can be assigned an offset, relative to given tuning/fundamental

# GUI


# Sounds


# Modification Maps


# New Preparations or Meta-preparations
1. Blendrónic
2. Pitch structure meta-prep
    1. harmonizer
    1. "inversion" prep
    2. Essl and related algorithmic pitch work
    3. music21 link?
    4. traps
3. Sequencer idea

# Preparations In General
1. export/import individual preparations