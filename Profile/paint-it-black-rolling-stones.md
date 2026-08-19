# Paint It Black - The Rolling Stones

## Saved rig

`Paint It Black - The Rolling Stones`

## Research summary

Brian Jones played the recording's defining hook on a real sitar; Keith Richards and Jones also supplied electric and acoustic guitar layers. A normal guitar processor cannot reproduce the sympathetic strings and bridge buzz exactly, so this rig is an intentionally metallic stage approximation rather than a claim that the record used these effects.

Sources: [Time Is On Our Side session notes and quotations](https://www.timeisonourside.com/SOPaintIt.html), [Keith Richards on Brian Jones and the sitar](https://www.guitarworld.com/features/keith-richards-10-riffs).

## Flex Prime implementation

`Acoust Sim -> Ring Mod -> 66 AC Hi Boost -> 2x12 AC Blue -> AIR Reverb`

- **Acoust Sim — Standard Bright:** level 30%, body 50%, tone 100%, Standard mode.
- **Ring Mod — Soft:** 200 Hz, mix 50%, tone 30%.
- **Amp — +66 AC Hi Boost:** treble 50%, bass 50%, cut 0%, Brilliant and Normal volumes 50%.
- **Cab — +2x12 AC Blue:** Cond 87, on-axis, breakup 0%, gain 0 dB.
- **AIR Reverb — +Room:** 0.7 seconds, size 49%, mix 14%, color 2679 Hz.

## Tone3000 decision

HeadRush fallback retained. The record's defining timbre is Brian Jones' real sitar, not a captured guitar amplifier. A fixed NAM would make it harder to tune the metallic approximation without recreating the sympathetic strings or buzzing bridge. The editable AC-style amp and cab stay as a neutral bright finishing stage after `Acoust Sim` and `Ring Mod`; they are not presented as the original recording chain.

## Guitar and validation

Use a bright bridge or middle pickup and pick close to the bridge. Let notes ring into one another to imitate sympathetic resonance. If the pitch becomes clangy or out of tune, reduce Ring Mod mix; if a real electric sitar is available, bypass both Acoust Sim and Ring Mod.
