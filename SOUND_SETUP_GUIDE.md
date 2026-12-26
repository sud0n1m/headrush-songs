# HeadRush Flex Prime Sound Setup Guide

Use this process when creating a rig for a song, artist, or general-purpose sound. The goal is to reproduce the important behavior of the reference tone without adding effects merely because they are available.

Saved song-specific implementations are indexed in [`Profile/README.md`](Profile/README.md).

## 1. Describe the target before touching the rig

Write down what you hear in plain language:

- Clean, edge-of-breakup, crunch, or high gain
- Bright, dark, scooped, nasal, warm, or mid-forward
- Tight or compressed versus open and dynamic
- Dry, roomy, springy, washed out, or obviously delayed
- Any distinctive movement such as wah, tremolo, chorus, phaser, or pitch effects

Also record the guitar and playing assumptions:

- Pickup type and selector position
- Guitar volume and tone settings
- Pick, fingers, slide, or hybrid picking
- Soft or aggressive attack

The guitar and the hands are part of the preset. Do not try to correct every mismatch with another effect block.

## 2. Start a new rig

1. Open **Edit Rig**.
2. Select **New** so an existing rig is not overwritten.
3. Keep the initial chain simple. A useful starting order is:

   `Input -> compressor/filter/drive -> amp and cab -> modulation -> delay -> reverb -> Output`

   Treat this as a starting point, not a law. Research the real chain when reproducing an artist. Pedal reverb normally belongs before the amp if that is how the artist wired it; studio delay may belong after an amp/full-rig capture if it was added during mixing.

4. Leave unused slots empty until the basic amp sound works.

## 3. Choose the amp foundation

There are two main approaches.

### HeadRush amp model

Use **Amp -> Amp (HeadRush)** when you want editable gain, tone-stack, master, and presence controls. Add the appropriate cab or IR if the selected model does not already provide one.

- **Gain is steep.** With a humbucker, the 50W Plexi was nearly clean at 30% and fully saturated at 60%. Start around 35% for the 50W Plexi or 50-55% for the J45, then move in small steps.
- **Set gain by touch.** Play softly, then hard. For classic rock crunch, the amp should clean up when you play softly or roll back the guitar volume.
- **If a tone knob ends up near its limit, change the cab or mic instead.** For vintage Marshall tones, `4x12 Green 20W` with Dyn 57 and Dyn 421 blended was a good starting point.
- **Use the Cab block's own EQ for small fixes:** a 2-3 dB lift near 1.8 kHz adds definition, and a low-pass around 5-5.5 kHz removes fizz (about 7 kHz for clean sounds). If you need much more than that, change the cab or mic.

### Tone3000 NAM capture

Use Tone3000 when a good capture exists for the exact amplifier or recorded character you need:

1. Open **Cloud -> Tone3000**.
2. Search for the amplifier and a useful qualifier such as `clean`, `edge`, or `crunch`.
3. Read the capture description. Determine whether it is:
   - **Amp head/DI:** requires a separate cab or IR.
   - **Amp + cab/full rig:** already includes the speaker and microphones.
4. Prefer a well-described capture with suitable gain, speaker, microphones, and room treatment.
5. Download the chosen model without renaming it. Retaining the supplied name preserves its provenance and configuration details.
6. In the signal chain, add **Clone -> NAM -> Load NAM**.
7. Open **Tone 3000** in the model-file picker and choose the downloaded file.

Do not add another amp or cab after a full-rig capture. That would process an already captured amp, cabinet, and microphone chain through a second virtual amp or speaker.

The Flex Prime may sanitize downloaded filenames. For example, separators can become `X` and unsupported punctuation can become underscores. That is normal; leave the resulting supplied filename unchanged.

## 4. Match the dry core tone first

Temporarily work without delay and reverb. Adjust only what is necessary:

- Input level so hard playing does not clip
- Amp gain or the selected capture's input level
- Bass, middle, and treble
- Output level for a fair volume-matched comparison
- Gate only when noise is a real problem

Compare at equal loudness. A louder setting usually sounds better even when it is less accurate.

If the source is dark, first try the guitar tone control, pickup selection, or a gentle treble reduction. If it is nasal or vocal, try a parked wah or focused midrange filter. Avoid large corrective EQ moves until the guitar and amp choices are right.

## 5. Add front-end effects

Add only effects that explain something audible in the reference.

### Compressor

Use light compression to even out clean notes and add sustain. Start around:

- Ratio: 3:1 to 4:1
- Attack: 4-15 ms
- Release: 50-150 ms
- Makeup gain: only enough to match the bypassed volume

Too much compression removes picking dynamics and raises noise. Check for hiss between notes, especially with a treble boost later in the chain. Match the volume with the compressor on and off.

### Wah or filter

For an always-on or “cocked wah” sound, park the wah at a fixed position and listen for the correct vowel-like midrange. Start around 50-70%, then adjust by ear. Confirm that the pedal is not unintentionally assigned to an expression controller if a fixed position is required.

### Drive

Place drive before the amp. Use it to create audible breakup, not simply to increase volume. Keep it bypassed for a genuinely clean reference.

The Treble Booster is very strong even with Boost at 30-45%: it thins the lows and flattens the dynamics. Start with Boost at 25% and the block's mix at 50%, then adjust its post gain.

A boost before an amp that is already distorting adds drive more than volume. To lift a solo, add a few dB after the amp, for example with the post gain on a delay block.

## 6. Add ambience last

### Delay

Begin quieter than you think:

- Mix: 5-15%
- Feedback: 15-25%
- Time: 80-140 ms for slapback, 250-450 ms for a subtle musical echo
- Modulation/wow: low unless the wobble is clearly audible
- Hiss: off unless tape noise is part of the desired effect

You should miss a subtle delay when it is bypassed without necessarily hearing distinct repeats while it is active.

### Reverb

Choose the space suggested by the source:

- Spring for vintage American combo character
- Room for natural studio space
- Plate for a smooth, controlled tail
- Hall or ambient reverbs only when the reference is obviously large

Start with 10-20% mix and roughly 1.5-2.5 seconds of decay. Darkening the reverb often keeps the guitar clear.

## 7. Test the completed rig

1. Play the same phrase from the reference using the intended pickup and guitar controls.
2. Check single notes, chords, muted notes, and hard attacks.
3. Bypass each block individually. If removing a block does not make the result less accurate, remove it.
4. Compare at performance volume if possible; bass, treble, compression, and ambience change perceptually with level.
5. Check the output in the actual destination: headphones, FRFR speaker, mixer, recording interface, or a real guitar power amp and cabinet.
6. Turn on every effect, stop playing, and listen for hiss or hum with the guitar plugged in.
7. Step through each footswitch, alone and in combination, and check for volume jumps. A boost that sounds level on a distorted amp can be 4-5 dB louder on a clean one.
8. Play your hardest pick attacks and watch the output meter. Acoustic and clean sounds clip long before they sound loud.
9. Compare the volume with your other rigs so changing songs does not surprise you.

If there is no sound from the outputs, check **Menu -> Global Settings -> USB Audio**. ReAmp mode turns the physical outputs off; use Live or Off to play.

## 8. Name and save cleanly

- Name the **rig** for its purpose, such as `Artist - Song` or `Clean - Warm Spring`.
- Keep downloaded Tone3000 model names unchanged.
- Give custom presets descriptive names based on their function, not the current song, when they may be reused.
- Use **Save New Rig** for the first save and **Save** for later edits.
- Confirm that the unsaved-change asterisk has disappeared and that the rig appears in the rig list.

## Quick worksheet

Copy this section before building a new sound:

```text
Reference:
Guitar/pickups:
Playing style:

Core gain:
Brightness:
Midrange character:
Dynamics:
Distinctive effects:
Ambience:

Amp or Tone3000 capture:
Capture type (head/DI or full rig):

Signal chain:

Key settings:

Playback system used for testing:
Final adjustments after volume-matched comparison:
```

## Example: Khruangbin - August 10

### What the research confirms

- Mark Speer recorded *Con Todo El Mundo* with an older blackface Fender '65 Deluxe Reverb reissue. He toured with a '68 Custom Deluxe Reverb reissue, which is a different target.
- His wah stays on and normally sits near toe-down. His stated basic order is Cry Baby wah -> Boss DS-1 -> EHX Holy Grail -> amp.
- The Holy Grail is on its spring setting around noon to 1 o'clock. Record delays were added during mixing; the Strymon El Capistan is his live substitute.
- His main Strat has DiMarzio Cruiser pickups in the neck and bridge, flatwound strings, and an accidentally unusual position-two wiring. Those guitar-side details are a major part of the attack and midrange.
- A phaser is part of his broader rig, but the contemporary interview only confirms it on a couple of album tracks—not specifically "August 10." Community observations suggest it may appear in some live outros, so it is not in the main preset.

Primary references: [Premier Guitar interview](https://www.premierguitar.com/artists/khruangbins-mark-speer-addicted-to-reverb), [Premier Guitar Rig Rundown](https://www.premierguitar.com/videos/rig-rundown/khruangbin), and the [official NPR Tiny Desk performance](https://www.youtube.com/watch?v=vWLJeqLPfSU).

```text
Signal chain:
Black Wah -> DynIII Comp -> Spring Reverb
-> Tone3000 Deluxe Reverb full-rig NAM -> Tape Echo

Why this order:
Wah precedes compression as on Speer's live board. Spring is a pedal going
into the amp. Tape Echo follows the full-rig capture because the album delays
were added in the mix. For a live-emulation variant, move Tape Echo before NAM.

Tone3000 source:
NEW VERSION | Fender DRRI | Clean | SM57 + Royer R-121
(No Room) | Full Rig

Tape Echo:
353 ms, 22% feedback, 30% record level, 8% mix, 17% wow, hiss off

Spring Reverb:
2.0 s decay, 3.2 kHz tone, 24% mix, diffusion on

Performance starting point:
Use a Strat-style guitar. Try the bridge pickup first, then position two if
the result needs the thinner, unusual midrange of Speer's modified wiring.
Flatwound strings and controlled fingerstyle/pick dynamics matter. Leave the
wah active and favor its toe-down region; use the expression pedal to fine-tune.
```

This preset is a researched hypothesis, not a measured clone. Validate it by reamping the same dry performance through the rig, loudness-matching it to an isolated or clearly exposed reference passage, and blind-comparing short alternations. Adjust the guitar/pickup and wah before changing the amp capture.
