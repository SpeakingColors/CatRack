# CatRack roadmap

Version 0.1.4 is a test build. This list says plainly what the approved mockup (`docs/mockup/CatRack.html`) shows that this version does not do, and what is approximate or unverified.

## Done in 0.1.4
- Unit cores synced with the standalone plugins: Pawltec (ADAA tube stage, latency 40 to 72 samples; the rack turns its 0 dBFS output limiter off so units keep headroom), LapCat2A (newer cell and tube code; the rack uses the 4x, linked mode as before), Scratch Cat FX deck and Shimmer Reverb (same sound). PunchPaw's lookahead moved into the PunchPaw plugin core as an option that is off there, so both repos now share one file. `src/core/ext/SOURCES.md` lists where every copied core comes from.

## Done in 0.1.3
- Purr Drive, Purr Trans and Purr Fuzz now run at 4x oversampling with zero latency (the Hairball half-band filters) plus first order ADAA. Worst case aliasing at full drive went from -33 to -43 dB down to -64 to -83 dB (measured in `tests/test_core.cpp`). These units no longer add any latency.

## Not in the rack (by design)
Cat Spacer, Stretch Cat and Copycat are standalone plugins, not rack units, so the unit browser does not list them. Their entries stay reserved in the unit table so old saved racks keep loading. Two mockup factory chains used Cat Spacer (Mega Trance Lead, Mega Freeze FX) and are left out; 23 factory chains ship.
- The mockup's preview rig (built-in test sounds and audio file preview) is not in the plugin: the real audio from the host is used.
- The mockup's bypass desaturation effect on the window is not drawn.
- When twelve single units overflow the signal path strip, the chips shrink instead of the mockup's exact wrap.

## Approximate or our own choices (not measured against hardware)
- Soft Clip, the Furchild and LapCat2A warmth stage and the parameter mappings of units that wrap a sibling plugin's core are our own choices. Apurrr2500 and Purrrstressor mappings are approximate.
- PunchPaw: Lookahead (0 to 5 ms) sets how far ahead the detector listens. The unit always delays the audio by a fixed 5 ms plus 32 samples, so the latency does not change when you move the knob.
- Units added in 0.1.1 (Hairball, Shimmer Reverb and Delay, Scratch Cat FX, Meowximizer, Cat Crusher, Fat Cat, Meowbass) use the DSP of the standalone plugins. Cat Crusher, Fat Cat and Meowbass were rewritten without JUCE, so their oversampling is the zero latency half-band filters of Hairball instead of JUCE's, they report no latency, and they are not a bit for bit match of the plugins. Scratch Cat FX keeps a 20 second ring of the input (the plugin keeps 60). Shimmer Reverb has the five types of the mockup (the plugin has more). Meowximizer's Nasty range is off.
- Controls: a unit with more than nine controls shows them on two pages, as the mockup does.
- The EQ display curves and the "level" read-out in the unit displays follow the mockup's drawing model; they are not a measured frequency response of the audio.
- The brand name in the header uses the ExtraBold Italic cut of Barlow Condensed (the mockup asks for 700 italic).
- The tail length reported to the host (2.5 s) is a guess, not measured.
- A parallel pair keeps its Dry/Wet per row position.

## Not verified
- Nobody has listened to this build by ear on real material.
- Not tested in real DAWs (only the pluginval validator in CI) and the installers are not tested on real machines.
