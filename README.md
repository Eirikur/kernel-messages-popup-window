# Microphone Indicator

A calm, analog-like "proof of life" indicator for a microphone: it shows that
audio data is actually reaching the system, as a subliminal reassurance
before any wake-word or VAD activation happens.

Written by Perplexity from a spec (see `user spec for sound-level-flasher.txt`
and `conversatino with perplexity., please read..txt`), prototyped here as a
terminal LED. `on_brightness()` in `indicator.py` is the integration seam for
a real LED, GUI widget, or another project's renderer -- the intended first
use is driving the HEARING label in Persona's chat UI state strip.

## Setup

```
./indicator-deps.sh
source .venv/bin/activate
python3 indicator.py
```

## Tuning

```
python3 indicator.py --threshold-db -45 --sensitivity 1.4
```

- `--threshold-db`: RMS level at/below this stays dark (default -48).
- `--range-db`: dB above threshold that reaches near-full brightness.
- `--sensitivity`: brightness multiplier after gating.
- `--window-ms`: audio analysis window.
- `--list-devices`: list PortAudio devices and exit.
