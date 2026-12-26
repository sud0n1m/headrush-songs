# When the Curtain Falls - Greta Van Fleet

## Saved rigs

- `When the Curtain Falls - Greta Van Fleet` (built-in amp and cab)
- `When the Curtain Falls - Greta Van Fleet NAM` (NAM capture, same effects and switches)

**Status:** provisional. Balanced against professional rigs on the pedal, not matched to the recording and not yet approved by ear.

## Research summary

The most driven rig of the set, for the riff, bends and full chords.

The amp used on this recording is not confirmed. Live, Jake Kiszka is known for a 1961 Gibson Les Paul (SG body) and Marshall Astoria amps, with KT66 tubes, fairly low gain, and a Rangemaster-style treble booster for drive.

Sources:

- [Premier Guitar: Greta Van Fleet Rig Rundown, 2021](https://www.premierguitar.com/videos/rig-rundown/greta-van-fleet-2021)
- [Musicstrive: Greta Van Fleet guitar tone](https://musicstrive.com/greta-van-fleet-guitar-tone)
- [Guitar World: Kiszka on using combo amps for *Starcatcher*](https://www.guitarworld.com/news/jake-kiszka-greta-van-fleet-starcatcher-combo-amps)

## Flex Prime implementation

### Built-in amp

`Treble Booster (bypassed) -> Amp -> Cab -> Tape Echo (bypassed) -> Eleven Reverb`

- **Treble Booster** (off; switch 1): boost 25%, block mix 50%, post gain -1 dB.
- **Amp - 69 Plexiglas 100W:** gain A 44%, gain B 40%, bass 25%, mid 60%, treble 50%, presence 48%.
- **Cab - 4x12 Green 20W:** Dyn 57 and Dyn 421 blended; EQ +2.5 dB at 1700 Hz, low cut 60 Hz, high cut 5000 Hz.
- **Tape Echo** (off; switch 2): 312 ms, mix 20%, feedback 22%, post gain 1.6 dB.
- **Eleven Reverb - Small Room** (switch 3): mix 11%, decay 35%.
- **Rig output:** 2.1 dB.

### NAM version

`Treble Booster (bypassed) -> NAM -> Tape Echo (bypassed) -> Eleven Reverb`

- **NAM:** `MRSH SA100 I Edge BAL CAB.nam` (1966 Marshall JTM45/100, full rig, by AmalgamAudio), from [Tone3000](https://www.tone3000.com/search). Input 3.5 dB, bass 3.5, middle 3.5, treble 5, normalize on, gate off, high cut 8000 Hz.
- **Effects:** same as above. **Rig output:** 2.4 dB.

The capture is not included. Download it from Tone3000 and keep its filename.

## Guitar and performance

- Tuned for a bridge humbucker with guitar volume and tone at 10.
- Switch 4 opens the tuner.

## Validation targets

- The two-step bend should sing without fizz. If it hisses, lower the cab low-pass.
- Compare with the recording at the same volume before changing EQ.
- Turn on each switch alone and together, and check for volume jumps.
