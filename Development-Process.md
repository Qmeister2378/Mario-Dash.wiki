# Description of Project

This project is a reaction-based FPGA game that is an inspiration of Mario that runs across a path represented by a VGA display. The player must press three keys to make the character move around preset lava pits/water pits, avoid collision blocks and attacking enemy that appear at specific positions. There will be lava approaching slowly towards the player that they have to get away from. If the player fails to avoid the lava/water, the lava approaching or projectile shots from the enemy, the game ends. The design uses a finite state machine and logic to manage movement, jumping, collision detection, platform creation, and game-over states.


# Background Info
This project implements a classic 2D platformer game, similar to Mario, where the player navigates predefined levels and avoids danger.
 
### Things to consider

The player moves horizontally and jumps across platforms. Movement, physics, and collision are managed by dedicated hardware modules (player_physics, platform_collision).

Hazards: The game includes two primary hazards: ground lava/water pits and a dynamic, accelerating lava wall (lava_controller) that pushes the player forward.

Game State: The top-level module (platformer_top) uses a Finite State Machine to handle transitions between S_RUNNING, S_GAME_OVER, and S_WIN.

### Game Tick Synchronization

Since the game logic runs on high speed hardware clock, movement and physics must be synchronized to a more human frame rate.

Game Tick: The 50 MHz clock is divided down to produce a 60 Hz signal (game_tick).

localparam TICK_DIV_MAX = 20'd833333; (50,000,000/60 = 833,333).

Purpose: All dynamic components (player_physics, lava_controller, enemy_controller) update their positions only when game_tick is asserted. This ensures consistent physics and framerate regardless of the main clock speed.

### Collision Detection and Resolution

The game uses combinational logic in the platform_collision module to instantly determine the player's relationship to the environment.

Collision Method: The system uses Axis-Aligned Bounding Box collision detection.

Support: The logic identifies the highest platform (support_y) underneath the player's feet, allowing the player_physics module to correctly resolve landing and standing.

Hazards: The in_lava output summarizes all death conditions that include touching the lava/water pits, contacting the rising lava, or colliding with the moving side wall that approaches in the first level.
<img width="500" height="379" alt="Screenshot 2025-12-12 203453" src="https://github.com/user-attachments/assets/ea60b286-4781-46cb-b9d5-c35c962058b7" />
<img width="448" height="408" alt="image" src="https://github.com/user-attachments/assets/bcfaa6d0-ebda-4423-9ab7-9ed847ac4165" />
<img width="500" height="393" alt="Screenshot 2025-12-12 203213" src="https://github.com/user-attachments/assets/1d947e8c-e885-456d-961e-78825ecbe21b" /> 





### VGA Controller Module

The game renders all visual elements onto the screen via a standard VGA output.

Drawing: The vga_driver_memory module takes the current coordinates (x, y) and the game state (player position, platform geometry, enemy positions) and determines the final color output (VGA_R, VGA_G, VGA_B) for that exact pixel.