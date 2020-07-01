[[https://github.com/jjazzboss/JJazzLab-X/blob/master/Graphics/RhythmPluginsArchitecture.png|alt=Rhythm Plugins Architecture]]

## RhythmProvider interface

Basically you just need to create your own module which provides an implementation of the `RhythmProvider` interface defined in the Rhythm module (`package org.jjazz.rhythm.spi`).

Your implementation must use the `@ServiceProvider` annotation so that the `RhythmDatabase` instance can automatically find it upon startup. The general Netbeans mechanism used is described [here](http://wiki.netbeans.org/DevFaqLookupDefault). 

When user needs to pick up a rhythm, the rhythm selection dialog shows the available `RhythmProvider` instances (e.g. "Yamaha style based generator") and their list of rhythms (e.g. "jazz", "pop", ...). 

The `RhythmProvider` implementation is responsible to provide:
* An `Info` object (name, description, author, version, uniqueId) 
* The list of built-in Rhythm objects provided by this implementation 
* The list of file-based `Rhythm` objects provided by this implementation
* An optional settings dialog to tune the rhythm generation by this object

**Example**: You can find a simple example of a `RhythmProvider` implementation in the `RhythmStubs` module (`package org.jjazz.rhythm.stubs`).

## The Rhythm and MusicGenerator interface

A `Rhythm` object describes a rhythm (name, for example "samba-fast", description, preferred tempo, ternary/binary feel, ...) and its features : time signature and `RhythmParameters` (e.g. "Variation", "Fill", "Complexity", etc.). 

The `RhythmParameters` are the *control knobs* given to the user so he can modulate the rhythm for each song part. There are ready-to-use classes to quickly define your `RhythmParameters`. If you use them the framework will automatically propose the relevant UI widget in the Song Structure Editor. But if you want you can define your own UI widgets.

These JJazzLab-X will automatically takes care of proposing UI editors for your `RhythmParameters`

Usually the `RhythmParameters` The JJazzLab-X infrastructure will 



The rhythm generation engine itself (the algorithm) is provided via a `MusicGenerator` object which must be put in the lookup of the Rhythm object. The general Netbeans lookup mechanism used is described [here](http://wiki.netbeans.org/DevFaqLookup).

The `MusicGenerator` interface is defined in the `RhythmMusicGeneration` module (`package org.jjazz.rhythmmusicgeneration`).

When user presses the Play button for a given song, JJazzLab-X will prepare all the context data, retrieve the MusicGenerator implementation of the selected rhythm, pass it the context data, wait for the music data to be returned, build the Midi sequence from the music data taking into account the playback settings, then start the sequence.








