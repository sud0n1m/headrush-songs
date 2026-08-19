# Say It Ain't So - Weezer

## Saved rig

`Say It Ain't So - Weezer`

## Research summary

Blue Album sources consistently point to vintage Gibson guitars and a Mesa/Boogie Mark I-era amplifier, with a deliberately dry recording philosophy. The selected NAM is an exact Mark I circuit model. A Greenback-style 4x12 approximates the Marshall cabinet associated with Rivers Cuomo's early rig. The switchable distortion block is a practical one-board substitute for changing the Mark I from clean input to its driven voice.

Sources:

- [Guitar.com: gear used on Weezer's Blue Album](https://guitar.com/features/artist-rigs/the-gear-used-by-rivers-cuomo-on-weezers-blue-album/)
- [Guitar.com interview with Rivers Cuomo](https://guitar.com/features/interview-weezer-keep-fishin/)
- [Los Angeles Times: Blue Album oral history](https://www.latimes.com/entertainment-arts/music/story/2024-03-25/weezer-blue-album-oral-history-30th-anniversary-rivers-cuomo)

## Flex Prime implementation

`D1 Dist (bypassed) -> NAM: Mesa/Boogie Mark I clean -> 4x12 Green 25W Cab`

- **D1 Dist — Crunch:** Level 55%, Dist 35%, Tone 50%; bypassed for the intro/verse and enabled for chorus/solo.
- **NAM:** `FULL-100w_MESA_BoogieMarkI-IN2`; Mark I clean input with preamp and power amp, no speaker simulation. Gate/EQ/normalize on, EQ flat.
- **Cab:** HeadRush 4x12 Green 25W, Dyn 57 on-axis, breakup 0%, output and amp gain 0 dB.
- No reverb or delay.

## Guitar and performance

- Use a Gibson-style neck humbucker for the clean opening; switch to the bridge humbucker for the loud chorus and solo if practical.
- E-flat standard is a useful performance starting point; confirm against the version being played.
- Favor firm downstrokes and allow the clean double-stops to ring without ambience.

## Validation targets

- The clean intro should be thick but dry, with no modern glassy scoop.
- Enabling D1 Dist should add density without a large volume jump.
- If the chorus is too pedal-like, lower Dist and raise NAM input slightly.
