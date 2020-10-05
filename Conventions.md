
Proposed conventions for sample sets.  Conventions like these will allow a script to collect all the sample sets into a single GM sfz.  It could create two: one .wav and one .flac.  Also, we could have Aria and non-Aria versions, for portability.

# Conventions for sample sets

For each sample set, named X, create:
* A folder X containing samples.  Ideally, name it to identify the source, but for mixed source, just pick a name or use the GM name.
* An X.sfz file using "default_path=X".  X and X.sfz will both be in the main directory (possibly "samplesets" in GitHub).
* Each X.sfz begins with name and licensing info, e.g.:

```
// GM Clean Guitar
// Snowkiss Guitar samples kindly provided by DSmolken
// License: Creative Commons CC0
// mapped & looped by jlearman
```

The format of these comments may vary as needed; the script won't care.

The SFZ file should have no <global> or <master> sections.  It should begin with any opcodes that would normally be global or master, followed by a <control> section specifying the default path, followed by any number of <group> and <region> sections.

Ideally, <group> and <region> sections are on one line, but I doubt the script will care about this.

The script will be controlled by a master menu file with a format something like this:
```
# bank | prog | vol | sfzfile | gm-name | sf-name
# where bank & prog are 1-based as per spec, but will be 0-based in the SFZ file
0 |   1 |  0 | SalamanderGrand.sfz      | Acoustic Grand Piano          | Salamander Grand
0 |   2 |  0 | VCSL-YamahaUpright.sfz   | Bright Acoustic Piano         | VCSL Yamaha Upright
0 |   3 |  0 | GSullivan-CP80.sfz       | Electric Grand Piano          | Greg Sullivan Yamaha CP80
0 |   5 |  0 | jRhodes.sfz              | Electric Piano 1              | jRhodes
0 |  26 |  0 | jMartin.sfz              | Acoustic Guitar (steel)       | jMartin HD28
0 |  28 |  0 | SnowkissGuitar.sfz       | Electric Guitar (clean)       | dSmolken Snowkiss Guitar
```
This will build a GM.sfz file with the following properties:
* global_name will be set to "Discord GM" or whatever we choose
* master_name will be set to "bank:prog - <gm-name> - <sf-name>

So, when using the Aria player (or any player that supports those opcodes) we will see the GM name and sample set name.  The sample set name is intended to give credit where credit is due, by using a name that can be googled to find the source for anyone who's interested.  Or something like that.

We may need to vary from this for the drum kit sample sets, as programming is trickier for those.
Note that a sample set may use samples from another sample set.  For example, we could use Yamaha Upright samples detuned and doubled to create the Honky Tonk set.

The script will also build a "debug" version of GM.sfz that uses sequential program numbers, just to simplify comparing (not having to remember program numbers and scrolling from the controller keyboard's scroll wheel.)  That'll make it easier for me to compare volume and dynamics between sample sets.

We can add columns to the above if we need to.

# Melodic Instruments: Sample filename conventions

No convention established yet.  Samples imported from other sources will usually retain the original names.

# Drum kits: Sample filename conventions

*source*\_*instrument*\_*number*.*format*

where
* *source* identifies the sample source (e.g., erk, vs, unru)
* *instrument* (e.g., snare, hihat, kick)
* *number* is a number for the velocity or other purpose