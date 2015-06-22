Todo list:

Issues with wx branch:
***

* Test on Mac
* Selection Groups
* Language setting for wx
* Menus on small screens

Other things
* OpenGL min req vers?
* Vbo handling
* Material/Shader rewrite

Bugs:
* Tools->Scene Info: we get a crash if the object is too thin.
The situation for test is: an Extracted face in the scene is enough to crash W3D;
Usually the error looks like this:
** Reason: badarith [{math,log10,[-4.440892098500626e-16],[]}, ...
