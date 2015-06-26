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
* Recent file used list - when a file isn't found it used to be removed from the menu, but it stays there. A second selection (click) will crash wings with:
> [{lists,nth,[1,[]],[{file,"lists.erl"},{line,169}]},

* (maybe not a bug) I opened an old project and I noticed if the images (from textures) are not found in its folder - as saved in the project - we get an Erlang error. I don't think it's right, since we also get the usual warning "Bad image". See [attachment](https://drive.google.com/open?id=0BxuGGuBBD8DXNFlOenc1cmh2SWc&authuser=0) 

* Some wings files with images inside are resulting in a wxWidget Debug Alert dialog like [this](https://drive.google.com/open?id=0BxuGGuBBD8DXVTZXN2ktWTVJYVk&authuser=0). The problem can be tested with this wings [file](https://drive.google.com/open?id=0BxuGGuBBD8DXdGVSRkg4T0R5UDg&authuser=0). It was saved at c:\temp, so if you use a different path you will need to remove and import the image again after had opened it using the "Open..." menu option.
Once you load the project and fixed the internal image path, exit from W3D. Start it again. First use the recent used files list to load it - it will load without any warning. Second, create a New scene to clear the environment and then use the Open... menu option - you should get the warning. Again, create a New scene and now try to load it by using the recent file list - now you will get the warning too!
I tried to track the issue and it happens during the _wings_ff_wings:import_images/2_ call inside the _import_vsn2/5_ function.
That is weird since any option to load a file pass through this function.