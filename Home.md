# Sapling Randomizer usage
For general instructions on how to install and invoke the add-on, see the [main page](https://github.com/ThomasRadeke/sapling-randomizer). Don't forget to activate "Sapling Tree Gen", too!

## What the options do

![Sapling Randomizer 0.1.0 invokation dialog]( https://raw.githubusercontent.com/ThomasRadeke/sapling-randomizer/master/sapling-randomizer_dialog_0.1.0.png )

### Preset
Choose an existing preset for the original "Sapling" add-on to use. You can add your own presets to this list by exporting a preset using "Sapling". (Known issue: for the .py files to show up in the Preset drop-down, they must be located in the Blender add-ons/curve_add_sapling/presets/ directory. User preset directories don't work yet.) Based on the selected preset, random seeds will be passed to Sapling while generating.
### Number of Saplings
How many trees to generate via Sapling.
### Spread
Controls the amount of space that the newly-generated trees will occupy around the center of the scene. (Known issue: 3D cursor is currently ignored.) Enabling "Relative Spread" will try to calculate the proper amount of spread based on the entered number and the number of saplings, so you don't have to change "Spread" to a bigger number just because you want more trees.
### Random Seed
This number will be used both for the randomized placement of new trees and passed to "Sapling" as random seed for the tree generator itself.
### Maximum Branch Levels
Restrict the maximum number of branch levels from your selected preset with this. If your preset has a branch level lower than this number, it will do nothing. Use this setting with caution - some built-in presets use a branch level of 4 and can take several minutes to generate just a couple of trees! Try with a low number of saplings before allowing many branch levels.
### Generate Leaves, Leaf Shape
Control if you want leaves to be generated at all. This option overrides the setting inside your preset. The Leaf Shape drop-down was copied directly from Sapling's code, to allow for all of their settings. The DupliFace and DupliVert options have to be configured manually after generating, which makes them not really useful right now.