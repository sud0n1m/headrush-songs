# The Pretender - Foo Fighters

## Saved rig

`The Pretender - Foo Fighters`

## Research summary

The production is a dense wall of layered guitars, so a single live guitar must emphasize tight low end, broad midrange, and controlled gain instead of trying to reproduce every overdub. Era rigs pair Vox cleans with Mesa/Rectifier-family dirty amps; this profile targets the full-band distorted section.

Sources: [Sound On Sound interview with mixer Rich Costey](https://www.soundonsound.com/techniques/secrets-mix-engineers-rich-costey), [Foo Fighters interview on amp-driven gain and AC30 use](https://www.fooarchive.com/features/guitarplayer99.htm).

## Flex Prime implementation

`S1 Drive -> NAM: Factory Molten Red -> [bypassed 4x12 cab] -> AIR Reverb`

- **S1 Drive — Boost:** level 65%, drive 0%, tone 66%.
- **NAM — `_AMP_ DREC.G-DIO-BLD-RED-VNT Factory Molten Red - SM57`:** Mesa/Boogie Dual Rectifier Revision G, Red Vintage mode, silicon rectifier, bold power, full-rig SM57 capture; gate, EQ, and Normalize on, input/output 0, EQ flat.
- **Cab — +4x12 65W:** retained in the saved layout but bypassed because the NAM already includes a Mesa oversized 4x12 and microphone.
- **AIR Reverb — +Studio:** 1.2 seconds, size 50%, mix 16%, color 8010 Hz.

## Tone3000 decision

Selected Tone3000 pack **Mesa Boogie Dual Rectifier Revision G (6L6) community pack** by `2dor`, tagged `amp-cab`. The `Factory Molten Red` A2 model uses the less-scooped Red Vintage mode and a real Mesa oversized straight 4x12 miked with an SM57. That is a better one-guitar approximation of the record's dense distorted wall than a default Rectifier model, while the zero-drive S1 block remains available as a tightening boost.

## Guitar and validation

Use a bridge humbucker and Drop D tuning. Palm-muted notes must stay separate; if the part turns fizzy, reduce the NAM Input or S1 level before cutting treble with the NAM EQ. The saved rig targets the loud sections, so use the guitar volume or a separate clean rig for the sparse opening.
