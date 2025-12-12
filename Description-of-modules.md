# Platformer on an FPGA board

**Platformer_top** is the top-level module that all other modules are integrated through. It routes signals between the VGA controller, player physics, collision detection, enemy logic, and lava logic. It handles the main game state machine and overall game logic, like running the game, player death, level transition, and the win condition. It also manages ticks for the game, inputs, and the "lava spout" (rising and lowering lava column).

**player_physics** controls the player’s movement and physics. It updates the player’s position based on input, gravity, and collision signals, handling walking, jumping, falling, and landing.