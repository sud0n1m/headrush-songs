# Heat Above - Greta Van Fleet

## Saved rig

- `Heat Above - Greta Van Fleet`

**Status:** provisional. Balanced against professional rigs on the pedal, not matched to the recording and not yet approved by ear.

## Research summary

An acoustic simulation, so an electric guitar can cover the acoustic strumming part.

Jake Kiszka's main acoustic in Premier Guitar's 2021 Rig Rundown is a Gibson J-45. This rig imitates an acoustic in general, not that guitar.

Sources:

- [Premier Guitar: Greta Van Fleet Rig Rundown, 2021](https://www.premierguitar.com/videos/rig-rundown/greta-van-fleet-2021)
- [Musicstrive: Greta Van Fleet guitar tone](https://musicstrive.com/greta-van-fleet-guitar-tone)
- [Guitar World: Kiszka on using combo amps for *Starcatcher*](https://www.guitarworld.com/news/jake-kiszka-greta-van-fleet-starcatcher-combo-amps)

## Flex Prime implementation

`Gray Comp (bypassed) -> Acoust Sim -> Para EQ -> Eleven Reverb -> Tape Echo (bypassed)`

- **Gray Comp** (off; switch 1): sustain 15%, post gain 6 dB.
- **Acoust Sim - Standard:** body 45%, tone 65%; block EQ +5 dB at 5000 Hz.
- **Para EQ:** -8 dB at 230 Hz, +6 dB at 2200 Hz, +5 dB at 3500 Hz.
- **Input gate:** threshold -66 dB.
- **Tape Echo** (off; switch 2): 432 ms, mix 14%, feedback 20%, post gain 0 dB.
- **Eleven Reverb - Studio** (switch 3): mix 20%, decay 45%.
- **Rig output:** 14.6 dB.

## Guitar and performance

- Tuned with the middle position (both pickups) of a humbucker guitar.
- Switch 4 opens the tuner.

## Validation targets

- Strum hard and check the output meter. This rig has the sharpest peaks of the set.
- Compare with the recording at the same volume before changing EQ.
- Turn on each switch alone and together, and check for volume jumps.
