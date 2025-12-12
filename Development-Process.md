# Background Info
This project implements a classic 2D platformer game, similar to Mario, where the player navigates predefined levels and avoids danger.
 
### Things to consider

The player moves horizontally and jumps across platforms. Movement, physics, and collision are managed by dedicated hardware modules (player_physics, platform_collision).

Hazards: The game includes two primary hazards: ground lava/water pits and a dynamic, accelerating lava wall (lava_controller) that pushes the player forward.

Game State: The top-level module (platformer_top) uses a Finite State Machine (FSM) to handle transitions between S_RUNNING, S_GAME_OVER, and S_WIN.

### Game Tick Synchronization

Since the game logic runs on high-speed hardware clock (e.g., 50 MHz), movement and physics must be synchronized to a human-perceptible frame rate.

Game Tick: The 50 MHz clock is divided down to produce a 60 Hz signal (game_tick).

localparam TICK_DIV_MAX = 20'd833333; (50,000,000/60≈833,333).

Purpose: All dynamic components (player_physics, lava_controller, enemy_controller) update their positions only when game_tick is asserted. This ensures consistent physics and framerate regardless of the main clock speed.

### Collision Detection and Resolution

The game uses combinational logic in the platform_collision module to instantly determine the player's relationship to the environment.

Collision Method: The system uses Axis-Aligned Bounding Box (AABB) collision detection.

Support: The logic identifies the highest platform (support_y) underneath the player's feet, allowing the player_physics module to correctly resolve landing and standing.

Hazards: The in_lava output summarizes all death conditions: touching the static lava/water pits, contacting the rising lava band (lava_height), or colliding with the moving side wall (hit_lava_wall).

### VGA Controller Module

The game renders all visual elements onto the screen via a standard VGA output.

Scanning: The vga_driver module scans the monitor from the top-left corner to the bottom-right, setting the current pixel coordinates to x and y.

Drawing: The vga_driver_memory module takes the current coordinates (x, y) and the game state (player position, platform geometry, enemy positions) and determines the final color output (VGA_R, VGA_G, VGA_B) for that exact pixel.