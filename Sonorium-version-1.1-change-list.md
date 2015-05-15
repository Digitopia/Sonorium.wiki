# SONORIUM 1.1 — CHANGE LIST

- sonorium now enables the creation of 16 hotspots per axis instead of the 12 hotspots used in version 1.0; (only implemented on midi output, yet...)

- 2D matrices are now correctly recalled with presets (it seemed that they were recalled but jit.matrix was not updated); (watch out: does "s update_2Dmatrix" really needs 5*deferlow???)

- DSP on/off state is now stored with presets;

- sampler_interface.maxpat: dropfile only allows AIFF and WAV file types

- sampler_interface.maxpat: dropfile now gives a boot path type

- sonorium.maxpat: all paths conformed to boot type (ex: /Applications/Sonorium instead of "Macintosh HD:/Applications/Sonorium")

- added ~/patchers/utilities folder with an example of how to control Sonorium remotely and a patch to draw custom grid matrices