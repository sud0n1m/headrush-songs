# Black Smoke Rising - Greta Van Fleet

## Saved rigs

- `Black Smoke Rising - Greta Van Fleet` (built-in amp and cab)
- `Black Smoke Rising - Greta Van Fleet NAM` (NAM capture, same effects and switches)

**Status:** provisional. Balanced against professional rigs on the pedal, not matched to the recording and not yet approved by ear.

## Research summary

More open crunch, so the chord slides and ringing chords keep their shape.

The amp used on this recording is not confirmed. Live, Jake Kiszka is known for a 1961 Gibson Les Paul (SG body) and Marshall Astoria amps, with KT66 tubes, fairly low gain, and a Rangemaster-style treble booster for drive.

Sources:

- [Premier Guitar: Greta Van Fleet Rig Rundown, 2021](https://www.premierguitar.com/videos/rig-rundown/greta-van-fleet-2021)
- [Musicstrive: Greta Van Fleet guitar tone](https://musicstrive.com/greta-van-fleet-guitar-tone)
- [Guitar World: Kiszka on using combo amps for *Starcatcher*](https://www.guitarworld.com/news/jake-kiszka-greta-van-fleet-starcatcher-combo-amps)

## Flex Prime implementation

### Built-in amp

`Treble Booster (bypassed) -> Amp -> Cab -> Tape Echo (bypassed) -> Eleven Reverb`

- **Treble Booster** (off; switch 1): boost 25%, block mix 50%, post gain -3.8 dB.
- **Amp - 65 J45:** gain A 52%, gain B 42%, bass 20%, mid 70%, treble 65%, presence 58%.
- **Cab - 4x12 Green 20W:** Dyn 57 and Dyn 421 blended; EQ +3.5 dB at 1800 Hz, low cut 60 Hz, high cut 5500 Hz.
- **Tape Echo** (off; switch 2): 385 ms, mix 18%, feedback 20%, post gain 2.3 dB.
- **Eleven Reverb - Medium Room** (switch 3): mix 16%, decay 45%.
- **Rig output:** -0.7 dB.

### NAM version

`Treble Booster (bypassed) -> NAM -> Tape Echo (bypassed) -> Eleven Reverb`

- **NAM:** `MRSH SA100 I Edge BAL CAB.nam` (1966 Marshall JTM45/100, full rig, by AmalgamAudio), from [Tone3000](https://www.tone3000.com/search). Input 0.9 dB, bass 3.5, middle 3, treble 6, normalize on, gate off, high cut 8000 Hz.
- **Effects:** same as above. **Rig output:** 0.6 dB.

The capture is not included. Download it from Tone3000 and keep its filename.

## Guitar and performance

- Tuned for a bridge humbucker with guitar volume and tone at 10.
- Switch 4 opens the tuner.

## Validation targets

- It should clean up when you pick softly or roll the guitar volume back to about 6.
- Compare with the recording at the same volume before changing EQ.
- Turn on each switch alone and together, and check for volume jumps.
