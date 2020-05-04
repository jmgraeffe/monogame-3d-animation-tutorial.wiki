Unfortunately, it didn't work quite well for us to just use any FBX file out there and render it in-game. But we found a way to create compatible animations. Please note that this might not be the only way to do it - it's just the thing which worked for us first!

## Exporting animated models in *Maya 2019* which are compatible with *Aether.Animation*

### Why the heck Maya?
Maya might not be the easiest to start with, but it was the only program we found which was able to export the file format we need.

If you made some tests and came to the conclusion that it's possible with other programs as well, please tell us.

### How to get *Maya 2019*
**For everyone:**
There is a free trial you can acquire with registration/log-in [here](https://asean.autodesk.com/products/maya/free-trial) apparently, never tested it by myself.

**For students:**
As a student (at least from Germany), you can get a 1-year subscription for free, but you also need to register. [Start your journey here.](https://www.autodesk.com/education/free-software/maya)

### Export to FBX 
1. make sure you inserted keyframes for every "change" (movement, bone transformation, ...) you want to see in-game

<details>
  <summary>click if you have no clue what I'm talking about</summary>
  
  > Normally, you've the raw animation in your Graph Editor, like that:
  >
  > ![](https://pic.jonni.it/2020-05-04%2002-03-26.gif)
  >
  > But if you export the FBX file in this state, the model would not move at all. You need to set keyframes with <kbd>s</kbd> on every frame you want to have "changes" in-game (those red lines you see there):
  >
  > ![](https://pic.jonni.it/2020-05-04%2002-03-46.gif)
</details>

2. make sure you only have one "root" bone, like that:

![](https://pic.jonni.it/maya_2020-05-04_02-15-16.png)

3. export file with *File > Export All...* while applying the following settings:

![](https://pic.jonni.it/maya_2020-05-04_02-13-13.png)

### Import FBX to *MonoGame Content Pipeline*
TODO

### And... how do I actually make animations?
TODO

## Caveats
TODO
