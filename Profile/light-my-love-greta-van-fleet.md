# Light My Love - Greta Van Fleet

## Saved rigs

- `Light My Love - Greta Van Fleet` (built-in amp and cab)
- `Light My Love - Greta Van Fleet NAM` (NAM capture, same effects and switches)

**Status:** provisional. Balanced against professional rigs on the pedal, not matched to the recording and not yet approved by ear.

## Research summary

Clean and wide, with a hall reverb for picked chords.

The amp used on this recording is not confirmed. A clean Fender-style amp was chosen for the sound, not from documented studio gear.

Sources:

- [Premier Guitar: Greta Van Fleet Rig Rundown, 2021](https://www.premierguitar.com/videos/rig-rundown/greta-van-fleet-2021)
- [Musicstrive: Greta Van Fleet guitar tone](https://musicstrive.com/greta-van-fleet-guitar-tone)
- [Guitar World: Kiszka on using combo amps for *Starcatcher*](https://www.guitarworld.com/news/jake-kiszka-greta-van-fleet-starcatcher-combo-amps)

## Flex Prime implementation

### Built-in amp

`Treble Booster (bypassed) -> Amp -> Cab -> Tape Echo (bypassed) -> Eleven Reverb`

- **Treble Booster** (off; switch 1): boost 25%, block mix 50%, post gain -3.5 dB.
- **Amp - 65 Black Prince Rev:** gain A 63%, gain B 44%, bass 35%, mid 50%, treble 35%, presence 50%.
- **Cab - 1x12 Black Panel Lux:** Dyn 57 and Dyn 421 blended; EQ low cut 60 Hz, high cut 7000 Hz.
- **Tape Echo** (off; switch 2): 395 ms, mix 18%, feedback 24%, post gain 0 dB.
- **Eleven Reverb - Rich Hall** (switch 3): mix 22%, decay 45%.
- **Rig output:** 5.6 dB.

### NAM version

`Treble Booster (bypassed) -> NAM -> Tape Echo (bypassed) -> Eleven Reverb`

- **NAM:** `NEW VERSION X Fender DRRI X Clean X SM57 _ Royer R-121 _No Room_ X Full Rig.nam` (Fender Deluxe Reverb reissue, clean, full rig, by desmondstudio), from [Tone3000](https://www.tone3000.com/search). Input 2 dB, bass 6.5, middle 4.5, treble 6.5, normalize on, gate off, high cut 8000 Hz.
- **Effects:** same as above. **Rig output:** -1.2 dB.

The capture is not included. Download it from Tone3000 and keep its filename.

## Guitar and performance

- Tuned with the neck pickup of a humbucker guitar.
- Switch 4 opens the tuner.

## Validation targets

- Picked notes should stay clear above the reverb. If they wash out, lower the reverb mix.
- Compare with the recording at the same volume before changing EQ.
- Turn on each switch alone and together, and check for volume jumps.
