# Wicked Game - Chris Isaak

## Saved rig

`Wicked Game - Chris Isaak`

## Research summary

James Calvin Wilsey recorded the lead on a Strat-style guitar through a 1964 Fender Deluxe miked with an SM57. The mono track fed a TC 2290 pre-delay and then an Eventide H3000 Rich Chorus program. The Flex Prime now uses a captured Deluxe Reverb combo rather than a generic editable amp, followed by stereo multi-chorus, multitap triplet delay, and short studio reverb.

Sources: [Mix interview with engineer Mark Needham](https://www.mixonline.com/recording/classic-tracks-chris-isaaks-wicked-game-365028), [James Wilsey interview](https://www.joseperdicion.com/interview-james-wilsey-chris-isaak-wicked-game/).

## Flex Prime implementation

`DynIII Comp -> NAM: Deluxe Reverb -> [bypassed 1x12 cab] -> Multi Chorus -> Multi Delay -> AIR Reverb`

- **DynIII Comp — +Default:** threshold -21.6 dB, attack 4.01 ms, release 50 ms, ratio 4:1, knee 15 dB, gain +2.4 dB.
- **NAM — `Deluxe Reverb`:** Tone3000 A2 full-rig capture; gate, EQ, and Normalize on, input/output 0, EQ flat.
- **Cab — +1x12 Black Panel Lux:** retained in the saved layout but bypassed because the NAM already includes the speaker and microphone.
- **Multi Chorus — St 4 Light:** 0.6 Hz, depth 40%, mix 30%, width 100%, four voices.
- **Multi Delay — Triplets:** 419 ms, feedback 18%, mix 22%, 1/6-ratio four-tap pattern, BP Wide, stereo.
- **AIR Reverb — +Studio:** 1.2 seconds, size 50%, mix 22%, color 8010 Hz.

## Tone3000 decision

Selected Tone3000 pack **Fender Deluxe Reverb (A2)** by `sdatkinson`, tagged `amp-cab`. The capture is the Vibrato input at volume 5, treble 6, and bass 5. Its downloadable model keeps the original name `Deluxe Reverb`. This is closer to the documented 1964 Deluxe/SM57 foundation than the previous `64 Black Lux Norm` model, and a full-rig capture avoids guessing at the speaker and mic response.

## Guitar and validation

Use a Strat neck pickup, gentle whammy-bar vibrato, and wide spaces between phrases. The delayed repeats should bloom after the note without hiding its initial attack. If it becomes glossy rather than lonely, reduce chorus mix before reducing delay.
