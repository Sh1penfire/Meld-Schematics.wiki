# General notes
All melting schematics have <br />
-A building death detector [A] <br />
-A hexagon melter [B] <br />
-A shape melter (type depends on the schematic) [C] <br />
-Configuration processors for both the hexagon and shape parts respectively [D, E] <br />
![image](https://github.com/user-attachments/assets/54b32b42-7cfc-4271-b652-0f29d70dc39c)

For general usage, only the death detector (A) & two config processors (D, E) need to be tweaked. <br />
Attach A to the building you want to sense, and put in toe correct data into D & E

## Hexagon config
![image](https://github.com/user-attachments/assets/3704bd73-19e1-4de8-8de1-55ec2d755242)
x: x coordinate in tiles <br />
y: y coordinate in tiles <br />
radius: Radius of the outer circle the hexagon is bounded in.

## Rectangle config
![image](https://github.com/user-attachments/assets/8fca7150-d3e8-444d-b7f1-7991c432a9b0)
x: x: x coordinate in tiles <br />
y: y coordinate in tiles <br />
startingWidth, startingHeight: Initial dimensions of the rectangular melting area <br />
maxWidth, maxHeight: Maximum width/height the rectangle can grow into. <br />
expansionRate: How fast the sides of the rectangle grow in ticks. Comes with the operation command inbuilt. The leftmost number is how many tiles the radius grows/second.

## Circular config
![image](https://github.com/user-attachments/assets/e497a2db-f61b-4a03-ad11-69c9109f8808)
x: x: x coordinate in tiles <br />
y: y coordinate in tiles <br />
radius: Starting radius of the melter <br />
maxRadius: Maximum radius of the melter. Canot expand above this. <br />
expansionRate: How fast the radius grows in ticks. Comes with the operation command inbuilt. The leftmost number is how many tiles the radius grows/second.