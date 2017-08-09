# General
1.  online forum for sharing galleries, preparations, perhaps with demo sound files; can CDH help?

# Development Notes
### standalone titlebar configuration
in order to over-ride the native JUCE titlebar in the standalone, add this line:

`mainWindow->setUsingNativeTitleBar(true);`

to juce_StandaloneFilterApp.cpp::initialise()

BUT, if we do this, we have to move the Options button functionality elsewhere, probably to a pulldown menu. might cause other problems, cross-platform, dunno

### component refocus fix in JUCE source
added `&& prevFocused->isShowing()` to this line:

`if (prevFocused != nullptr && prevFocused->isShowing())`

in `modalStateFinished (int result)` in juce_PopupMenu.cpp

seems to fix a crash when clicking in Construction area while a menu is open in Overtop
will need to check this with future JUCE versions

### open Alert on Quit when gallery is dirty
needed to modify JUCE source to do this, as follows:

juce_AudioProcessor.h, add public pure virtual functions to AudioProcessor:

    `virtual void saveOnClose() = 0;
    virtual bool isDirty() = 0;`

then, in juce_StandaloneFilterApp.cpp, add the following to systemRequestedQuit():

    'if(mainWindow->getAudioProcessor()->isDirty())
        {
            int saveBeforeQuit = AlertWindow::showOkCancelBox (AlertWindow::QuestionIcon,
                                                               "The current gallery has changed!",
                                                               "do you want to save it before quitting?",
                                                               "Yes!",
                                                               "Nope",
                                                               0,
                                                               //ModalCallbackFunction::forComponent (alertBoxResultChosen, this)
                                                               nullptr);
            DBG("BK systemRequestedQuit()");
            
            if(saveBeforeQuit == 1) mainWindow->getAudioProcessor()->saveOnClose();
        }'

in juce_StandaloneFilterWindow.h, add a similar chunk of code to function closeButtonPressed()

    `if(pluginHolder->processor->isDirty())
        {
            int saveBeforeQuit = AlertWindow::showOkCancelBox (AlertWindow::QuestionIcon,
                                                               "The current gallery has changed!",
                                                               "do you want to save it before quitting?",
                                                               "Yes!",
                                                               "Nope",
                                                               0,
                                                               //ModalCallbackFunction::forComponent (alertBoxResultChosen, this)
                                                               nullptr);
            DBG("BK closeButtonPressed()");
            if(saveBeforeQuit == 1) pluginHolder->processor->saveOnClose();
        }`

Finally, in our own PluginProcessor.h, override the following two public functions in BKAudioProcessor

    `void saveOnClose() override
    {
        DBG("SAVE ON CLOSE CALLED");
        saveGallery();
    }
    

    bool isDirty() override
    {
        return gallery->isGalleryDirty();
    }`

# Direct Preparation
1. have Sustain Length param, as we do in Synchronic
    1. could then do reverse, easily
1. reverse playback, with noteOff
1. start position, for forward or back
1. percentage or fixed offset

# Synchronic
1. release-velocity sets Synchronic velocity option; think of the last two measures of Etude #1
1. be able to feed output of Synchronic into Keymap
1. envelope shaping, lots of possibilities
1. cluster size modes
    1. currently resets clusterTime with every note, so default mode
    1. only reset clusterTime after clusterSize has passed
    1. no timer, once you reach clusterMin, start cluster
    1. velocity thresholding? or velocity ranging; min/max
2. cluster threshold
    1. set it by number of beats, instead of directly in ms (but still display ms)
        1. toggle on/off to have it track adaptive tempo or not...
5. Redo the sync modes, 
    1. only two choices:
        1. first note or last note
        1. noteOn or noteOff
    1. parameter sync "beats-to-skip" field, so if this is:
        1. 0, then it's equivalent to "first note start" and "note off start" and "last note sync/start"
        1. 1, then it's equivalent to "first note sync" and "note off sync"
        1. NEW: could be greater than 1
        1. NEW: could be off... so parameter index would never get reset....
    1. also, would need "silent when keys down" toggle to reproduce original noteOff sync behavior
        1. which could also now be used in noteOn mode, which is interesting
    1. setup preset reading to account for this
6. NEW: sync on/off flags
    1. can turn metronome syncing on/off (on by default; off, playing would just change the notes in the metronome)
    1. can turn parameter syncing on/off (on by default; off phasing of parameter indices would continue)
7. Played note length sets synchronic note length(s), in some way; perhaps sets note length pattern...
8. Played velocity history sets accent pattern....
4. Reverse; 
    1. negative Note Length multiplier makes it go in reverse... DONE
1. Possibly have "end transposition" and curvature" as proposed for Nostalgic

# Nostalgic
1. envelope shaping, lots of possibilities
1. have "end transposition" value to enable pitch gliss up or down; 0 by default
    1. with it, have "curvature" value: =1 => linear; >1 => concave; <1 => convex, using same curvature functions from cyclotron and others 
    1. could specify in transposition field, something like this: 0<2>1, so would transpose up by 1 half-step with curvature 2
    1. or 0=>1[2] for the same behavior, or just 0=>1 which implies default curvature of 1
    1. or 0=2>1, 0=0.5>1

# Global
1. scripting.
    1. functions in fields? 
        1. so, enter a simple function to determine a sequence of, say, accent values, rather than setting them manually.... scripting of parameter fields, and across layers (so, tempo[layer0] = f*tempo[layer1], etc...
    2. imagine a harmonizer: script within Direct that made transposition choices based on incoming notes. 
1. https://ableton.github.io/link/
1. decouple keymap from preparation... create layer configuration, edit windows for preparations
1. copy/paste preparations and keymaps
1. menus of preparations and components


# Adaptive Tempo
1. Exponential Moving Average
1. range around current BPM
1. metric filter


# Tuning
1. adaptive tuning: some version of the spring tuning, which i think is attractive
2. non-octave delimited custom tunings; anything other than 12 -- any size input custom scale, up to 88. or 61:-2
3. absolute tuning; each key can be assigned an offset, relative to given tuning/fundamental

# GUI
1. notation display: include cents offset from ET

# Sounds
1. harpsichord (i have a good open source library)
2. steel drums! (we have done the recording for a very nice sample library, with Josh; needs editing, etc...)
3. organ (we have also done a good recording of the pump organ we have; needs editing)
4. clavichord (complicated! what to do with aftertouch and so on)
5. any way to allow users to import their own libraries, given specifications?
    1. could use the SFZ format: https://en.m.wikipedia.org/wiki/SFZ_(file_format)
6. have user sample sets associated with Direct preparation definitions 

# Modification Maps
1. if a modification map is simply replacing one preparation with another, we could either:
    1. have it be a dead-end, once the replacement is made, that keymap won't make further changes
    2. have it loop, where that keymap will swap back and forth between the original and the modified
2. or, we could have several preparations in a sequence that the keymap moves between, either looping, reversing, or stopping once it gets to the last modified preparation.
3. once we have scripting, scripted changes could continue iteratively, even if we reach the last preparation in a sequence, or it could stop as well; so, for example: tuning fundamental [7 2 0] would iterate through fundamentals each time activated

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
1. reset keymap; every preparation has a keymap that resets active to static -- enables, for one, resetting of adaptive tuning and tempo multipliers, but any other mods as well