JJazzLab-X relies on the Netbeans platform which is a modular infrastructure. You'll find below the most important modules used in JJazzLab-X.

**ActiveSong** 
Manage the active song. JJazzLab-X can open several songs in parallel, but only the active one is allowed to send Midi data.

**BaseX** 
The Netbeans Layer file customizations (layer.xml) plus some generic actions customizations (save, edit, etc.).

**ChordLeadSheet**
The model for the chord leadsheet: the number of bars and a list of ChordLeadSheetItems : CLI_ChordSymbol (chord symbol at a given position) and CLI_Section (section name and time signatue at a given bar).

**CL_Editor**
The graphical editor for a ChordLeadSheet object.

**DefaultInstruments**
Manage the default instruments for each instrument type (drums, keyboard, etc.).

**FileDirectoryManager**
Manage the various files and directories used by JJazzLab-X.

**Harmony**
All the harmony related base classes, Note, Degree, TimeSignature, ChordSymbol, ChordType, Scale, etc.

**Midi**
General Midi related classes.

**MidiMix**
The model to store instruments and settings (e.g. which Midi bank/program change for the piano voice, which volume, reverb, transposition, etc.) used by a Song.

**MidiSynth**
The model to store instruments of a Midi sound module (e.g. a Yamaha MOXF8, a Roland sound canvas, etc.).

**MixConsole**
The graphical editor for a MidiMix object.

**MusicControl**
Control the music playback (start, pause, etc.).

**Rhythm**
The model for a rhythm (a style).

**RhythmDatabase**
Manage the available rhythms on the system.

**RhythmMusicGeneration**
ze

**popupmenuwindowmenupatch**
**quantizer**
**rhythm**
**rhythm.database**
**rhythmmusicgeneration**
**rhythms**
**song**
**songmanager**
**songstructure**
**ui.cl_editor**
**ui.flatcomponents**
**ui.itemrenderer**
**ui.mixconsole**
**ui.musiccontrolactions**
**ui.rl_editor**
**ui.rpteditor**
**ui.utilities**
**undomanager**
**xstream**
