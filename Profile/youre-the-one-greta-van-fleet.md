# You're the One - Greta Van Fleet

## Saved rigs

- `You're the One - Greta Van Fleet` (built-in amp and cab)
- `You're the One - Greta Van Fleet NAM` (NAM capture, same effects and switches)

**Status:** provisional. Balanced against professional rigs on the pedal, not matched to the recording and not yet approved by ear.

## Research summary

Nearly clean, with a little edge on hard strums.

The amp used on this recording is not confirmed. Live, Jake Kiszka is known for a 1961 Gibson Les Paul (SG body) and Marshall Astoria amps, with KT66 tubes, fairly low gain, and a Rangemaster-style treble booster for drive.

Sources:

- [Premier Guitar: Greta Van Fleet Rig Rundown, 2021](https://www.premierguitar.com/videos/rig-rundown/greta-van-fleet-2021)
- [Musicstrive: Greta Van Fleet guitar tone](https://musicstrive.com/greta-van-fleet-guitar-tone)
- [Guitar World: Kiszka on using combo amps for *Starcatcher*](https://www.guitarworld.com/news/jake-kiszka-greta-van-fleet-starcatcher-combo-amps)

## Flex Prime implementation

### Built-in amp

`Treble Booster (bypassed) -> Amp -> Cab -> Tape Echo (bypassed) -> Eleven Reverb`

- **Treble Booster** (off; switch 1): boost 25%, block mix 50%, post gain -1.5 dB.
- **Amp - 65 J45:** gain A 43%, gain B 30%, bass 25%, mid 70%, treble 45%, presence 32%.
- **Cab - 4x12 Green 20W:** Dyn 57 and Dyn 421 blended; EQ +2 dB at 1800 Hz, low cut 60 Hz, high cut 5000 Hz.
- **Tape Echo** (off; switch 2): 332 ms, mix 16%, feedback 20%, post gain 0 dB.
- **Eleven Reverb - Studio** (switch 3): mix 20%, decay 45%.
- **Rig output:** 3.5 dB.

### NAM version

`Treble Booster (bypassed) -> NAM -> Tape Echo (bypassed) -> Eleven Reverb`

- **NAM:** `MRSH SA100 I Edge BAL CAB.nam` (1966 Marshall JTM45/100, full rig, by AmalgamAudio), from [Tone3000](https://www.tone3000.com/search). Input -5.1 dB, bass 5, middle 4.5, treble 6, normalize on, gate off, high cut 8000 Hz.
- **Effects:** same as above. **Rig output:** 0.7 dB.

The capture is not included. Download it from Tone3000 and keep its filename.

## Guitar and performance

- Tuned with the middle position (both pickups) of a humbucker guitar.
- Switch 4 opens the tuner.

## Validation targets

- Strummed chords should break up only slightly. If they distort, lower the amp gain or NAM input.
- Compare with the recording at the same volume before changing EQ.
- Turn on each switch alone and together, and check for volume jumps.
