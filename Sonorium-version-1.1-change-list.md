# SONORIUM 1.1 — CHANGE LIST

- sonorium now enables the creation of 16 hotspots per axis instead of the 12 hotspots used in version 1.0; (only implemented on midi output, yet...)

- 2D matrices are now correctly recalled with presets (it seemed that they were recalled but jit.matrix was not updated); (watch out: does "s update_2Dmatrix" really needs 5*deferlow???)

- DSP on/off state is now stored with presets;
