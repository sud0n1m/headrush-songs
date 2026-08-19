# Seven Nation Army - The White Stripes

## Saved rig

`Seven Nation Army - The White Stripes`

## Research summary

The apparent bass riff is a guitar shifted down one octave with a DigiTech Whammy. The *Elephant* sessions used Jack White's Kay hollowbody and a Sears Silvertone 1485; the noisy solo adds Big Muff-style fuzz.

Sources:

- [MusicRadar: how Jack White created Seven Nation Army](https://www.musicradar.com/artists/it-was-just-a-challenge-to-myself-im-not-gonna-have-a-chorus-in-this-song-see-if-i-can-get-away-with-it-how-jack-white-created-the-guitar-riff-of-the-century-and-what-is-a-seven-nation-army-anyway)
- [The White Stripes recording feature](https://www.mmusicmag.com/features/07/The-White-Stripes-November-2010.pdf)

## Flex Prime implementation

`Octaves -> Tri Fuzz (bypassed) -> NAM: Silvertone 1485`

- **Octaves — Oct 1:** octave 1 level 99%, octave 2 0%, mix 99% for the main riff.
- **Tri Fuzz — Crushy:** Volume 51%, Sustain 11%, Tone 35%; bypassed by default and available for the solo/noisier passages.
- **NAM:** `STONE 1485 II Dimed FAT CAB`; full-rig Silvertone 1485 capture, gate/EQ/normalize on, EQ flat.

## Guitar and performance

- Use the neck pickup on a hollowbody or a warm neck humbucker if available.
- Standard tuning; play the riff in its normal guitar position and let the octave block create the bass register.
- Keep the main riff dry and percussive. Enable Tri Fuzz only when the arrangement needs the ragged solo voice.

## Validation targets

- Compare octave tracking on slides and open-string transitions.
- The riff should sound like a degraded guitar-derived bass, not a polished synth bass.
- If low notes smear, reduce input level before changing amp EQ.
