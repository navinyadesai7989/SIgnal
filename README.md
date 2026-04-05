README.md — Audio Signal Recovery using Signal Processing
🕸️ Problem Statement

An audio signal was transmitted through a noisy and distorted channel, resulting in a corrupted waveform. The objective was to recover the original signal using signal processing techniques such as FFT analysis, filtering, and demodulation.

The challenge required understanding the transformations applied to the signal and reversing them step-by-step.

🧠 Approach Overview

The recovery process was divided into four stages:

Signal Inspection (Time & Frequency Domain)
Frequency Shift Correction (Demodulation)
Noise Removal (Filtering)
Phase Correction
⚙️ Tools Used
Python
NumPy
SciPy
Matplotlib
📊 Stage 1 — Understanding the Signal
The corrupted signal was loaded and converted to floating-point format.
FFT was computed to analyze frequency distribution.
🔍 Observation:
The signal energy was not in the expected 0–4000 Hz range.
Instead, it was shifted to a higher frequency band.
📌 Inference:

The signal was modulated (frequency shifted) during transmission.

📡 Stage 2 — Demodulation

To bring the signal back to baseband, we multiplied it by a cosine wave:

𝑥
(
𝑡
)
⋅
cos
⁡
(
2
𝜋
𝑓
𝑐
𝑡
)
x(t)⋅cos(2πf
c
	​

t)

Where:

𝑓
𝑐
=
7300
 
Hz
f
c
	​

=7300Hz (identified from FFT)

Then, a low-pass filter (cutoff = 4000 Hz) was applied.

🔍 Result:
Signal energy moved back to the speech range
FFT showed correct distribution but with unwanted spikes
🧹 Stage 3 — Noise Removal

FFT revealed sharp narrow peaks at:

1200 Hz
2200 Hz

These are not typical of natural speech and indicate interference.

🔧 Solution:

Applied notch filters at these frequencies.

🔍 Result:
Cleaned spectrum
Noise significantly reduced
Signal became more intelligible
⚠️ Stage 4 — Phase Correction

Even after filtering, the audio sounded slightly distorted.

🔍 Insight:

A signal consists of:

Amplitude
Frequency
Phase

Incorrect demodulation can introduce phase distortion.
