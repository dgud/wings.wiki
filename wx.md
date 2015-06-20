Todo list:

Issues with wx branch:
***

* Test on Mac
* Selection Groups
* Language setting for wx
* Small screens

Other things
* OpenGL min req vers?
* Vbo handling
* Material/Shader rewrite

Result tests by Micheus
* Select->Similar Area...,Similar Normals... and Similar Material...: something has been changed in the way wings_ask:preview worded and wings_dialog:preview works now. There are some wings_u:error_msg been displayed together with the preview dialog (in that situation, the preview used to be "ignored" - not displayed). I have no idea about what to fix. But,it would be good if it could work like before. Otherwise we need to move the test for selection to the first call in the menu processing.
The situation for test is: none object was selected.
* View->Auto Rotate: auto rotate doesn't work if activated by the menu option. I checked the code and the wings_view:set_auto_rotate_timer happens only once for that option. By invoking via shortcut it happens continuously until we invoke it again (as expected).
