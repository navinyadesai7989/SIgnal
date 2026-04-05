# Signal Recovery Report — corrupted.wav

## Tools Used
- Python 3 · NumPy · SciPy · Matplotlib

---

## Stage 1 — Understanding What We Received

**Observation:** The file is a 16-bit mono WAV at 44 100 Hz, 2.276 s long.

**Time domain (Plot 1):** The waveform oscillates between ±32 767 — a full-range signal, not silence and not clipped.  
No obvious silence gaps or anomalies are visible in the time domain alone.

**FFT (Plot 2):** This is where things become clear immediately:

| Band | Energy fraction |
|------|----------------|
| 0 – 4 000 Hz  | 4.8 % |
| 4 000 – 10 000 Hz | **72.8 %** |
| 10 000 – 22 050 Hz | 21.4 % |

Normal speech energy sits almost entirely in 0 – 4 000 Hz.  
Here the bulk of the energy is **shifted up** to 4 000 – 10 000 Hz.

Five sharp, narrow spikes stand out above the noise floor:

| Spike (Hz) | Magnitude |
|-----------|----------|
| 3 200 | −11 dB |
| 6 100 | −14 dB |
| **7 300** | **0 dB** (dominant) |
| 9 500 | −16 dB |
| 13 800 | −5 dB |

**Conclusion:** The signal has been AM-modulated onto a carrier — and tonal sinusoids have been added.

---

## Stage 2 — Frequency Shift: AM Demodulation

**What happened:** The original speech was modulated onto a carrier tone using DSB-AM (Double-Sideband Amplitude Modulation). The carrier is the dominant spike at **7 300 Hz** (0 dB, strongest peak). Under DSB-AM, a speech band of 0 – 4 000 Hz appears mirrored around fc:

- Lower sideband: 7 300 − 4 000 = **3 300 Hz** up to 7 300 Hz  
- Upper sideband: 7 300 Hz up to 7 300 + 4 000 = **11 300 Hz**  

This matches the observed 4 000 – 10 000 Hz energy concentration.

The spurious peaks at 3 200, 6 100, 9 500, 13 800 Hz are the **tonal sinusoids also modulated** by the same carrier (they appear at fc ± f_tone):

- 7 300 − 4 100 = 3 200 Hz ✓  
- 7 300 − 1 200 = 6 100 Hz ✓  
- 7 300 + 2 200 = 9 500 Hz ✓  
- 7 300 + 6 500 = 13 800 Hz ✓  

**Technique:** Coherent demodulation — multiply the signal by cos(2π · 7300 · t), then apply an 8th-order Butterworth low-pass filter at 4 500 Hz.

    demod = data × cos(2π · fc · t)        # shift spectrum down by fc
    demod = LPF(demod, cutoff=4500 Hz)     # retain only the baseband

After this step, **98.8 %** of the signal energy is in the 0 – 4 000 Hz speech band.

**Intermediate plots (Plot 3a–c):** show the corrupted FFT, the intermediate post-multiplication spectrum (symmetric lobes at ±fc and baseband), and the final demodulated FFT with clean speech content at 0 – 4 kHz.

---

## Stage 3 — Tonal Spur Removal

**Observation (Plot 4a):** After demodulation, three sharp tones remain in the speech band:

| Spur (Hz) | Prominence |
|-----------|-----------|
| 1 200 | 75 dB |
| 2 200 | 69 dB |
| 4 100 | 88 dB |


