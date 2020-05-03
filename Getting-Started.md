The following tutorials assume that you already installed the current [*MonoGame*](https://www.monogame.net/) version (in our case [*MonoGame 3.7.1*](https://community.monogame.net/t/monogame-3-7-1-release/11173)). Also, your operating system needs to be Windows in order to use the precompiled binaries of *Aether.Extras*.

## Get the example to work
1. clone repository containing the AetherAnimationExample project (this one)
```
git clone https://github.com/jmgraeffe/monogame-3d-animation-tutorial.git
```
2. open the project with *Microsoft Visual Studio 2017* by double-clicking on the `AetherAnimationExample.csproj` file
3. compile it, should work out of the box and will look like that:

![AetherAnimationExample build](https://pic.jonni.it/AetherAnimationExample_2020-05-04_00-48-30.png)

## Add *Aether.Animation* library to existing *MonoGame Windows/SharpDX* project
1. copy DLL files from `<this repo>/Aether.Extras/` folder somewhere to your project directory
2. add `Aether.Content.Pipeline.AnimationImporters.dll` and `Aether.Content.Pipeline.GraphicsImporters.dll` to the references in your *MonoGame Pipeline Tool*



3. add `Aether.Animation.dll` as a reference to your *Microsoft Visual Studio 2017* project

![](https://pic.jonni.it/2020-05-04_00-55-14.png)
![](https://pic.jonni.it/devenv_2020-05-04_00-57-39.png)
![](https://pic.jonni.it/devenv_2020-05-04_00-59-24.png)

4. have a look at the provided example project code ([`Game1.cs`](https://github.com/jmgraeffe/monogame-3d-animation-tutorial/blob/master/Game1.cs)), and copy over animation-related stuff to your code base

## What's next?
Check out the links on the right side of this page. This wiki has some other pages helping with:
- making compatible animated models in *Maya 2019*
- finding new resources helping with creating animated models

## Contribute!
The wiki might be extended in the future. If you want to contribute by yourself, feel free to do so!