# Synthesized Drone Rotor Audio

How the FPV mod's racing-quad sound works, what made early versions sound wrong,
and a repeatable workflow for tuning it against a real recording. Reference
implementation: `FPV/src/FPVDroneAudio.cs` (`BuildRacingLoopClip`,
`UpdateFlightAudio`).

**Status (2026-07-16):** the bomb drone now flies on a *recorded* loop authored
by `FPV/tools/make_engine_loop.py` — see "Authoring a recorded loop" below. The
synth is kept as the missing-WAV fallback. The RPM→pitch model below is shared
by both: a recorded loop is a drop-in for a synth loop **only** if it is
resampled so its own blade-pass sits exactly at the reference RPM.

**Status (2026-07-29):** the tiny whoop's separate synth loop was retired. It
now flies the *same* clip as the bomb drone (recorded WAV or synth fallback)
resampled up 2.6× at build time plus a ~0.65 volume scale — same timbre, reads
as the same quad shrunk down. Bake a big pitch shift into the clip rather than
`AudioSource.pitch`: 2.6 × the 2.8 full-send sweep would blow past Unity's ±3
pitch clamp. Resample by an exact rational (`pos = i*srcCount/dstCount`, wrap
`i0+1` mod srcCount) so the source's seamless loop stays seamless; fold stereo
to mono first. See `BuildTinyLoopClip` in `FPV/src/FPVDroneAudio.cs`. One-shots
(chirps, knocks) stay shared and just get a pitch offset per airframe — their
sweep is small enough to live inside the clamp.

**Status (2026-07-21):** the single pitched voice was replaced by four voices
driven through a Betaflight QuadX mixer off the raw sticks — see "Four voices
off the flight mixer" below. Everything under the RPM→pitch model still applies;
it now runs per motor instead of once for the whole quad.

## The RPM → pitch model
- Render one seamless loop clip at a fixed reference RPM, then sweep
  `AudioSource.pitch = currentRpm / renderRpm` at play time. Never re-render
  per frame.
- **Unity clamps `AudioSource.pitch` to ±3** — pick the render RPM so the top
  of the sweep stays under 3. FPV: idle 3500 RPM → max 28000 RPM, rendered at
  10000 RPM ⇒ pitch 0.35..2.8.
- 5" racing quad ground truth (from analyzing a real recording): motors idle
  ~3500 RPM at zero throttle, cruise ~7500, full send ~28-33k. With 2-blade
  props the audible fundamental is the blade-pass rate = RPM/30 (≈117 Hz idle,
  ~250 Hz cruise, ~1.1 kHz flat out). Too-narrow a sweep (or too low a top
  end) reads as a massive heavy-lift drone, not a racer.
- Smooth commanded throttle into RPM with a ~0.08 s rise / 0.16 s fall
  exponential so pitch punches with the stick like real motors.
- **Spin-up: don't render a separate one-shot clip.** A dedicated spin-up
  sweep hardcodes a target RPM (wrong when launch context varies — pad idle
  vs scripted climb) and its synthesis drifts out of character whenever the
  loop is retuned. Instead spool the loop itself: on launch, ramp an
  `effectiveRpm = Lerp(~400, commandedRpm, SmoothStep(elapsed/spoolSeconds))`
  and multiply the loop volume by the ramp (~1.2 s reads like a real arm).
  Same timbre by construction, and it lands on whatever RPM the flight model
  is actually commanding.

## Four voices off the flight mixer (what makes it read as a *quad*)
A single clip pitched by one global RPM sounds like a siren, not a quadcopter,
no matter how good the timbre is. The realism cue is that the **four motors run
at different RPMs**, set moment-to-moment by the flight mixer, so every stick
input splits the tone into beating pairs. This is what fpvsound.com is doing
when it generates audio from an EdgeTX **stick-input** log rather than motor
telemetry — the mixer is enough to recover per-motor RPM.

Implementation (FPV, `UpdateFlightAudio`): four `AudioSource`s all playing the
same loop clip, each pitched by its own motor's RPM.
- Feed the audio the raw centred sticks, not just the throttle, and run
  Betaflight's QuadX table (rows RR/FR/RL/FL, columns throttle/roll/pitch/yaw:
  `{1,-1,1,-1} {1,-1,-1,1} {1,1,1,1} {1,1,-1,-1}`). Roll/pitch authority ≈0.5 of
  the throttle span, yaw ≈0.32 (yaw only has prop torque to work with).
- **Implement airmode** — it is audible, not just a flight-feel thing. If
  `max(mix) - min(mix) > 1`, scale the mix to fit, then
  `collective = clamp(throttle, -min, 1-max)`. This is why a hard roll at low
  throttle makes a real quad spin *up*: the low side can't go below idle so the
  high side climbs instead.
- Per-motor smoothing is faster than the old whole-quad figure (~0.05 s rise /
  0.11 s fall) since it is now modelling one rotor, not an averaged quad.
- **Stagger the voices around the loop** (`source.time = clip.length * m / 4`
  after `Play()`). Four copies of one clip started together are phase-locked and
  comb-filter into one hollow tone. Also give each a fixed ±0.5% pitch trim, so
  even a locked hover has the slow beating a real quad has.
- Gain: staggered + detuned voices sum incoherently (~√4 = 2×), so ~0.5 per
  voice holds the previous single-source level. Scale each voice a little by its
  own demand (×0.75..1.25) so the loaded side of a turn comes forward.
- Callers with no stick data (arcade / scripted phases) pass zeros and get all
  four motors tracking throttle together — i.e. exactly the old behaviour.

**Propwash** is the other signature FPV sound: descending into your own
turbulence starves the props and the controller hunts. Gate it on descent rate
× throttle × (1 − airspeed) — it needs a real descent *and* motors fighting it,
and it washes out once you have clean forward air. Drive a small per-motor RPM
wander from it (`PerlinNoise(motorSeed, time*11)`), seeded apart so the four
don't lurch in unison. Frame-rate modulation is fine here; real motor hunting is
only ~10-30 Hz.

## What causes "whistle" (2026-08-06 diagnosis, not yet fixed)
The current `drone-engine-loop.wav` reads as a whistle, not a screaming quad.
Measured harmonic amplitudes of the shipped loop (whole-loop FFT, f0=333 Hz):
H1=0.55, H2=0.25, **H3=1.00**, H4+ < 0.18 — i.e. **3rd-harmonic dominant at
~1 kHz**, while the raw source recording (freesound 854466) is fundamental-
dominant (55% of energy below 300 Hz). Real-quad ground truth (above) is
H2 ≈ 0.25-0.3 of H1 with fast rolloff. A ~1 kHz-dominant tone swept by
pitch 0.35..2.8 lands at 350 Hz-2.8 kHz — the classic whistle band.
`make_engine_loop.py` has **no harmonic-rebalance step** (only a 130 Hz
highpass); the region-selection + variable-rate resample can hand you an
H3-dominant window even from a fundamental-dominant source. Fix: after
pitch-flattening, measure per-harmonic amplitudes and impose the
fundamental-dominant rolloff via STFT gain per harmonic band (target
1.0 / 0.28 / 0.12 / 0.06 …), or score candidate regions on harmonic balance
as well as stationarity.

Also relevant: a *single* loop swept over the full 8:1 RPM range is the other
structural whistle source — at full send the whole (tone-heavy) spectrum just
shifts up, whereas a real quad at 28k RPM is dominated by broadband prop
scream. The racing-game standard (cf. Unity "Realistic Engine Sounds" pattern,
fpvsound.com output) is **multi-RPM loop crossfade**: author 2-3 loops from
genuinely low/mid/high-throttle source regions (each pitch-flattened to its
own renderRpm), play adjacent pairs per motor with equal-power crossfade so
per-clip pitch stays within ~±1.7×. Researched alternatives that are NOT
usable implementations: fpvsound.com (closed web service; its stick-log →
mixer idea is already implemented here), vmzhivetyev/bbl2wav (plays gyro data
*as* audio — a novelty, not motor synthesis).

## What causes "raspy" and how to avoid it
Spectral analysis of a real quad shows a **fundamental-dominant** tone: 2nd
harmonic ≈ 0.25-0.3 of the fundamental, everything above falls off fast.
Rasp came from three stacked sources:
1. Saw-like harmonic series (h2=0.62, h3=0.40, …). Fix: steep rolloff
   (1.0, 0.28, 0.12, 0.06, …).
2. Hot drive into a `tanh` soft-clipper — the saturation regenerates the
   harmonics you just removed. Keep the tonal bed well under the knee and let
   post-normalization restore level.
3. Differentiated-white-noise "prop wash" rises 6 dB/oct forever → tape hiss.
   One lowpass pole is NOT enough to beat the rising slope; cascade two
   one-pole LPs (coeff ≈ 0.3 at 44.1 kHz) so the noise peaks in the low kHz
   and falls off up top.
Keep the four-motor detune (±1-4%) — the beating between motors is the
signature "angry swarm" shimmer and shows up in real recordings as a cluster
of peaks around the fundamental.

## Tuning workflow: match a reference recording
ffmpeg + Python/numpy (both installed via chocolatey / C:\Python311):
1. `ffmpeg -i ref.mp3 -ac 1 -ar 44100 ref.wav`
2. Track the fundamental over time with a harmonic product spectrum (log-mag
   FFT summed at 1x,2x,3x,4x decimation) — the raw strongest peak is often a
   harmonic, not the fundamental.
3. Compare band-energy shares (e.g. 200-400 / 400-800 / … / 6.4k-12k Hz)
   between reference and a numpy re-implementation of the synth; iterate
   filter/level constants in Python (seconds per iteration), then port the
   final constants to C#. Account for the play-time pitch multiplier when
   comparing bands — the rendered clip shifts up in flight.

## Authoring a recorded loop for an RPM-driven pitch model
A raw excerpt of a real flight cannot be used as a loop. An earlier FPV attempt
was abandoned as "mushy pitch response"; the recording wasn't the problem, the
missing prep was. Three things must be fixed, in this order
(`FPV/tools/make_engine_loop.py` does all three):

1. **Pitch-flatten to the reference RPM.** A real drone maneuvers, so its RPM
   wanders (the FPV source swept 250→320 Hz blade-pass). `pitch = rpm/renderRpm`
   is only correct if the clip's own blade-pass IS `renderRpm`. Fix: variable-
   rate resample — walk the input at rate `target/f0(t)` using the tracked f0
   contour, which both removes the wander and lands the tone on target.
   - **Close the loop on the result.** Output pitch scales as `1/corr`, and any
     f0 tracker is biased (smoothing lag), so measure the rendered fundamental
     and iterate `corr *= measured/target`. FPV converged in 1 iteration to
     0.03%. Getting this ratio inverted makes it diverge — the sign is not
     obvious, so always print the error per iteration.
2. **Envelope-flatten, or the loop has a *rhythm*.** The excerpt's own loudness
   and brightness swell over its length; looping replays that swell every loop
   period. Perceptually this is a "WRREEERRREEE" pulse instead of a steady
   "WRRRRR", and it is the single most audible loop artifact. Fix: STFT, divide
   each bin's magnitude by its own **slow** envelope (lowpass ≈14 Hz), keep the
   phases. Variation faster than the cutoff (noise texture, motor-beat shimmer)
   survives and is what still makes it sound real. FPV: loudness wobble
   6.16%→0.92%, brightness wobble 8.01%→0.33%.
   - Choose the STFT hop so `loopLen % hop == 0`, and compute the envelope on a
     3× tiled copy taking the middle — then the gain is itself periodic and the
     loop stays seamless.
3. **Loop seamlessly by construction, not by fading.** Pick `renderRpm` so the
   blade-pass is an integer number of samples per cycle (FPV: 10000 RPM ⇒
   333.33 Hz ⇒ exactly 144 samples at 48 kHz), then cut a whole number of
   cycles. The harmonics wrap phase-exactly with no fade. Only the noise floor
   needs a crossfade: blend `y[N..N+F]` over `y[0..F]`, which leaves
   `out[0] = y[N]` following `out[-1] = y[N-1]` — adjacent source samples, so
   continuity is exact.

**Pick the region by spectral stationarity, not pitch stability.** Pitch is
fixable (step 1); timbre and loudness wander are not. FPV's first pick was the
most pitch-stable window and ranked only 92/1082 on stationarity; switching to
the most stationary window cut loudness wobble ~30% before any other processing.
Score candidates on per-frame loudness-normalized spectral shape deviation +
loudness variance.

**Measurement gotcha:** a periodic signal's envelope spectrum is *necessarily* a
line spectrum at multiples of the loop rate, so "modulation prominence at the
loop rate" is high no matter how smooth it sounds — a useless metric that reads
as a real defect. Measure modulation **depth** instead: `std(envelope lowpassed
below ~6 Hz) / mean(envelope)`, filtered circularly. Sanity-check any audio
metric against a known-bad and known-good version before trusting it.

Also high-pass (~130 Hz) the wind rumble out of an outdoor recording if the mod
layers its own wind, and remember hardcoded resource lists: FPV's `deploy.ps1`
copies an explicit WAV whitelist, so a new file silently never ships and the
code falls back to the synth with no error.

## Onboard-mic / remote-mic gain pattern
FPV streams drone audio to the operator ("remote microphone"): sources flip to
`spatialBlend = 0` while in the feed and every onboard volume is multiplied by
a user gain (Options → HUD → AUDIO: enable toggle + volume slider, persisted
in `controls.json` as `RemoteMicEnabled`/`RemoteMicVolume`). Gain is read from
config every frame for looping sources, and applied at `Play()` time for
one-shots, so slider changes are live. Mic off mutes only the feed — the
world-spatialized sound bystanders hear is untouched.

## Applies when
Any mod synthesizing engine/rotor/machine loops in code, pitch-sweeping a single
rendered clip across an RPM range, or turning a field recording of a real engine
into a loopable RPM-driven asset. See
[Runtime WAV Loading (AudioClip from disk)](<Runtime WAV Loading (AudioClip from disk).md>)
for the sampled-audio side of the same pipeline.
