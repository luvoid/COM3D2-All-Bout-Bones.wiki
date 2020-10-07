**NOTE: I haven't really tested this in many scenarios yet, so you may have to manually create certain properties, bones, etc, for the script to work right**

_It is highly recommended to make **unique** backups before running scripts, you never know when you'll want to go back to a specific step._

_Character_ refers the the non-CM3D2 model that you want to import, and _CM3D2 body_ is the imported stock CM3D2 body model. 

### Step 1: Import to Blender
* Get your choice of CM3D2 body model loaded in at 1.0 scale. (Beware [import issues](https://github.com/luvoid/COM3D2-All-Bout-Bones/wiki/Exporting-Bones#roll-import-bug-may-only-apply-in-blender-28))
* Get you non-CM3D2 Character in the same scene, and make sure that it matches the 1 unit = 1 meter scale. (You may be able to look up the character's cannon height if you're not sure what it should be)

### Step 2: Setup the Armatures
* Select the CM3D2 Body model and run `COM3D2 BoneMorph.py`
* It may complain about missing bones or properties, so try adding those manually.
* Try and pose the character so that it is similar to the "motorcycle" pose of the CM3D2 body, but not to much as this needs fine tuning later.

### Step 3: Sliders
* Under the custom properties of the CM3D2 body object, there should be properties that act identically to the body sliders in game. If not you may need to go back to step 2.
* Using **only the sliders** adjust the CM3D2 body to try and get the proportions to match your character's.
* Move and repose the character as needed to help it line up with the CM3D2 body.
* Repeat the previous two sub-steps until you are satisfied with the alignment.


### Step 4: Vertex Groups
* First, apply the armature-mesh-modifier all of the character's meshes (make a copy of the object first).
* Then, apply the current pose of the character as it's new rest pose.
* Repeat the previous sub-steps for the CM3D2 body, but also apply it's shapekeys (make a copy of the object first, it is needed later).
* Next the vertex groups need to be transferred from the CM3D2 body to the character. This can be done the old fashion way, or using CM3D2-Converter, or using `COM3D2 Referenced Vertex Weight Transfer.py`.
* Insert usage of `COM3D2 Referenced Vertex Weight Transfer.py` here.
* Join (`Ctrl J`) the copy of the character into the CM3D2 body to become what will now be referred to as the _CM3D2 Character_. 
* Make sure to add new armature-mesh-modifiers into both of the new meshes.

### Step 5: Bones
* Move extra bones from the character's half of the CM3D2 character's armature to some appropriate bones in the CM3D2 body's half.
* Decide what bones you want to be scaled with [_SCL_ bones](https://github.com/luvoid/COM3D2-All-Bout-Bones/wiki/Scaling-Bones) and follow their step 1 & 2 (but not step 3 yet).
* Sort out and rename your [dynamic bones](https://github.com/luvoid/COM3D2-All-Bout-Bones/wiki/Dynamic-Bones) now, or else you'll need to come back to this step later if you need to change their hierarchy to be under a different _SCL_ bone.

### Step 6: Magic!
This step is going to make use of animations and poses. The goal is to invert all the transforms you made on the CM3D2 body earlier, and morph the character mesh with it, so that in the COM3D2 game, when you create a maid with the same settings, it has the same proportions as the original character.

(i.e. _character_ - (_body_ + _sliders_) = _character_ - _sliders_ - _body_ --> export model --> setting body and sliders in-game = (_character_ - _sliders_ - _body_) + (_sliders_ + _body_) = _character_. **TADA!**)
* Make

