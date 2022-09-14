Currently save states will load at the start of replay with the option selected. However if you use looping replay feature, then the save states will only be loading when you start the replay, and then the loops afterwards will not load the save state.|

Currently I am attempting to get them to load by using the frames length of the macro, but I get into the situation where the save state will load infinitely why I attempt to do it that way.

Line 960 of the macro.lua file needs to be investigated. N-Bee also suggested looking at not using the looping option, and instead just running the replay again.