# Sultans of Swing - Dire Straits

## Saved rig

`Sultans of Swing - Dire Straits`

## Research summary

The classic track centers on Mark Knopfler's 1961 Strat and a brown Fender Vibrolux-style amp. Contemporary accounts describe only compression and reverb around the core sound. The preset therefore stays deliberately simple.

Sources: [engineer-based Vibrolux research](https://www.mk-guitar.com/2009/01/13/mark-knopflers-sultans-of-swing-amp-the-brown-fender-vibrolux/), [MusicRadar history of the recording](https://www.musicradar.com/artists/guitarists/i-said-youve-got-to-be-joking-you-cant-put-out-a-record-about-a-trad-band-playing-in-a-pub-and-expect-it-to-sell-the-story-of-the-classic-dire-straits-song-thats-often-imitated-but-rarely-mastered).

## Flex Prime implementation

`DynIII Comp -> 64 Black Lux Norm -> 1x12 Black Panel Lux -> Spring Reverb`

- **DynIII Comp — +Default:** threshold -21.6 dB, attack 4.01 ms, release 50 ms, ratio 4:1, gain +2.4 dB.
- **Amp — +64 Black Lux Norm:** treble 50%, bass 50%, volume 50%, vibrato off.
- **Cab — +1x12 Black Panel Lux:** Cond 87, on-axis, breakup 0%, gain 0 dB.
- **Spring Reverb — Mn Light:** decay 2.0 seconds, tone 3.2 kHz, mix 30%, mono.

## Tone3000 decision

HeadRush fallback retained. The target is specifically the early brown 6G11 Vibrolux, but the Flex Prime Tone3000 search did not return a credible capture of that circuit. Results were later black-panel Vibroverb/Vibrolux-family models or unrelated substitutes. The editable `64 Black Lux Norm` plus 1x12 cab is less exact on paper, but it is predictable, clean, and easy to trim for Knopfler's attack without pretending a different capture is the documented amp.

## Guitar and validation

Use Strat position two (bridge plus middle), no pick, and a controlled thumb-and-fingers attack. Notes should pop and then relax; if they remain too sharp, reduce guitar tone before adding more compression.
