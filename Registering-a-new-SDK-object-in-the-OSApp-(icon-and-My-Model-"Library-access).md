## Adding an icon and displaying it in the My Model/Library 

Registering an object is extremely simple, but it takes a little bit of same as you need an icon.

Usually I take one that exists for another coil and add something unique to it, so that when viewed on a loop topology you don't have to guess 
whether it's a coil DX SingleSpeed, MultipleSpeed, VariableSpeed).

You save two versions of the icon as PNG:

* A 100px * 100px version in `src/openstudio_lib/images/`
* A 24px * 24px version in `src/openstudio_lib/images/mini_icons/`

Then, add a couple of lines in [src/openstudio_lib/IconLibrary.cpp](https://github.com/openstudiocoalition/OpenStudioApplication/blob/develop/src/openstudio_lib/IconLibrary.cpp) to map the IddObjectType with the icon and specify on which tab you want it on either/or "My Model" or "Library" subtabs in the MainRightColumnController, and in [src/openstudio_lib/openstudio.qrc](https://github.com/openstudiocoalition/OpenStudioApplication/blob/develop/src/openstudio_lib/openstudio.qrc) to register the icon files themselves. 

A example of such a commit is here: [CoilHeatingDesuperHeater exmaple](https://github.com/openstudiocoalition/OpenStudioApplication/commit/3983a7819988824d89d3f0448f24d479ad0449a9).

## Tweaking the fields displayed in the MainRightColumnController

You can hide, or lock any fields on the object by editing [src/openstudio_lib/library/OpenStudioPolicy.xml](https://github.com/openstudiocoalition/OpenStudioApplication/blob/develop/src/openstudio_lib/library/OpenStudioPolicy.xml)
