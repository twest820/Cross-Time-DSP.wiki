# Music Libraries
Cross Time DSP has no particular preferences about where it reads input files from or where it writes its output files.  When converting just a few tracks to try out Cross Time DSP it doesn't really matter where you put them.  When processing many tracks it's suggested to send Cross Time DSP's output to a directory someplace outside of the library.  This makes it easier to manage the original and modified tracks, simplifying copying or burning the output tracks and avoiding the need to select between different versions of the track in your media player.

# Metadata and Tags
Cross Time DSP copies the tags from the files it reads to the files it writes.  If your tags are stored elsewhere Cross Time DSP doesn't know about them and you'll need to make your own arrangements to propagate them.  Not all media players are good about placing tags in music files and updating files when tags are edited.  So if the input file looks fine but tags are missing from Cross Time DSP's output check that the input really is fine.  Often it's easiest to use a dedicated tag management tool to update files, such as [Mp3tag](http://www.mp3tag.de/en/) (which, despite its name, supports most audio file formats).

# Supported Audio Codecs
Cross Time DSP can, in principle, read and write any audio file format supported by Windows Media Foundation.  This includes most common formats, ALAC (.m4a), FLAC (.flac), MP3 (.mp3), WMA lossless (.wma, also used for lossy encodings), and Wave (.wav) among them.  Cross Time DSP is, however, a low priority project for the author and testing is limited to FLAC and Wave in stereo formats, primarily 16 and 24 bit.

# Specifying Inverse Allpass Filters for Phase Linearization
The table below provides a cookbook for most linearization needs; the [[phase linearization|Phase Linearization]] wiki page provides background on why inverse allpass filters are a common choice.  If you cam measure the phase response of your playback system that's often helpful in identifying the optimum corrections to apply.

|what to correct|inverse allpass correction to put in Cross Time DSP's config file|
|---|---|
|sealed bass|&lt;firstOrder timeDirection="Reverse" type="Allpass" f0="&lt;corner frequency of bass rolloff&gt;" /&gt;|
|ported bass|&lt;biquad timeDirection="Reverse" type="Allpass" f0="&lt;port tuning frequency&gt;" q="0.7071" /&gt;|
|LR2 crossover|&lt;firstOrder timeDirection="Reverse" type="Allpass" f0="&lt;crossover frequency&gt;" /&gt;|
|LR4 crossover|&lt;biquad timeDirection="Reverse" type="Allpass" f0="&lt;crossover frequency&gt;" q="0.7071" /&gt;|
|LR6 crossover|&lt;biquad timeDirection="Reverse" type="Allpass" f0="&lt;crossover frequency&gt;" q="1.0" /&gt;<br />&lt;firstOrder timeDirection="Reverse" type="Allpass" f0="&lt;crossover frequency&gt;" /&gt;|
|LR8 crossover|&lt;biquad timeDirection="Reverse" type="Allpass" f0="&lt;crossover frequency&gt;" q="0.54" /&gt;<br />&lt;biquad timeDirection="Reverse" type="Allpass" f0="&lt;crossover frequency&gt;" q="1.34" /&gt;
|dipole|&lt;biquad timeDirection="Reverse" type="Allpass" f0="&lt;center of peaking filter&gt;" q="0.7071" /&gt;|