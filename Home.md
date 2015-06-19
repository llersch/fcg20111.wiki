# Context #

This is the project for the course "Foundations of Computer Graphics" at [Instituto de Informática](http://www.inf.ufrgs.br), [UFRGS](http://www.ufrgs.br/ufrgs/inicial), Brazil.

| **Course:** | INF01047 - Foundations of Computer Graphics |
|:------------|:-----------------------------------|
| **Semester:** | 2011/1 |
| **Professor:** |  [Marcelo Walter](http://www.inf.ufrgs.br/index.php?option=com_content&view=article&id=515&catid=39%3Acorpo-docente&Itemid=81), [Carla Freitas](http://inf.ufrgs.br/index.php?option=com_content&view=article&id=67%3Acarla-maria-dal-sasso-freitas&catid=39%3Acorpo-docente&Itemid=81) |
| **Students:** | Éderson Vieira, [Lucas Lersch](http://www.inf.ufrgs.br/~lslersch/) |

# Description #
This project was developed in the C programming language, using tools offered by the OpenGL API. Employing these tools, we used illumination, textures and geometric objects. We imported objects and models using the GLM library. We got the objects and models from the Google 3D Warehouse (Google SketchUp) in the Collada format and they were converted for the .obj format using 3D Studio Max.

For drawing the scene, 3D models were imported and/or modeled by us (in the case of simple geometric objects).

Game physics is implemented, such as gravity and friction with the ground. Physic elements are present to achieve a certain level of realism, such as minimal required velocity for the airplane to take off and be stable during the flight. Collision against the ground is also implemented.

Four types of cameras are implemented: first person, orthographic, third person and a camera that follows the airplane from the above.

The plane has three basic movements (Yaw, Pitch and Roll) and can accelerate and decelerate.

# Screenshots #
| <img src="http://www.inf.ufrgs.br/~lslersch/lib/exe/fetch.php?t=1409768090&w=498&h=500&tok=8b675e&media=fs_screenshot001.jpg" height="200" width="200">        | <img src="http://www.inf.ufrgs.br/~lslersch/lib/exe/fetch.php?t=1409768091&w=499&h=500&tok=c819c7&media=fs_screenshot002.jpg" height="200" width="200">           | <img src="http://www.inf.ufrgs.br/~lslersch/lib/exe/fetch.php?t=1409768091&w=500&h=500&tok=1d7879&media=fs_screenshot003.jpg" height="200" width="200">  |
| -------------------- | -------------------- | -------------------------- |
| First person camera. | Third person camera. | View of plane in scenario. |

# Commands #
<img src="http://www.inf.ufrgs.br/~lslersch/lib/exe/fetch.php?t=1409768090&w=500&h=330&tok=db5082&media=airplane_movs.png">

**Airplane Controls:**

'+' - Accelerate the airplane

'-' - Decelerate the airplane

'W' - Pitch (-)

'S' - Pitch (+)

'A' - Yaw (-)

'D' - Yaw (+)

'Q' - Roll (-)

'E' - Roll (+)

**Cameras:**

'F1' - First Person Camera

'F2' - Orthographic Camera

'F3' - Third Person Camera

'F4' - Above Camera

'ESC' - Exit the game

# Instructions #
* There is collision against the ground.
* If the airplane is touching the ground, there is friction.
* The airplane has a minimum required velocity to take off.
* The gravity affects the airplane if the velocity is lower than the minimum required velocity.
* The airplane only moves if it has velocity.

# References #
**GLM Library** - http://www.3dcodingtutorial.com/Working-with-3D-models/Getting-GLM.html

**Google Sketchup** - http://sketchup.google.com

**3D studio Max** - http://usa.autodesk.com/3ds-max/