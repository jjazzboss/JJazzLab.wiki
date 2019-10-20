Basically you need to provide an implementation of the RhythmProvider interface defined in the Rhythm module (package org.jjazz.rhythm.spi).

Your implementation must use the @ServiceProvider annotation so that JJazzLab-X can automatically find it and make it available to the user (it appears in the rhythm selection dialogs). The general Netbeans mechanism used is described [here](http://wiki.netbeans.org/DevFaqLookupDefault).


