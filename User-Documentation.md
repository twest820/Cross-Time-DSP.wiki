# The Basics
Cross Time DSP is currently a command line application. To use it, edit CrossTimeDsp.exe.config with any text editor to tell it what to do and then invoke CrossTime.exe from a command window. The XML comments in CrossTimeDsp.exe.config explain the file's format. The provided config file has reasonable defaults and some example filters. When invoked from the command line CrossTimeDsp.exe dumps its use syntax like any other program.

# Music Libraries
Cross Time DSP has no particular preferences about where it reads input files from or where it writes its output files.  When converting just a few tracks to try out Cross Time DSP it doesn't really matter where you put them.  When processing many tracks it's suggested to send Cross Time DSP's output to a directory someplace outside of the library.  This makes it easier to manage the original and modified tracks, simplifying copying or burning the output tracks and avoiding the need to select between different versions of the track in your media player.

# Metadata and Tags
Cross Time DSP copies the metadata its input files contain about a track's artist, name, and so on to its output files.  Media players have a way of storing such tags separately from the tracks themselves and often don't embed the metadata looked up when ripping the track or entered by hand when converting the files to another format either.  The result is Cross Time DSP usually has no track metadata available from its input file and therefore doesn't put anything in its output.  If this works for you, great.  If your metadata's stored externally it's assumed that you've arranged for the cuesheets or such to flow over to Cross Time DSP's output as needed.

If you prefer to store metadata in the tracks' files then you should be good to go if the files are already in an encoding supported by Cross Time DSP.  If you need to transcode them then you'll want to ensure whatever tool you're using for the transcoding propagates the metadata.

# FLAC Support
Cross Time DSP does not directly include FLAC or MP3 support.  To use FLAC or MP3 files you must download and install the standard FLAC distribution or Lame MP3 library.  Details of how to set Cross Time DSP up to use FLAC are given in CrossTimeDsp.exe.config.

# Specifying Inverse Allpass Filters
The table below provides reasonable starting points for most situations.  It is recommended to measure the phase response of your playback system and identify the optimum corrections to apply.

|case|inverse allpass correction to put in CrossTimeDsp.exe.config |
|---|---|
|sealed bass|&lt;firstOrder timeDirection="Reverse" type="Allpass" f0="&lt;corner frequency of bass rolloff&gt;" /&gt;|
|ported bass|&lt;biquad timeDirection="Reverse" type="Allpass" f0="&lt;port tuning frequency&gt;" q="0.7071" /&gt;|
|LR2 crossover|&lt;firstOrder timeDirection="Reverse" type="Allpass" f0="&lt;crossover frequency&gt;" /&gt;|
|LR4 crossover|&lt;biquad timeDirection="Reverse" type="Allpass" f0="&lt;crossover frequency&gt;" q="0.7071" /&gt;|
|LR6 crossover|&lt;biquad timeDirection="Reverse" type="Allpass" f0="&lt;crossover frequency&gt;" q="1.0" /&gt;<br />&lt;firstOrder timeDirection="Reverse" type="Allpass" f0="&lt;crossover frequency&gt;" /&gt;|
|LR8 crossover|&lt;biquad timeDirection="Reverse" type="Allpass" f0="&lt;crossover frequency&gt;" q="0.54" /&gt;<br />&lt;biquad timeDirection="Reverse" type="Allpass" f0="&lt;crossover frequency&gt;" q="1.34" /&gt;
|dipole|&lt;biquad timeDirection="Reverse" type="Allpass" f0="&lt;center of peaking filter&gt;" q="0.7071" /&gt;|