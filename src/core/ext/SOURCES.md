# Where the files in src/core/ext come from

These are copies of the plugin cores so CatRack builds on its own. Keep each one identical to its plugin repo.
When a plugin core changes, copy it here (or, when CatRack needs something the plugin does not, add it to the
plugin's core as an option that is off by default, then copy). Never edit a copy only here.
The private repo SpeakingColors/studio87musicstuff checks this on every snapshot: `python3 fx/tools/check_catrack_ext.py`.

| File here | Source repo | Source path | Rack-only setting (set in Units.h) |
|---|---|---|---|
| Apurrr2500.h | Apurrr2500 | src/core/Apurrr2500.h | |
| FetlinePounce.h | FetlinePounce | src/core/FetlinePounce.h | |
| Furchild.h | Furchild | src/core/Furchild.h | |
| HairballCore.h | hairball | src/core/HairballCore.h | |
| HairballParams.h | hairball | src/core/HairballParams.h | |
| LapCat2A.h | LapCat2A | src/core/LapCat2A.h | |
| MxCore.h | Meowximizer | src/maximizer/MxCore.h | |
| Pawltec.h | Pawltec | src/core/Pawltec.h | `limit = false`: no 0 dBFS limiter between rack units |
| PunchPaw.h | PunchPaw | src/core/PunchPaw.h | `setLookMaxMs(5)`: the rack's 0 to 5 ms lookahead knob |
| Purrrstressor.h | Purrrstressor | src/core/Purrrstressor.h | |
| ScfxAnalysis.h | scratchcatfx-vst | src/core/ScfxAnalysis.h | |
| ScfxDeck.h | scratchcatfx-vst | src/core/ScfxDeck.h | `setRingSeconds(20)`: 20 s of input instead of 60 s |
| ScfxDsp.h | scratchcatfx-vst | src/core/ScfxDsp.h | |
| ScfxEngine.h | scratchcatfx-vst | src/core/ScfxEngine.h | |
| ScfxPurrColour.h | scratchcatfx-vst | src/core/ScfxPurrColour.h | |
| ShimmerReverb.h | Purrrverb | src/Reverb.h | |
| ShimmerDecayMap.h | Purrrverb | src/DecayMap.h | |
| RackPorts.h | (CatRack's own) | JUCE-free ports of Meowbass, Fat Cat, Cat Crusher | |
