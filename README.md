# AM Modulation & Demodulation (EE 350 Homework 6)

Walkthrough and simulation artifacts for **amplitude modulation and coherent demodulation**, covering the frequency-domain shifting math, time-domain waveforms, and a **DSP System Toolbox FIR lowpass filter** configured for a sampling rate of `Fs = 2 MHz`.

- **Included artifacts:**
  - `simulink/`: Simulink model file
  - `media/`: frequency domain sketches, block diagram, and filter parameter screenshot
  - `media/waveforms`: scope captures from simulation
  - `docs/`: original PDF report submitted for class with detailed calculations, theory, and analysis

---

## Signal & Filter Summary

- **Main Idea:** Under ideal conditions, multiplying by the carrier a second time and lowpass filtering recovers the original message at half its original amplitude.

![Frequency Domain Sketches](media/frequency_domain_sketches.png)

| Stage | Key Detail/Equation | Notes |
| :--- | :--- | :--- |
| **Modulation** | $Z(\omega) = \frac{1}{2}\left(M(\omega - \omega_c) + M(\omega + \omega_c)\right)$ | Shifts message spectrum $M(\omega)$ to $\pm\omega_c$ at half amplitude |
| **Demodulation** | $G(\omega) = \frac{1}{2}\left(Z(\omega - \omega_c) + Z(\omega + \omega_c)\right)$ | Produces baseband copy plus side lobes at $\pm 2\omega_c$ |
| **Lowpass Filter** | FIR; minimum order; `Fs = 2 MHz` | Passband: `0.004` (4 kHz); Stopband: `0.006` (6 kHz); Ripple: `0.1 dB`; Attenuation: `80 dB` |

---

## Waveforms

- Original message spectrum:
![Original Message Signals](media/waveforms/original_message_signals.png)

- Modulated spectrum:
![Modulated Signals](media/waveforms/modulated_signals.png)

- Demodulated specturm:
![Demoduled Signals](media/waveforms/demodulated_signals.png)

- See `media/waveforms` for magnitude response and phase response plots