Welcome to the OPTICAL-FLOW-WITH-CAMERA- wiki!

Project Description Setup:  

When the program is running on PC with a webcam installed, there would be two 
windows opening. The first window has a green robot (which is drew by calling OpenGL 
functions to come up with 5 cylinders and 12 spheres with correct alignment) stays at the 
origin, with both its arms and legs moving back and forth. The second window is a 
webcam window that shows the current objects which the camera captures. Assume a 
user is sitting in front of the camera while the program is running, and the face of that 
user is dynamically captured by the camera so that the second window is showing the 
user’s face and perhaps other surrounding objects. 

Functionality: 

Optical flow: 

When the user first click the mouse (represented by a small cross sign on the 
screen) on a moving object in the second window (most probably on the user’s face since 
the face could be the only object that is capable of moving), the program would generate 
a small red dot which represents the position that was just clicked, and automatically 
track the relative position of the red dot as the object moves using the optical flow 
technique. For instance, if somewhere on the nose is clicked, as the nose moves, the red 
dot would also move and stay on the same relative position in the nose area.
  
Once the dot is created, the green robot in the first window would rotate 
according to the position change of the red dot. The vertical change of the position would 
lead to a rotation around default Z axis, and the horizontal change of the position would 
generate a rotation around y axis. 

Featuring: 

When the user hit ‘r’ (lowercase) character on the keyboard, the program would 
show a bunch of red dots, and use all the dots to highlight the user’s face area, in other 
words, when ‘r’ is hit, the program would detect user’s face by using the featuring 
technique, and show the outline of the face outline by those red dots. And the user can 
still move his face around, and the program would dynamically rearrange those red dots 
to adjust to the position change of the user’s face, thus show the face accordingly.

When the user hit ‘n’, the program would show image in a “night mode”, which 
means there would be only red dots and black background on the second window, so that 
the user can see those red dots and face outline much more clear. 

When the user hit ‘c’, the program would clear all the dots, and return to the 
original setup.  
   
Analysis 

I outputted the position of the red dot every 1 second while the face was kept as 
static as possible. Based on this setup of experiment, the program may generate 
uncertainty (rapid change) in the position of the red dot as shown above in the picture (x 
and y values of the red dot), which may lead to unsuccessful tracking. 