## Exporting animated models in *Autodesk Maya 2019* which are compatible with *Aether.Animation*

### Why the heck *Maya*?
Maya might not be the easiest to start with, but it's the solution that worked for us first. *Blender* FBX exports did not work for us for example, because of some skin binding problems, but you could potentially model in *Blender* and animate in *Maya* - or other combinations of software.

> If you made some tests and came to the conclusion that it's possible with other programs as well, please tell us.

### How to get *Autodesk Maya 2019*
**For everyone:**
There is a free trial you can acquire with registration/log-in [here](https://asean.autodesk.com/products/maya/free-trial) apparently, never tested it by myself.

**For students:**
As a student (at least from Germany), you can get a 1-year subscription for free, but you also need to register. [Start your journey here.](https://www.autodesk.com/education/free-software/maya)

### Export to FBX file
Export file with *File > Export All...* while:
- setting the file type to "FBX export"
- saving to the `Content/` folder of your project (put your textures there before texturing in Maya too!)

    > This will ensure that the relative paths to the texture references work with the in-game renderer. If you export the file as ASCII (*File Type Specific Options > Advanced Options > FBX File Format > Type*) you can edit the paths with a text editor later.

- applying the following settings:

    ![](https://pic.jonni.it/maya_2020-05-04_17-35-29.png) 

    You might want to set another "End" depending on the length of your animation.

    > With "Resample All" enabled, *Maya* will "key" the whole animation and export the interpolation of every single frame, instead of just saving the frames where things changed and therefore put the responsibility on the program to interpolate by itself.

- click on "Export All"

    > If you've problems with exporting (errors or warnings), read them carefully. Most often they can be ignored, but sometimes it says something around the line of "did not do" in which case the exported file might be incomplete. Also have a look at the [Caveats](#caveats).

### Import FBX file to *MonoGame Content Pipeline*
Open your content pipeline, add the FBX file as existing item and set the processor of the FBX file to `GPU AnimatedModel - Aether`, or `CPU AnimatedModel - Aether` respectively if you want to use the CPU to compute the animations:

![](https://pic.jonni.it/Pipeline_2020-05-04_01-19-51.png)

> You do not need to import textures for animated models, but ensure that the relative paths are fine. The content pipeline shows helpful error messages if it does encounter problems, e.g. the textures cannot be found:
> 
> ![](https://pic.jonni.it/Pipeline_2020-05-04_17-20-45.png)

## Caveats
- only one skeleton / "root" bone is allowed, like so:

    ![](https://pic.jonni.it/maya_2020-05-04_17-05-46.png)

- the in-game renderer has problems with multiple meshes/shapes, like that:
    
    ![](https://pic.jonni.it/maya_2020-05-04_17-04-43.png)
    
  <details>
    <summary>click for possible solution</summary>

    > **Warning: This might break your rigging!**
    >
    > This shows how to combine meshes, and removing the non-deform history so it can be imported to the content pipeline again.
    > 
    > 1. select meshes
    > 2. in "Modeling" menu set, choose *Mesh > Combine*
    >    
    >    ![](https://pic.jonni.it/maya_2020-05-04_17-26-17.png)
    >    
    >    (will throw an error in the content pipeline)
    >
    > 3. choose *Edit > Delete All By Type > History*
    > 4. choose *Edit > Delete All By Type > Non-Deformer History*
    > 5. now you should have a single mesh instead of multiple
  </details>

- exporting might fail when you use fancy operations on meshes, or fancy *Maya*-specific features in general