Note that the following information applies only to version beta-0.16 or higher!
 

Sonorium uses two pattrstorage objects: one for the output configurations (sampler, midi, etc.) and other for sonorium parameters (x, y, z, depth min and max, etc..).

Sonorium presets are maintained in one folder. The folder name must be the same as the sonorium preset file (.json). Each preset from this file has a corresponding preset file (.json) for the output configurations that is loaded whenever a preset is selected in sonorium. 

Besides saving each output preset in one single preset file, sonorium also saves the 2D matrix (.jxf) used to calculate the virtual grid in a similar manner. 

Matrix files and output preset files are appended with a numeration that corresponds to the sonorium preset.
Example -   
preset folder: "sonorium_presets"; 
sonorium preset file: "sonorium_presets.json";
output preset file: "01_sonorium_presets.json" (corresponding to sonorium preset slot number 1);
matrix file: "01_sonorium_presets.jxf" (corresponding to sonorium preset slot number 1 ).
