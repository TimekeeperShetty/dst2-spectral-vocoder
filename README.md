# Spectral Vocoder with Cross-Synthesis and Freeze Layers

Final project for **Digital Signal Theory 2**, NYU Music Technology, Spring 2026.

A phase-vocoder-based effect that runs three spectral processes in parallel on the same
pair of signals — a **channel vocoder**, **cross-synthesis**, and a **spectral freeze** —
and blends them in the complex frequency domain with runtime weights. All three modes are
computed on every STFT frame and summed before resynthesis, so the blend is a continuous
space rather than three separate effects switched between.

Everything is implemented from scratch on top of `numpy.fft`; there is no DSP library doing
the vocoding.

## The three modes

Each mode assembles the output spectrum from a different combination of the modulator's
(voice) and carrier's magnitude and phase:

| Mode | Magnitude from | Phase from | Result |
|---|---|---|---|
| Channel vocoder | carrier × voice mel-band envelope | carrier | the classic talking-instrument effect |
| Cross-synthesis | voice (full resolution) | carrier | voice timbre driven by carrier motion |
| Spectral freeze | one captured carrier frame, held | captured phase advanced at its own per-bin true frequency | a sustained drone of that captured moment |

The weights are normalized to sum to one inside the function, so changing them changes
character rather than loudness — only the ratios matter.

## How it works

The analysis is a standard phase vocoder: Hann-windowed 2048-sample blocks at a 512-sample
hop, `rfft` on both signals, then per-bin magnitude and phase.

The part that matters for the freeze mode is **true phase advance**. Naively holding a
frame's phase produces a static, metallic buzz, because the phase of every bin needs to keep
advancing at that bin's actual frequency, which is not the same as its center frequency. For
each bin we compute the deviation of the observed phase advance from the expected advance
`ω = 2πk·hop/N`, wrap it into `[-π, π]`, and add it back:

```python
true_advance = omega + wrap_phase(phase - last_phase - omega)
```

That gives the bin's instantaneous frequency despite phase wrapping. The freeze snapshot
stores magnitude, phase, and this per-bin true frequency, then advances the phase by
`n_since_freeze * freeze_omega` on every subsequent frame — so the frozen chord keeps
ringing at the right pitches instead of buzzing.

The vocoder mode's envelope comes from averaging the voice's magnitudes inside 24 mel-spaced
bands, which is coarse enough to carry the formants (what makes the vowels legible) without
carrying the voice's pitch.

The three modes are summed as complex spectra, then `irfft` + synthesis window +
overlap-add.

## Results

Spectrograms of the carrier against a pure vocoder output. The carrier shows steady
horizontal harmonics from the chord progression. The output keeps those harmonics but has
the voice's formants painted on top, opening and closing across frequency as the speaker
pronounces different vowels.

![Carrier vs vocoder output](images/spectrogram_carrier1_vocoder.png)

The same comparison against the second (noise-like rain) carrier, with an even blend of all
three modes:

![Rain carrier vs blended output](images/spectrogram_carrier2_blend.png)

## Audio

**Sources** (`audio/sources/`) — all 48 kHz stereo, mixed to mono and normalized on load.
The carriers are truncated to the voice length so they line up frame for frame.

| File | Role | Length |
|---|---|---|
| `voice_execution_is_king.wav` | modulator (spoken voiceover) | 43.4 s |
| `carrier1_dst_chords.wav` | carrier 1, harmonic chord progression | 104.7 s |
| `carrier2_rain_through_the_cracks.wav` | carrier 2, noise-like rain texture | 57.3 s |

**Rendered examples** (`audio/outputs/`) — weights are given as `(w_voc, w_cross, w_freeze)`:

| File | Weights |
|---|---|
| `carrier1_vocoder_only.wav` | `(1, 0, 0)` |
| `carrier1_vocoder_cross.wav` | `(0, 1, 0)` |
| `carrier1_all_three.wav` | `(0.33, 0.33, 0.02)` |
| `carrier2_vocoder_only.wav` | `(1, 0, 0)` |
| `carrier2_vocoder_cross.wav` | `(0, 1, 0)` |
| `carrier2_all_three.wav` | `(0.33, 0.33, 0.02)` |
| `carrier2_even_mix.wav` | `(0.5, 0.5, 0.5)` |

The freeze weight is kept small in the mixed presets because a held frame is a sustained
tone with no envelope — at equal weight it dominates everything else.

## Running it

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab final_project.ipynb
```

Run the cells top to bottom. Tested on Python 3.11.

The notebook is the documentation as well as the source — the markdown cells walk through
the phase vocoder framework, the three modes, and the main loop step by step. It is
committed with its plot outputs intact; the inline audio players were stripped to keep the
file small, and the same renders are in `audio/outputs/` instead.

To hear a different blend, edit the weights and carrier in the **Render** cell and rerun:

```python
w_voc, w_cross, w_freeze = 1.0, 0.0, 0.0
carrier = carrier1   # or carrier2
```

Output is written to `audio/outputs/output_voc{...}_cross{...}_freeze{...}.wav`.

### Parameters

`vocoder_blend(voice, carrier, Fs, w_voc, w_cross, w_freeze, window_size, hop, n_bands, freeze_frame)`

| Parameter | Default | Notes |
|---|---|---|
| `w_voc`, `w_cross`, `w_freeze` | `1, 0, 0` | any positive numbers; normalized internally |
| `window_size` | `2048` | 43 ms at 48 kHz |
| `hop` | `512` | 4× overlap, needed for clean Hann overlap-add |
| `n_bands` | `24` | mel bands for the voice envelope; more bands tracks pitch instead of formants |
| `freeze_frame` | `0` | which analysis frame the freeze snapshot is captured on |
