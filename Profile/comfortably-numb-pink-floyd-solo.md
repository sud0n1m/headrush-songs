# Comfortably Numb - Pink Floyd (Solo)

## Saved rig

`Comfortably Numb - Pink Floyd (Solo)`

## Research summary

The main/outro solo is built around David Gilmour's Strat bridge pickup, compression, a Ram's Head/Big Muff-family fuzz into a clean Hiwatt, rotating-speaker coloration, delay, and studio ambience. The rotary contribution is easy to overstate, so the implementation blends it at 30% rather than replacing the direct amp voice.

Sources:

- [Guitar World: the Comfortably Numb guitar tone](https://www.guitarworld.com/features/the-secrets-behind-david-gilmours-tone-on-pink-floyds-comfortably-numb)
- [Electro-Harmonix: interview with Gilmour tech Phil Taylor](https://www.ehx.com/blog/guitar-world-magazine-with-phil-taylor-david-gilmours-guitar-tech/)
- [Reverb: how to approach the Comfortably Numb solo](https://reverb.com/ca/news/how-to-nail-gilmours-comfortably-numb-solo)

## Flex Prime implementation

`DynIII Comp -> Tri Fuzz -> NAM: 1972 Hiwatt/Fane -> Rotary -> AIR Delay -> AIR Reverb`

- **DynIII Comp — Attacks:** threshold -18 dB, attack 1.73 ms, release 141 ms, ratio 4:1, knee 15 dB, gain 0 dB.
- **Tri Fuzz — Warm Body:** Volume 55%, Sustain 65%, Tone 45%.
- **NAM:** `HiWatt_full_rig_2`; original 1972 DR103, joined normal/brilliance inputs, Fane cabinet, SM57, full-rig capture. Gate/EQ/normalize on, EQ flat.
- **Rotary — Rover:** running slow, Thru stop mode, balance 0%, mix 30%.
- **AIR Delay — Default Mono:** 481 ms, feedback 25%, mix 18%, tails off.
- **AIR Reverb — Studio:** time 1.9 s, size 50%, mix 18%, color 4688 Hz, tails off.

## Guitar and performance

- Strat-style bridge pickup; a hotter bridge single coil is helpful.
- Standard tuning.
- Use strong bends, slow wide vibrato, and deliberate pauses. Sustain should come from the compressor/fuzz combination, not excessive reverb.

## Validation targets

- Confirm that the direct Hiwatt voice remains present when Rotary is bypassed.
- Delay should be audible after held notes but not obscure fast phrases.
- If the lead disappears in a mix, raise mids or reduce reverb before increasing fuzz volume.
