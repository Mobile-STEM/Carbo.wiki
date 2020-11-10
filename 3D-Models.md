How to Create Carbon Molecule Model 
1. Install Blender ([Blender Link](https://www.blender.org/))
2. Delete initial cube (this cube should not be deleted if planned to do any protrusions or texturing)
Note: You should be in "Object Mode"
3. Click “Add” - “Mesh” - “Cylinder” 
4. Go to “Transform” and change “Scale X” to (0.200,0.200,1) 
Note: Change scaling factor based on size preference, you can make a thicker bond or taller bond depending on the scaling factor. I would pla around with the scaling factor to see which one fits your interest 
5. Click “Transform” and change “Location” to (0,0,1)
Note: You can change it to x (1,0,0) or y axis (0,1,0) if it makes sense for the model you are making
6. Click “Object” - “Set Origin” - “Origin to 3D Cursor” 
7. Click “Add” - “Mesh” - “UV Sphere” 
Note: Different shapes can be added to the bond or cylinder. Keep in mind that the circle shape is not 3D.
8. Go to “Transform” - “Scale x, y, z” - “0.5,0.5,0.5”
Note: You can change the scaling factor of your added shape
9. Change “Location” to (0,0,2) under “Transform”
Note: You can change the placement of the added shape by adding it to the x or y axis. The 2 is indicating that the sphere will be added on top of the bond because the bond is located at (0,0,1)
10. Under “Transform” - “Relations” - “Parent” 
Note: You can change this relation to make the initial bond the parent. Review the LinkedIn Learning course to learn more about the parent-child relation. Keep in mind that changing which object as the "Parent" will affect the orientation of the model; I recommend playing around with which object gets to be the parent. 
11. Change the color of the sphere and bond and scroll to “Viewport Display” 

**Before jumping into Blender, I recommend watching through the "Introduction to 3D" LinkedIn Learning because it introduces the parent-child relations and the functions that modeling systems have if you wanted to make a more advanced model. Also, I suggest playing around on the website "TinkerCad" ([TinkerCad Link](https://www.tinkercad.com/)) This website is for beginners and allows you to play around with different shape without worrying about the advanced jargon. 


How to Export 3D Model to Unity 
1. Duplicate the object (Similar to copy and paste)
Note: You don't have to duplicate the object. I recommend duplicating just in case you wanted to make changes to one model but not the other
2. Select the entire object (what you want exported) - “Object” - “Convert To” - “Mesh From Curve/Meta/Surf/Text” 
Note: Make sure that you are in "Object Mode"
3. Click “Control + J” to join object 
Note: You may have already joined the object when assigning parent-child relations, but this step ensures that the model in one form
4. Click “File” - “Export” - “FBX” - “Selected Objects” under “Limit To” 
Note: You don't have to click "Limit To" if you want the extra lights and camera that is from the Blender application. I recommend removing the lights and extra feature that Blender may have provided because it can affect your background on Unity
5. Select your Unity Project folder 
Note: You can see if the model successfully uploaded by opening your Unity project 

**These steps are subject to change if Unity has been updated. 
