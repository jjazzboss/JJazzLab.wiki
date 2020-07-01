## [Song](https://github.com/jjazzboss/JJazzLab-X/blob/master/Song/src/org/jjazz/song/api/Song.java)

A `Song` object is mainly composed a [ChordLeadSheet](https://github.com/jjazzboss/JJazzLab-X/blob/master/ChordLeadSheet/src/org/jjazz/leadsheet/chordleadsheet/api/ChordLeadSheet.java) and a [SongStructure](https://github.com/jjazzboss/JJazzLab-X/blob/master/SongStructure/src/org/jjazz/songstructure/api/SongStructure.java)).

The `ChordLeadSheet` object is the model of the Chord Leadshet Editor. It holds the sections and the chord symbols.

The `SongStructure` object is the model of the Song Structure Editor. It holds the [SongParts](https://github.com/jjazzboss/JJazzLab-X/blob/master/SongStructure/src/org/jjazz/songstructure/api/SongPart.java), each one being linked to a parent section, and each one defining a set of `RhythmParameter` values.

