# Experiment: the noise suppression engines as they ship

Compares the noise suppression models of this package as an application gets them: **DTLN** (`/audio-worklet`) and
**DeepFilterNet3** (`/deepfilternet`), each through its shipped `AudioWorklet` with its default options (for
DeepFilterNet3: 25 dB limit while speaking, pause gate to 45 dB, 3 frames of gate lookahead), plus DeepFilterNet3 with
its gate turned off or shortened. Quality and delay are measured through the shipped worklets; speed measures the
models' processing on the main thread, with the same frame sizes, so it leaves out the worklet's buffering, the pause
gate and the load monitoring. DeepFilterNet3's **low-latency model** (DeepFilterNet3_ll, #22) was measured with the
same scripts on that pull request's branch (commit 930fc7a), then dropped: its rows are marked #22 and cannot be
reproduced from this branch. Earlier experiments measured the models alone:
[fullband-denoisers](../fullband-denoisers/README.md) (before integration) and
[deepfilternet3-quality-and-speed](../deepfilternet3-quality-and-speed/README.md) (libDF's Wasm, without the gate).

## Decision

**DeepFilterNet3 (standard model) is the engine to use by default**, and DTLN stays as the fallback for machines that
cannot keep up. The low-latency model is dropped.

- DeepFilterNet3 beats DTLN on the reported perceptual measures (PESQ +0.66 ± 0.09, higher on 49 of 50 clips;
  DNSMOS OVRL +0.18, higher on 43 of 50), sends the band above 8 kHz that DTLN drops, and attenuates synthetic typing
  by 45 dB once typing is steady, against 9 dB for DTLN (7.7 and 2.7 dB in the first 0.5 s). Its model costs 8.0 %
  of a core on an Intel i7-10750H in Chromium 159, against 3.9 % for DTLN, and 11 MB to download against 6 MB.
- The low-latency model (#22) brought nothing the standard one cannot: same quality (PESQ +0.02 ± 0.05, not significant),
  and its 20 ms of delay saved are also saved, at no cost, by a 1-frame gate lookahead (50.7 ms both). It cost three
  times the CPU, 38 MB to download, and let keystrokes through for the first half second.
- Keep the pause gate: without it, the background is less removed (DNSMOS BAK 3.99 against 4.07) and keystrokes only
  get the 25 dB limit. Its lookahead can go from 3 frames to 1 (−20 ms, quality unchanged within ±0.02) if listeners
  do not mind the gate ramping open over one 10 ms frame instead of three when a word starts; this is a listening
  test, the metrics cannot settle it.
- On an Intel i7-10750H laptop plugged in, DeepFilterNet3 takes 0.80 to 0.93 ms per frame in Chromium, Firefox and
  WebKit (p95 at 35 to 41 % of the 2.67 ms quantum). On battery in power-saver mode, the same laptop takes 3.7 ms,
  over the quantum, and DTLN's p95 reaches 93 to 113 % of its own 8 ms deadline (below). Not measured yet: AMD
  laptops.

## Results

### Quality

50 random VoiceBank+DEMAND test pairs (seed 0), through each worklet, `eval.py`. Delay is the lag of the best
alignment with the clean reference, so the whole chain: model, reframing and gate. PESQ-WB estimates wideband speech
quality and STOI intelligibility; DNSMOS estimates the quality of the speech (SIG), of the background (BAK) and
overall (OVRL, P.808). Higher is better for these and for SI-SDR (dB); lower is better for the log-spectral distance
above 8 kHz (LSD, dB) and for the delay.

| | PESQ-WB | STOI | SI-SDR | DNSMOS SIG | BAK | OVRL | P.808 | LSD 8-24 kHz | delay |
|---|---|---|---|---|---|---|---|---|---|
| noisy input | 2.07 | 0.93 | 9.7 | 3.39 | 3.24 | 2.77 | 3.17 | 12.3 dB | |
| DTLN | 2.31 | 0.91 | 16.6 | 3.34 | 3.90 | 3.02 | 3.32 | 56.8 dB | 48 ms |
| **DeepFilterNet3** | **2.97** | **0.93** | **16.1** | **3.46** | **4.07** | **3.20** | **3.56** | **9.6 dB** | **70.7 ms** |
| low latency (#22, dropped) | 2.99 | 0.94 | 15.9 | 3.49 | 4.06 | 3.21 | 3.53 | 8.5 dB | 50.7 ms |
| DeepFilterNet3, no gate | 3.06 | 0.94 | 16.0 | 3.47 | 3.99 | 3.16 | 3.52 | 8.2 dB | 40.7 ms |
| DeepFilterNet3, gate lookahead 1 | 2.95 | 0.93 | 16.1 | 3.48 | 4.07 | 3.21 | 3.56 | 9.3 dB | 50.7 ms |

Paired differences per clip, mean ± 95 % confidence interval:

| | PESQ-WB | DNSMOS OVRL |
|---|---|---|
| DeepFilterNet3 − DTLN | +0.66 ± 0.09 (49/50 clips) | +0.18 ± 0.07 (43/50) |
| low latency (#22) − DeepFilterNet3 | +0.02 ± 0.05 (23/50) | +0.02 ± 0.02 (28/50) |
| no gate − DeepFilterNet3 | +0.10 ± 0.05 (29/50) | −0.04 ± 0.02 (16/50) |
| lookahead 1 − DeepFilterNet3 | −0.02 ± 0.02 (18/50) | +0.01 ± 0.01 (33/50) |

DTLN's STOI falls below the noisy input's (0.91 < 0.93), and its LSD above 8 kHz shows it sends nothing there.
DeepFilterNet3's delay is its model (30 ms), the 128 → 480 sample reframing (10.7 ms) and the gate lookahead
(3 × 10 ms); the low-latency model had no model lookahead (10 ms).

[deepfilternet3-quality-and-speed](../deepfilternet3-quality-and-speed/README.md) found PESQ 3.12 at the 25 dB limit,
calling the Wasm directly. Through the worklet without the gate it is 3.06 (the 0.06 is not explained yet), and the
gate takes 0.10 more in exchange for a quieter background (BAK, OVRL) and keystrokes at 45 dB.

### Keystrokes

Attenuation of a synthetic typing clip (`typing()` in `eval.py`: typing 1-11 s, a 2 s pause, typing 13-16 s):

| | first 0.5 s of typing | steady | first 0.5 s after the pause |
|---|---|---|---|
| DTLN | 2.7 dB | 9.0 dB | 6.7 dB |
| **DeepFilterNet3** | **7.7 dB** | **45.0 dB** | **45.0 dB** |
| low latency (#22, dropped) | 0.3 dB | 33.8 dB | 44.0 dB |
| DeepFilterNet3, no gate | 7.7 dB | 25.0 dB | 25.0 dB |
| DeepFilterNet3, gate lookahead 1 | 7.7 dB | 45.0 dB | 45.0 dB |

### Speed

Intel Core i7-10750H (6 cores, 12 threads, Dell XPS 15 9500), Ubuntu 26.04, plugged in, performance power profile,
Playwright 1.65.2 (Chromium 159, Firefox 159, WebKit 27.2), `node run.mjs speed 5`: median of 5 rounds, engines
alternated, a fresh browser context per run. "Work" is the model processing the worklet runs in its busiest render
quantum, timed on the main thread (worklets have no `performance.now()`): one 480-sample frame for DeepFilterNet3,
four 128-sample DTLN shifts (ADR 0006). It must fit in that quantum, with the worklet's own buffering and pause gate on
top.

| Chromium 159 | DTLN | DeepFilterNet3 |
|---|---|---|
| work, mean | 1.26 ms | 0.80 ms |
| work, p95 | 1.47 ms | 0.93 ms |
| work, max (worst run) | 2.91 ms | 1.75 ms |
| deadline (one render quantum) | 8 ms | 2.67 ms |
| p95 / deadline | 18 % | 35 % |
| CPU, share of one core | 3.9 % | 8.0 % |
| initialization, main thread | 142 ms | 628 ms |

| Firefox 159 | DTLN | DeepFilterNet3 |
|---|---|---|
| work, mean / p95 | 1.47 / 1.64 ms | 0.93 / 1.10 ms |
| work, max (worst run) | 3.04 ms | 1.92 ms |
| p95 / deadline | 21 % | 41 % |
| CPU, share of one core | 4.6 % | 9.3 % |
| initialization, main thread | 152 ms | 550 ms |

| WebKit 27.2 | DTLN | DeepFilterNet3 |
|---|---|---|
| work, mean / p95 | 1.49 / 1.88 ms | 0.82 / 1.00 ms |
| work, max (worst run) | 5.26 ms | 2.18 ms |
| p95 / deadline | 23 % | 38 % |
| CPU, share of one core | 4.7 % | 8.2 % |
| initialization, main thread | 193 ms | 827 ms |

These are the runs in `results/`. Single slow steps vary from run to run: read the mean and the p95, not the max.
The figures depend on what else the machine runs: with a desktop application taking most of a core, the same
benchmark took 2 to 2.5 times longer.

On battery, the benchmark page (three rounds) in the installed Chrome 158 and Firefox 158, same laptop:

| | DTLN, mean / p95 | p95 / deadline | DeepFilterNet3, mean / p95 | p95 / deadline |
|---|---|---|---|---|
| Chrome 158, plugged in | 1.35 / 1.60 ms | 20 % | 0.86 / 1.00 ms | 38 % |
| Chrome 158, battery, power saver | 6.14 / 7.40 ms | 93 % | 3.69 / 4.40 ms | 165 % |
| Firefox 158, plugged in | 1.58 / 2 ms | 25 % | 0.92 / 2 ms | 75 % |
| Firefox 158, battery, power saver | 6.57 / 9 ms | 113 % | 3.66 / 5 ms | 188 % |

Firefox's page timings are rounded to the millisecond, so its p95 is coarse.

Downloaded on first use (gzip as served): DTLN about 6 MB (LiteRT Wasm 2.6 MB, models 3.5 MB), DeepFilterNet3
about 11 MB (Wasm 3.8 MB, model 7.6 MB).

## Run it

From the repository root, after `npm ci` and `npx playwright install chromium firefox webkit` (the scripts use the repository's Vite
config and Playwright).

### Speed, on any machine

Open `engine-benchmark.html` on the test site, or locally with `npm run dev`, and press the button. It times the
work of each engine's busiest render quantum on 20 s of noisy speech, three rounds, on the main thread (worklets have
no `performance.now()`), single-threaded as in the worklet, and prints a table and a JSON to paste in an issue.

From a terminal, the same page in Playwright, five rounds, a fresh browser context per run:

```sh
node docs/experiments/engine-benchmark/run.mjs speed 5 chromium   # or webkit, firefox
```

### Quality, delay and keystrokes

Machine-independent. Needs Python 3.11 through [uv](https://docs.astral.sh/uv/), and about 400 MB of public data:

```sh
cd docs/experiments/engine-benchmark
./fetch-data.sh            # VoiceBank+DEMAND test set, DNSMOS, Python metrics → data/, .venv/
.venv/bin/python eval.py   # → results/quality.md and results/quality.json, ~20 min
```

Existing renders are reused: to score changed code or options, remove `work/vbd-out/` and `work/typing-out/` before
running `eval.py` again.

`eval.py` picks 50 random VoiceBank+DEMAND test pairs (seed 0, the same as the earlier experiments), renders each one
and a synthetic typing clip through each engine's worklet (`node run.mjs render`: headless Chromium,
`OfflineAudioContext`, a fresh browser context per file), then scores them: PESQ-WB, STOI and SI-SDR against the clean
reference at 16 kHz after delay alignment, DNSMOS P.835 and P.808, log-spectral distance above 8 kHz, delay (lag of
the best alignment), and keystroke attenuation per 0.5 s.
