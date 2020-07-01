[[https://github.com/jjazzboss/JJazzLab-X/blob/master/Graphics/RhythmPluginsArchitecture.png|alt=Rhythm Plugins Architecture]]

## Architecture

So you'd like to be able to generate your own backings tracks ? You need to develop a *rhythm generation engine*. 


From a developer's perspective, the main API you'll be using are found in the Rhyhtm and the RhythmMusicGeneration modules.

## The `RhythmProvider` interface

Basically you just need to create your own module which provides an implementation of the `RhythmProvider` interface defined in the Rhythm module (`package org.jjazz.rhythm.spi`).

Your implementation must use the `@ServiceProvider` annotation so that the `RhythmDatabase` instance can automatically find it upon startup. The general Netbeans mechanism used is described [here](http://wiki.netbeans.org/DevFaqLookupDefault). 

When user needs to pick up a rhythm, the rhythm selection dialog shows the available `RhythmProvider` instances (e.g. "Yamaha style based generator") and their list of rhythms (e.g. "jazz", "pop", ...). 

The `RhythmProvider` implementation is responsible to provide:
* An `Info` object (name, description, author, version, uniqueId) 
* The list of built-in `Rhythm` objects provided by this implementation 
* The list of file-based `Rhythm` objects provided by this implementation
* An optional settings dialog to tune the rhythm generation by this object

**Example**: You can find a simple example of a `RhythmProvider` implementation in the `RhythmStubs` module (`package org.jjazz.rhythm.stubs`).

## The `Rhythm` interface

A `Rhythm` object describes... a rhythm !

- name, for example "samba-fast"
- description
- time signature
- preferred tempo
- feel : ternary/binary 
- etc...

## The `RhythmParameter` interface

A rhythm also defines `RhythmParameters`, such as "Variation", "Fill", or "Complexity".

The `RhythmParameters` are the *control knobs* given to the user so he can modulate the rhythm for each song part. You see them in the Song Structure Editor, for each Song Part. 

There are ready-to-use classes to quickly define your `RhythmParameters` depending on its type (a boolean value, one value amongst a set of values, etc). When used the framework will automatically show the relevant UI widget in the Song Structure Editor. You can also define your own UI widgets if you prefer.

## The `MusicGenerator` interface

The rhythm generation engine itself (the algorithm) is provided via a `MusicGenerator` object which must be put in the lookup of the Rhythm object. The general Netbeans lookup mechanism used is described [here](http://wiki.netbeans.org/DevFaqLookup).

The `MusicGenerator` interface is defined in the `RhythmMusicGeneration` module (`package org.jjazz.rhythmmusicgeneration`).

When user presses the Play button for a given song, JJazzLab-X will prepare all the context data, retrieve the MusicGenerator implementation of the selected rhythm, pass it the context data, wait for the music data to be returned, build the Midi sequence from the music data taking into account the playback settings, then start the sequence.








