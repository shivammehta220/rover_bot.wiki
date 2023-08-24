From the CAD model, STL meshes were created for each joint (not each CAD component). Using the CAD data, the center of mass and weight were estimated for the URDF file. Each wheel joint has been set, and RViz2 was used to visualize the frame.

1. [System Design](https://github.com/shivammehta220/rover_bot/wiki/Frame,-CAD-and-URDFs#system-design)
2. [URDFs](https://github.com/shivammehta220/rover_bot/wiki/Frame,-CAD-and-URDFs#urdfs)

## System Design
After market research of different available rovers, the "Martian Rover" design by Larkin Michael was chosen from Thingiverse. The chassis was 3D printed using PETG material. Modifications were made to accommodate additional electronics by creating plates inside the chassis for motor controllers and power distribution.

![Design](https://github.com/shivammehta220/rover_bot/blob/main/assets/assembly/assembled1.png)

### Modifying the CAD
The chassis model was exported to Fusion360 for modifications. Plates were added to the interior to house the motor controller and power distribution board. Additional plates were created to route wires from the interior to the exterior.

![CAD](https://github.com/shivammehta220/rover_bot/blob/main/assets/CAD.png)

## URDFs

