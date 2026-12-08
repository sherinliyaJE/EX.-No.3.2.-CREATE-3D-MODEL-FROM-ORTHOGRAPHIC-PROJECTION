# EX No.3.2. CREATE 3D MODEL FROM ORTHOGRAPHIC PROJECTION
## DATE:
## AIM:
To create a 3D model from given orthographic projection.

## REQUIREMENTS:
1. Autodesk fusion 360
2. Windows 10
3. 16 GB of RAM (integrated graphics recommend 1 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## PROCEDURE:
Open Fusion 360, start a new design.
Base flange: Click Create Sketch on the top plane (XY).
<img width="331" height="687" alt="Screenshot 2026-12-08 062901" src="https://github.com/user-attachments/assets/add36307-46d9-4672-9542-a345888d97fb" />

Draw two R60 circles with centers at (±150, 0).
<img width="615" height="520" alt="Screenshot 2026-12-08 064736" src="https://github.com/user-attachments/assets/9e2b2123-64ac-4d5d-93cf-574f734591ea" />

Join them with tangent lines on the top and bottom.

Trim the inside arcs and dimension it (300 between centers, R60).
Finish Sketch, then extrude by 30.
<img width="388" height="848" alt="Screenshot 2026-12-01 104750" src="https://github.com/user-attachments/assets/f3d0d038-e8a5-4ac1-b75b-22ae4d0dbe23" />

Lug holes: Make a new sketch on the top of the flange. Draw a Ø40 circle at each lug center. Extrude them as a Cut through all.
Arch: Make a sketch on the front plane (XZ).
Draw a semicircle R110 centered at the origin, sitting on the base line.
Close the profile with the base line.
<img width="1065" height="470" alt="Screenshot 2026-11-30 215109" src="https://github.com/user-attachments/assets/bf503728-f9b4-4760-aa0d-19e8fe9d6f9c" />

Finish Sketch, then extrude it Symmetric, 150 total, as a Join.
Cutout: Make another sketch on the front plane. Draw a rectangle 120 wide × 60 high, centered on the origin and sitting on the base line. Extrude it as a Cut with the extent through all (Symmetric), so it goes the whole 150 depth.
Center hole: Make a sketch on the top plane. Draw a Ø20 circle at the origin. Extrude it as a Cut, direction Both sides if needed, extent through all, so it goes through the top of the arch.
Use Inspect > Measure to check 420, 300, 150, 110, 120, 60, 30, Ø40 and Ø20.
Click the ViewCube Home and compare it with the front, top and right views in the drawing.
Drawing: Go to File > New Drawing > From Design.
<img width="1407" height="783" alt="Screenshot 2026-12-08 063035" src="https://github.com/user-attachments/assets/21584719-4172-4f37-987b-c8b5ed873f75" />

Choose the ISO standard, sheet A3, and scale 1:5 (the part is 420 long, so 1:1 won't fit).
Place the front view first, then project the top view above it and the right view beside it.
Add dimensions and center lines for the holes.


## INPUT:
![image](https://user-images.githubusercontent.com/113594316/198823540-38a1b79a-1f68-4876-add9-adf59b98b386.png)

## OUTPUT:
<img width="1920" height="1080" alt="Screenshot (46)" src="https://github.com/user-attachments/assets/5f1d6745-977b-44c4-8053-c592e9cbe53a" />

## RESULT:
Thus, 3D model is created from orthographic projection.



