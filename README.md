# html-audio-matcher
An audio matcher in an html.

You select a singular reference file, and one/multiple files/a singular folder.

#### How does it work? (beta)
1. Your browser knows how to decode audio files, the html uses that.
2. It converts the channels to mono
3. It resamples audio to 11.025 Hz
4. It calculates SHA-256 hashes

What does it match?
-Chroma
-Spectrum
-FFT
-Loudness envelope alignment
-Waveform-based offset alignment
