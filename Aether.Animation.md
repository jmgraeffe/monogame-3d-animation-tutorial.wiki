*Aether.Animation* is part of the [*Aether.Extras* library from *tainicom*](https://github.com/tainicom/Aether.Extras) which offers additional features for the MonoGame ecosystem. Although this is not what was used in *Maker's Revenge*, it is newer and works out of the box with the current MonoGame version.

## Getting Started
The following tutorials assume that you already installed the current MonoGame version (in our case *MonoGame 3.7.1*). Also, your operating system needs to be Windows in order to use the precompiled binaries of *Aether.Extras*.

### Get the example to work
1. clone repository containing the AetherAnimationExample project (this one)
```
git clone https://github.com/jmgraeffe/monogame-3d-animation-tutorial.git
```
2. go to `AetherAnimationExample` directory
3. open the project with *Microsoft Visual Studio 2017* by double-clicking on the `AetherAnimationExample.csproj` file
4. compile it, should work out of the box and will look like that:


### Add *Aether.Animation* library to existing *MonoGame Windows/SharpDX* project


A good start is to have a look at the examples. The respective instructions are differentiated with numbers 1 and 2:

1. [original example from Aether.Extras repository](https://github.com/tainicom/Aether.Extras/tree/master/Samples/Animation)
2. [minimal example from this repository](https://github.com/jmgraeffe/monogame-3d-animation-tutorial/tree/master/AetherAnimationExample) (could be useful if you don't have any existing game code yet)

Clone the repositories to any directory with:

1. `git clone https://github.com/tainicom/Aether.Extras.git`
2. `git clone https://github.com/jmgraeffe/monogame-3d-animation-tutorial.git`

Switch to the project directory of the actual example:

1. located in `Aether.Extras/Samples/Animation`
2. located in `AetherAnimationExample`

Open the project with Visual Studio (in our case: *Visual Studio 2017 Community Edition*):

1. double-click on `Samples.Animation.WINDOWS.MG.csproj`
2. double-click on `TODO`

Now, the references to the *Aether.Animation* (and maybe also *Aether.Shaders.InfiniteGrid*) are missing in Visual Studio which causes the program to not compile:

![VS 2017: Missing References](https://pic.jonni.it/devenv_2020-05-01_16-47-58.png)

For `Aether.Animation`, that is because the paths are 