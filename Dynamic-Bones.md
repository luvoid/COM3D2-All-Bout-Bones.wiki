Dynamic bones are bones in COM3D2 that have simulated physics (commonly used for skirts and hair)

If you are trying to add movement that is not necessarily dependent on gravity or physics (like wings or tails), then you may want to use an animated model instead.

## Types of Dynamic Bones
There are primarily 2 types of dynamic bones: yure bones and skirt bones.
* **Skirt** bones are used for, well, skirts (and sometimes things like sword sheaths on the hip.)
* **Yure** bones are used for almost everything else, including hair, scarfs, jewelry, etc.


### Yure Bones
Yure bones contain `_yure_` somewhere in the name of their bone, and their physics are described by a .phy file, and it's colliders by a .col file.

If there is a file with the same name as the model that the yure bone is in, then that will be used as the yure bone's .phy/.col file. (e.g. `MyModel.model` will load and use `MyModel.phy` if it exists, and if so then also `MyModel.col` if it also exists.)


