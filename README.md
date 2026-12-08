# EX No.6.2.DESIGN THE VARIOUS PARTS OF A MECHANICAL COMPONENT AND ASSEMBLE
## DATE: 30-12-26

## AIM: 
To Design the various parts of a mechanical component and assemble it using a bottom-up approach then convert it into the orthographic view

## REQUIREMENTS: 
1. Autodesk fusion 360
2. Windows 10
3. 4 GB of RAM (integrated graphics recommend 6 GB or more)
4. 2.5 Mbps or faster download; 500 Kbps or faster upload 

## COMMANDS USED:
### Align: 
The Align tool allows you to align, distribute or organize selected elements, annotations, tags and text along the axis you specify. Furthermore, the Arrange feature will automatically neatly place your tags around the current view.
The Align plug-in for Autodesk® Revit® can help to save time while producing complex drawings with large sets of annotation.
Just select a few elements and the Align tool will sort them for you.

### Derive:
Insert design elements such as Components, Bodies, Sketches, Work geometry, Flat patterns or parameters from another design.
The inserted elements update with changes to the original design

### Move: Moves the selected face, body, sketch, or construction geometry a specified distance or angle.
Select the objects to modify then specify the distance or angle. Use set pivot to reposition the manipulator

## PROCEDURE:

1. Create a New Design:

Open Autodesk Fusion 360, create a new design, and set the units to match the reference drawing.

 <img width="370" height="753" alt="image" src="https://github.com/user-attachments/assets/4e9bd0bc-30fe-4c82-91c7-47fced586391" />

 
2.Create the base plate: 

Start a sketch on the XY plane. Draw the base plate outline and add the mounting holes shown in the drawing. Dimension the outline, hole diameters, and hole locations from the drawing. Finish the sketch and extrude the plate to its specified thickness.

3.Create the gear components:

 Create each gear as a separate component. Sketch the gear profile, including its teeth and central opening, using the drawing’s dimensions. Extrude each profile to the specified thickness. Add any hub or raised features shown, and keep the gear centers aligned with the mounting positions on the base plate.
 
4.Position the gears:

 Place the gears over the base plate. Use the drawing to set the center-to-center spacing so the gear teeth mesh correctly. Add revolute joints at the gear centers so each gear can rotate around its axle.
 
5.Create the long arms:

 Make each long arm as a separate component. Sketch its outline with the pivot holes at the locations shown, then extrude it to the specified thickness. Add any steps or changes in width visible in the model. Attach each arm to its gear or pivot using the appropriate joint.
 
6.Create the connecting links:

 Sketch and extrude the green connecting links as separate components. Add a hole at each end of each link, using the dimensions and spacing from the drawing. Connect the links between the arm pivots and the gear or central pivots with revolute joints.
 
7.Add pins or spacers:

 Create cylindrical pins or spacers where the links meet. Dimension their diameters and lengths from the drawing, and position them so the connected parts can rotate without overlapping.
 
8.Assemble and check movement:

 Use Assemble > Joint to connect the components. Use revolute joints at rotating pivots and rigid joints for parts that should remain fixed together. Drag the mechanism to check that the gears turn and the links move without colliding.
 
9.Check dimensions and save:

 Compare the assembled design with the drawing. Check the base plate, gear sizes, pivot spacing, arm lengths, link lengths, hole sizes, and component thicknesses using Inspect > Measure. Save the final design.

 <img width="486" height="652" alt="image" src="https://github.com/user-attachments/assets/d36f0d8d-8eab-470c-8471-2820b79e6d4d" />

Save the final design.
 
SKETCHES :

## INPUT: 
![image](https://user-images.githubusercontent.com/113594316/199641859-1ebade5e-7bb4-4047-aa4b-89ae1d934ba0.png)

## OUTPUT:

<img width="1025" height="727" alt="Screenshot 2026-12-08 223115" src="https://github.com/user-attachments/assets/eeb0128e-47c9-4894-bfba-71e9133616ff" />


## RESULT:
Thus, a design of various parts of a mechanical component and assemble it using a bottom-up approach in orthographic view has been done
