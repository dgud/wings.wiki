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
* rencent file used list - when a file isn't found it used to be removed from the menu, but it stays there. A second selection (click) will crash wings with:
> [{lists,nth,[1,[]],[{file,"lists.erl"},{line,169}]},
