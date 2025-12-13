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

The game uses combinational logic in the platform_collision module to instantly determine the player's relationship to the environment. All platforms have top, right, bottom, and left bounds.

Collision Method: The system uses Axis-Aligned Bounding Box collision detection.

Support: The logic identifies the highest platform (support_y) underneath the player's feet, allowing the player_physics module to correctly resolve landing and standing.

Hazards: The in_lava output summarizes all death conditions that include touching the lava/water pits, contacting the rising lava, or colliding with the moving side wall that approaches in the first level.

<img width="400" height="314" alt="Screenshot 2025-12-12 203213" src="https://github.com/user-attachments/assets/a1b39705-3251-4198-af71-7e24c68e8a20" />
<img width="400" height="303" alt="Screenshot 2025-12-12 203453" src="https://github.com/user-attachments/assets/2a688159-996d-47fd-946d-ddf4900279b5" />
<img width="400" height="364" alt="Screenshot 2025-12-12 203603" src="https://github.com/user-attachments/assets/351a5518-2056-49a8-a3f8-e2284a65018a" />
<img width="939" height="197" alt="image" src="https://github.com/user-attachments/assets/e95c7524-f091-4d4e-bd16-6ed59faf36cb" />


The hit_enemy output in the enemy_controller module is the death condition of either coming into contact with the enemy(not possible in how our level is designed) or getting hit by a projectile, only possible on the second level.

<img width="400" height="351" alt="Screenshot 2025-12-12 230818" src="https://github.com/user-attachments/assets/a9dfacf4-5424-46cb-9b9d-ce7d05c534f8" />
<img width="721" height="426" alt="image" src="https://github.com/user-attachments/assets/952c7ec0-a77b-4904-83de-06f6b54f7e25" />



### VGA Controller Module

The game renders all visual elements onto the screen via a standard VGA output.

Drawing: The vga_driver_memory module takes the current coordinates (x, y) and the game state (player position, platform geometry, enemy positions) and determines the final color output (VGA_R, VGA_G, VGA_B) for that exact pixel.