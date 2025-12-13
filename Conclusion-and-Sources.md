# Conclusion

The Mario Dash project represents a successful hardware implementation of a 2D platformer in Verilog HDL. The development of the player physics module highlighted several crucial challenges when designing complex systems when it comes to implementing left, right and jumping feature. The execution in Verilog, where all combinatorial blocks are continuously evaluated, was a primary source of debugging difficulty. 

Vertical Movement + Jump:
![IMG_0117](https://github.com/user-attachments/assets/56067c33-f30e-46f4-bbfb-f11aae15b1b0)



Horizontal Movement:
![IMG_0118](https://github.com/user-attachments/assets/709ddc89-f863-4462-a211-e09ee547a1cb)



Furthermore, the designs use of dedicated registers and counters to manage sequential operations, reflecting the absence of traditional style of software. Ultimately, the project expressed the need for the Finite State Machine for a simple structure, which is essential for translating gameplay requirements into proper logic that correctly operates the player's movement and interactions.

# Citations
[Character Creation Link](https://projectf.io/posts/hardware-sprites/)


VGA driver modules from Dr. Peter Jamieson: [Link to Canvas folder for ECE 287](https://miamioh.instructure.com/courses/237581/files/folder/PROJECT)