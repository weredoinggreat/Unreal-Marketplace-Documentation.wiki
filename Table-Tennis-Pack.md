# Table Tennis Pack
After installing and adding the asset pack to your project you can now see a root folder named "StudioLab_TableTennis" which will contain all of the key assets. Additionally you will find a "Splash" folder that contains the loading screen:

![](https://github.com/weredoinggreat/Unreal-Marketplace-Documentation/blob/master/TableTennis_Images/TableTennis_01.png)

# Maps Included
The pack contains two maps: a Demo Scene laid out with lighting and baking along with an Overview Map that has all individual meshes laid out on a flat plane.

![](https://github.com/weredoinggreat/Unreal-Marketplace-Documentation/blob/master/TableTennis_Images/TableTennis1920_01.png)

![](https://github.com/weredoinggreat/Unreal-Marketplace-Documentation/blob/master/TableTennis_Images/TableTennis1920_03.png)

Ropes can also be created by simply attaching a Rope Component to any Actor.

## Meshes
Within the project are two distinct separate sections. One being for the table tennis meshes and the other being for the demo scene:

![](https://github.com/weredoinggreat/Unreal-Marketplace-Documentation/blob/master/TableTennis_Images/TableTennis_02.png)

For the sample scene it is originally derived from the Realistic Rendering sample file and expanded upon. All pivots line up to one exact origin and snap to build the room. They are not a modular wall building kit and should not be purchased with this intention!

# LUTs
Within the pack are 90 LUTs to add to your scenes within the Table Tennis Pack or any other project you may have. They are broken up into the following categories:

* Black/White
* Camera Emulation
* Color Blindness
* Effects
* Film Stock
* Isolation
* Kelvin
* Looks
* Tints

![](https://github.com/weredoinggreat/Unreal-Marketplace-Documentation/blob/master/TableTennis_Images/TableTennis_04.png)

Keep in mind that the constraints are fully locked by default, you'll need to change the Twist (horizontal sway) and Cone Swing 2 (vertical sway) in order to make the rope swing around. The Swing 1 Motion controls roll, and is typically not used for ropes.

Damping of the constraints is extremely useful to tweak, as constraints in the engine can very easily start a chain reaction. A higher damping prevents this.

## Detaching the Rope
The Attach Start and Attach End boolean properties can be unticked in order to fully physicalize the rope, instead of the end points being statically attached to thin air.

## Attaching to other Actors
The start and end points of the rope can also be attached to other actors, moving about with other physicalized actors. Please note that this functionality is experimental, and currently prone to errors.

# Cutting the Rope
The Rope Component has a 'Cut' function exposed in both C++ and Blueprint. This can be called together with the 'Hit Item' from dynamic collision results (for example from an On Component Hit node), in order to cut the rope at that point. The rope can be cut into a very large amount of pieces, however it might make sense to restrict this from the code side to limit the number of drawn rope pieces.

# Known Issues

* None to date