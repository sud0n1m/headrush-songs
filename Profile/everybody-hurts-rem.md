# Everybody Hurts - R.E.M.

## Saved rig

`Everybody Hurts - R.E.M.`

## Research summary

The central guitar is a clean steel-string acoustic part, not the usual jangly R.E.M. electric sound. This preset is for playing that part on an electric guitar; a real acoustic with a good microphone remains the more accurate source.

Sources: [contemporary R.E.M. interview on the song's creation](https://www.independent.co.uk/news/business/automatic-pilots-for-rem-success-came-gradually-but-they-still-don-t-know-what-hit-them-peter-buck-and-mike-mills-tell-of-the-fans-the-frustrations-and-the-baseball-1559438.html), [Song Exploder transcript](https://songexploder.net/transcripts/rem-transcript.pdf).

## Flex Prime implementation

`Acoust Sim -> DynIII Comp -> AIR Reverb`

- **Acoust Sim — Jumbo:** level 50%, body 50%, tone 50%, Jumbo mode.
- **DynIII Comp — +Default:** threshold -21.6 dB, attack 4.01 ms, release 50 ms, ratio 4:1, knee 15 dB, gain +2.4 dB.
- **AIR Reverb — +Room:** 0.7 seconds, size 49%, mix 18%, color 2679 Hz.

## Tone3000 decision

No NAM block. The recorded foundation is steel-string acoustic guitar, so an amp capture would move the sound away from the source. The `Acoust Sim` block addresses the actual limitation—playing the part on an electric guitar—while compression and short room ambience provide the useful finishing controls.

## Guitar and validation

Use a neck or middle single coil and play the arpeggio evenly. Avoid excessive sustain between chord tones. If the simulator sounds plasticky, lower its Tone control and use less compression rather than adding an amp block.
