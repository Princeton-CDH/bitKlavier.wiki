# Direct Preparation
1. reverse playback, with noteOff
1. start position, for forward or back
1. percentage or fixed offset

# Synchronic
1. cluster size modes
    1. currently resets clusterTime with every note, so default mode
    1. only reset clusterTime after clusterSize has passed
    1. no timer, once you reach clusterMin, start cluster
    1. velocity thresholding? or velocity ranging; min/max
2. cluster threshold
    1. set it by number of beats, instead of directly in ms (but still display ms)
        1. toggle on/off to have it track adaptive tempo or not...
3. have a noteOff sync mode that is exactly the same as firstNote/lastNote, but where noteOff messages control everything instead of noteOn msgs
    1. what to call it?
    1. also, would need "silent when keys down" toggle to reproduce original noteOff sync behavior
4. Reverse; 
    1. negative Note Length multiplier makes it go in reverse...
5. Redo the sync modes, 
    1. only three:
        1. first note
        1. last note
        1. note off
    1. parameter sync "beats-to-skip" field, so if this is:
        1. 0, then it's equivalent to "first note start" and "note off start" and "last note sync/start"
        1. 1, then it's equivalent to "first note sync" and "note off sync"
        1. NEW: could be greater than 1
        1. NEW: could be off... so parameter index would never get reset....
    1. setup preset reading to account for this
6. NEW: sync on/off flags
    1. can turn metronome syncing on/off (on by default; off, playing would just change the notes in the metronome)
    1. can turn parameter syncing on/off (on by default; off phasing of parameter indices would continue)
7. Played note length sets synchronic note length(s), in some way; perhaps sets note length pattern...
8. Played velocity history sets accent pattern....


# Global
	1. mute and solo buttons for layers and preparations
	2. global mixer for layers and preparations, with level meters
	3. functions in fields? so, enter a simple function to determine a sequence of, say, accent values, rather than setting them manually.... scripting of parameter fields, and across layers (so, tempo[layer0] = f*tempo[layer1], etc...
	4. https://ableton.github.io/link/


# Adaptive Tempo
	1. Exponential Moving Average
	2. range around current BPM
	3. metric filter


# Adaptive Tuning
	1. some version of the spring tuning, which i think is attractive


# GUI
	1. notation display: include cents offset from ET

