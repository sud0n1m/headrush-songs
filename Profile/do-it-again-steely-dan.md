# Do It Again - Steely Dan

## Saved rig

`Do It Again - Steely Dan`

## Research summary

Denny Dias played the famous solo on a rented Coral/Danelectro electric sitar. The physical instrument's buzzing bridge cannot be reproduced exactly by an ordinary guitar, so this preset combines acoustic resonance and restrained ring modulation as a practical approximation.

Sources: [Denny Dias on the rented electric sitar](https://www.guitarworld.com/artists/guitarists/steely-dan-denny-dias-on-the-do-it-again-solo), [song personnel and electric-sitar credit](https://en.wikipedia.org/wiki/Do_It_Again_%28Steely_Dan_song%29).

## Flex Prime implementation

`Acoust Sim -> Ring Mod -> 64 Black Lux Norm -> 1x12 Black Panel Lux -> AIR Reverb`

- **Acoust Sim — Standard Bright:** level 30%, body 50%, tone 100%, Standard mode.
- **Ring Mod — Medium:** 722 Hz, mix 35%, tone 60%.
- **Amp — +64 Black Lux Norm:** treble 50%, bass 50%, volume 50%, vibrato off.
- **Cab — +1x12 Black Panel Lux:** Cond 87, on-axis, breakup 0%, gain 0 dB.
- **AIR Reverb — +Room:** 0.7 seconds, size 49%, mix 23%, color 2679 Hz.

## Tone3000 decision

HeadRush fallback retained. The source is a Coral/Danelectro electric sitar, whose bridge creates the essential buzz. No amp capture can manufacture that physical behavior from a normal guitar, and the original amplifier is not established strongly enough to justify a specific NAM. The editable Deluxe-style model therefore remains a practical, explicitly non-forensic finishing stage for the simulator and ring modulator.

## Guitar and validation

Use a bridge pickup and pick close to the bridge. Favor precise, almost keyboard-like articulation. If Ring Mod makes the line sound out of tune, reduce Mix before changing frequency; a real electric sitar should bypass the first two blocks.
