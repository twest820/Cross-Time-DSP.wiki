# How it Works
Cross Time DSP is a PowerShell module.  Unzip the [latest release](https://github.com/twest820/Cross-Time-DSP/releases) in your WindowsPowerShell\Modules folder so the files are in a WindowsPowerShell\Modules\CrossTimeDsp folder.  From PowerShell, do

    Import-Module CrossTimeDsp;
    Sync-Files -Config <path to configuration file> -Input <path to music files> -Output <desired location> -Verbose;

For more information see Get-Help Sync-Files, the comments in the ExampleConfig.xml file included with the release, and the [[user documentation|User Documentation]].

# Summary
Cross Time DSP implements conventional forward time IIR processing of music files as well as time reversed IIR.  Time reversal allows phase linearization at low frequencies via inverse allpass or other inverse filters at much lower CPU cost than FIR filters.  This makes Cross Time DSP useful in providing music to embedded audio systems which cannot support long FIR filters, such as MiniDSP's SigmaDSP and SHARC based offerings or Hypex's DLCP.  When running PCs long FIRs are computationally feasible and deploying filters designed in [rePhase](https://sourceforge.net/projects/rephase/) is convenient, though Cross Time DSP's one time processing is lower power and can be helpful when operating from batteries.

Time reversed IIR implementations running in plugins have to reverse short blocks of music to keep playback latency reasonable.  This introduces distortion as the phase corrections result in popping at block boundaries.  The lower the frequency the worse the pops, the higher the THD, and the greater the amount of CPU and latency required to mitigate the problem.  As a result, such real time time reversed IIR implementations are often less attractive than long FIR.  Cross Time DSP instead performs offline time reversed IIR.  This allows a single reverse time pass over the entire file and avoids the difficulties with blocks.  Computationally, this is about three orders of magnitude faster as an IIR biquad is comparable to a six tap FIR filter.  In comparison, low frequency FIR filters often require around 6000 taps at 44.1kHz sample rates and 13,000 at 96kHz.

# Features
* forward and reverse time processing
* full Bristow-Johnson biquad implementation, including allpass second order filters for phase linearizing pairs of biquads
* allpass first order filters for phase linearizing single biquads
* gain control for avoiding clipping from reversed time crest factor
* read and write 16 and 24 bit .wav files
* write FLAC files via flac.exe
* read FLAC files via flac.exe and metaflac.exe
* read MP3 files via lame.exe (metadata not supported as LAME doesn't offer a way to expose it)
* sync between input and output music libraries
* 64 bit floating point processing by default with a 32 bit fixed point option (64 bit accumulator)
