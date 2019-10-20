Basically you just need to provide an implementation of the `RhythmProvider` interface defined in the Rhythm module (`package org.jjazz.rhythm.spi`).

Your implementation must use the `@ServiceProvider` annotation so that JJazzLab-X can automatically find it. When user needs to pick up a rhythm, the rhythm selection dialog shows the available RhythmProvider instances (e.g. "Yamaha style based generator") and the list of rhythms it provides (e.g. "jazz", "pop", ...). The general Netbeans mechanism used is described [here](http://wiki.netbeans.org/DevFaqLookupDefault).

The RhythmProvider implementation is responsible to provide:
* An Info object (name, description, etc.) 
* The list of built-in Rhythm objects provided by the object 
* The list of file-based Rhythm objects provided by the object
* An optional settings dialog to tune the rhythm generation by this object







