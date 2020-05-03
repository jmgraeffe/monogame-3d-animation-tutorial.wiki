## Add *Aether.Animation* library to existing *MonoGame Windows/SharpDX* project
1. copy DLL files from `<this repo>/Aether.Extras/` folder somewhere to your project directory
2. add `Aether.Content.Pipeline.AnimationImporters.dll` and `Aether.Content.Pipeline.GraphicsImporters.dll` to the references in your *MonoGame Pipeline Tool*



3. add `Aether.Animation.dll` as a reference to your *Microsoft Visual Studio 2017* project

![](https://pic.jonni.it/2020-05-04_00-55-14.png)
![](https://pic.jonni.it/devenv_2020-05-04_00-57-39.png)
![](https://pic.jonni.it/devenv_2020-05-04_00-59-24.png)

4. have a look at the provided example project code ([`Game1.cs`](https://github.com/jmgraeffe/monogame-3d-animation-tutorial/blob/master/Game1.cs)), and copy over animation-related stuff to your code base
