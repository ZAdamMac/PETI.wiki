As a way to shorthand a number of relatively static data points pertaining to each "evolutionary" stage of the pet, it is convenient to have an array of structures which handle the data that will be the same for every given playthrough. Every possible "form" of the pet must be represented by a stage object, so death and egg must also be defined stages.

This allows some pet forms to be "reborn" or to be terminal as the developer desires.

At present, the hope is to implement the following items in order to support planned features:
- an ID, unique to the stage as a reference point.
- `phase` - integer number describing the phase-of-life of the character for animation purposes. 0 for egg, 1 for baby, 2 for adolescent, 3 for adult, 4 for senior.
- bit/bool `size` which controls if the character is represented by a single char or a 2x2 grid of chars.
- `animation`, a char array that shows up to two frames of idle animation. The frames will replace each other on screen refresh.
- `Face Right`, a char array that shows the character facing to the right. This is to be used for the demonstrator game.
- `animation_eating`, a char array that shows up to two frames of eating animation.
- `Hunger/Fun Rate`, a byte in which the upper and lower nibbles correspond to the rate of change in this 'species' hunger and fun values over time. Can be used to adjust these rates over the course of a playthrough.
- `high_evo`, the ID of the stage this pet evolves into if the evolution mechanism determines the "high" criteria is met.
- `low_evo`, the ID of the stage this pet evolves into if the evolution mechanism determines the "low" criteria is met.
- `secret_evo`, if the secret evolutions criteria are met, this functionally replaces high_evo
- `stage length`, an integer number of days this stage lasts before the evolution mechanism triggers.