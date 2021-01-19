The function `main()` becomes the principal operating code/entry point of the device. As a matter of convention, it will first call several functions to initialize both the game state and the actual hardware of the device; these steps are not discussed here. It also contains a perpetual while loop, which needs to do the following in more or less this exact order:
* Block the operation of the watchdog timer, to prevent the loop being interrupted.
* exit the .5 PMM mode, which can affect the alterability of IO pins.
* Interrogate the system Real Time Clock and compute the /delta/ time between its last wake and the current wake.
* Update the game state object(s) based on that delta time, including:
 * Update the hunger and fun byte with their new overall level
 * Calculate if an evolution event is needed
 * Calculate sickness and misbehavior flags.
* Compute whether or not the display should be on, and if an alert is needed. If it is NEWLY on, the function should bring up its power.
* A CASE statement is then triggered to determine if any of the following need to be called (only one should be called per execution of the loop):
 * The evolution animation
 * Are we in a minigame loop (for replenshing the fun bar)? If so, each game likely has its own display function
 * Did the screen JUST get turned off? If so, we need to clear it and power down the appropriate pins.
* Finally, at the end of the loop, we need to compute if we are in active or standby mode (with the display on or off), and set up the WDT again to use either the shorter or longer interval (do not use the PUC, that resets things).