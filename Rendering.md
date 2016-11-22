["A beginners guide to bitmaps"](http://paulbourke.net/dataformats/bitmaps/)

["Photorealistic rendering in MentalRay"](http://www.forum3d.pl/f3dwork.php?md=sa&id=22&pg=32)

# Time prediction 
It's very difficult (practically impossible) to predict rendering time of the scene. 

# Colors

* **RGB8** - RGB where each color is represented with 8-bits, ie has value from 0 to 255. 
* **RGBF** - RGB + Filter, RGB with transparency filter


# File type

* **EXR** - open HDR image file formax. Pixels are represented as 16-bit (half format) or 32-bit floating-point numbers. http://www.openexr.com/

# Renderers
* **LuxRender** - [LuxRender wiki](http://www.luxrender.net/wiki/Main_Page), [Website](http://www.luxrender.net/)
* **Mental Ray** - production quality renderer, developed by Nvidia. It supports rendering farm distribution. It is integrated with AutoCAD, Revit, 3ds Max, Maya, Softimage, Catia, Creo, Cinema 4D, FreeForm, Domus 3d, Visoft. Standalone version is available. Data are loaded by API or scene files .mi.
"(...) the mental ray renderer renders rectangular blocks called buckets. The order in which the buckets are rendered can vary, depending on the method you choose. By default, mental ray uses the Hilbert method, which picks the next bucket to render based on the cost of switching to the next one. Because objects can be discarded from the memory to render other objects, it’s important to avoid having to reload the same object multiple times."
    * [Mental Ray File Formats](http://knowledge.autodesk.com/support/3ds-max/learn-explore/caas/CloudHelp/cloudhelp/2015/ENU/3DSMax/files/GUID-A95F7259-3C2A-4F3B-8FBE-AD3E6E7CFEA7-htm.html)
    * [Mental Ray Documentation](http://docs.autodesk.com/MENTALRAY/2015/ENU/mental-ray-help/)
    * [Mental Ray Integration Manual](http://docs.autodesk.com/MENTALRAY/2015/ENU/mental-ray-help/files/integration/index.html)
    * [Mental Ray Scene Description Language](http://docs.autodesk.com/MENTALRAY/2015/ENU/mental-ray-help/files/manual/chapter2.html)

* **PBRT** - [PBRT Website](http://www.pbrt.org/)
* **V-Ray** - production quality renderer developed by Chaos Group. It is integrated with 3ds Max, Maya, Cinema 4D, Softimage, Sketchup, Blender and Rhinoceros 3D, Clara.io. [V-Ray Standalone](https://www.chaosgroup.com/vray/standalone)

# Software

* **Blender** - open source 3D graphics and animation software. More about [[Blender|Blender]].
* **3DS MAX** - has special script language MAXScript. There is also additional Python API and SDK that allow for creation new plugins (in C++, there is additional Wizard that allows to start Visula Studio projects). Plugins are usually installed by adding new dll-s to plugin directory.
    * [3DS MAX Python API](http://help.autodesk.com/view/3DSMAX/2015/ENU/?  guid=__files_GUID_91CB6C3E_A9FB_4DC0_AEDA_03E4D68272A8_htm)
    * [3DS MAX C++ API](http://help.autodesk.com/view/3DSMAX/2015/ENU/?guid=__cpp_ref_class_renderer_html)
    * [Command-Line Rendering](http://help.autodesk.com/view/3DSMAX/2015/ENU/?guid=GUID-B30BA517-B3C1-4D7C-AFB6-B220C2EDC529)
    * ["Mental Ray Renderer class](http://help.autodesk.com/view/3DSMAX/2015/ENU/?guid=__files_GUID_EE96053B_6E67_4578_B1C7_2738CF47C5B1_htm)
    * ["Mental Ray Renderer"](http://help.autodesk.com/view/3DSMAX/2015/ENU/?guid=GUID-484B095B-1229-4CB9-BC53-952AC40F67C2)

# Dictionary

* **Approximation** - in Mental Rayu model object with triangle mesh. 
* **Bumpmapping** - simulating bumps and wrinkles on the surface of an object. The surface geometry is not modified, instead the suface normal is modified as if the surface had been dispaced. The modified surface normal is used for lightning calcluations, giving the apperance of detail instaed of smooth surface. 
* **Fresnel coefficient** - describes the reflection of light when moving between media of differing refractive indices. High fresnel coefficient: silicon. 
* **IOR (Index of Refraction)** - number that describes how light propagagets throught that medium. High refracton index = diamond, glass; low = vacuum, air.
* **Normalmapping** - technique for faking the lighting of bumps and dents, enhancement of bumpmapping. Used to add more details without using more polygons. The normal map is generated from high polygod model or height map and than used to with polygon models. Normal maps are sotred as regular RGB images. 
* **Pass** - single part of rendering task, eg. shadows, reflection. All together create full scene. Sometimes it may be called "layer".[Pass Types](http://3drender.com/light/compositing/index.html)
* **Phenomen** - in Mental Ray a group of cooperating shaders.
* **Shader** - plugins in Mental Ray, dynamic libraries (DLL, DSO). Called separately on different stages of rendering, correspond to different scene elements, eg. material, texture, photon, light, lens, volume.


# Renderfarms
* [Rendernation](http://rendernation.com/) - supports Autodesk 3ds Max, Autodesk Maya, Maxon Cinema4D, Newtek Lightwave, VRay
* [RenderRocket](http://www.renderrocket.com/) - supports 3ds Max, Maya, VRay, Cinema 4D
* [RenderFarm](http://www.renderfarm.pl/) - supports 3ds Max, Maya, Vray, Cinema 4D, LuxRender, Blender
