# Platformer on an FPGA board

## platformer_top 
**platformer_top** is the top-level module that all other modules are integrated through. It routes signals between the VGA controller, player physics, collision detection, enemy logic, and lava logic. It handles the main game state machine and overall game logic, like running the game, player death, level transition, and the win condition. It also manages ticks for the game, inputs, and the "lava spout" (rising and lowering lava column).

## player_physics
**player_physics** controls the player’s movement and physics. It updates the player’s position based on input, gravity, and collision signals, handling walking, jumping, falling, and landing.

## platform_collision
**platform_collision** detects collisions between the player and the game environment. It determines ground support, wall and ceiling contacts, goal detection, and hazardous interactions such as lava or water. These signals are used to control player movement and game state transitions.

## lava_controller
**lava_controller** controls everything about the lava wall in the first level, activation, speeding up, hit by it.

## enemy_controller
**enemy_controller** controls the enemy and projectiles in level two. It updates projectile motion, enemy movement, and hit detection.   

## vga_driver_memory
**vga_driver_memory** handles all on-screen rendering for the game. This module determines the color of each pixel based on the game state. It draws the player sprite, platforms, lava, enemies, projectiles, goals, and background for each level.

## vga_driver
**vga_driver** implements timing synchronization and scans the monitor from the top-left corner to the bottom-right, setting the current pixel coordinates to x and y.

