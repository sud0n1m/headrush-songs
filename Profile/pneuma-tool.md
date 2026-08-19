# Pneuma - Tool (Clean + Distortion)

## Saved rig

`Pneuma - Tool (Clean + Distortion)`

## Research summary

Adam Jones' modern sound centers on a Les Paul Custom into a multi-amp rig whose Diezel VH4 supplies the focused high-gain core. Pneuma adds a short-feedback digital delay and slow flanger/chorus-like movement. Exact song settings are not authoritatively published, so delay and modulation values are evidence-informed starting points.

Sources:

- [Guitar World: Diezel VH4 history and Adam Jones association](https://www.guitarworld.com/gear/guitar-amp-heads/diezel-vh4-legacy)
- [Community technique and rig synthesis](https://www.reddit.com/r/ToolBand/comments/mdisva)
- [Community discussion of Pneuma/modern Adam Jones modulation](https://www.reddit.com/r/ToolBand/comments/1bqx69r)

## Flex Prime implementation

`S1 Drive (bypassed) -> NAM: Diezel VH4 Ch3 Low Gain -> AIR Delay -> Analog Flanger`

- **S1 Drive — Heavy:** Level 55%, Drive 68%, Tone 40%; bypassed for the cleaner passage and assigned to its own latching footswitch for the heavy mode.
- **NAM:** `DzlVH4_ch3_LowGain1 FullRig`; full-rig VH4 channel 3/V30 cabinet capture. Use guitar volume to clean it further.
- **AIR Delay — Default Mono:** 481 ms, feedback 10%, mix 15%, high-pass 200 Hz, tails off. This produces roughly one audible repeat.
- **Analog Flanger — Simple:** rate 0.21 Hz, feedback -0.50, mix 35%, depth 79%.
- The Flex Prime permits one NAM block in this rig, so the S1 Drive provides the practical clean/heavy transition rather than loading two VH4 captures.

## Footswitch use

- **S1 DRIVE:** clean/low-gain versus heavy mode.
- **AIR DEL:** delay on/off for sections that need the repeated figure.
- **AN FLNG:** modulation on/off.
- NAM remains active throughout.

## Guitar and performance

- Les Paul-style bridge humbucker.
- Drop D tuning.
- Use the guitar volume around 5-7 for the cleaner voice and full for heavy passages.
- Tight left-hand muting and controlled pick attack are more important than adding gain.

## Validation targets

- The low end should be firm rather than oversized; reduce NAM bass before raising the gate.
- One delay repeat should support the rhythmic figure without creating a second melody.
- If heavy mode is fizzy, lower S1 Tone before changing the VH4 capture.
