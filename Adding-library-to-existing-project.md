## Add *Aether.Animation* library to existing *MonoGame Windows/SharpDX* project
1. copy DLL files from `<this repo>/Aether.Extras/` folder somewhere to your project directory
2. add `Aether.Content.Pipeline.AnimationImporters.dll` and `Aether.Content.Pipeline.GraphicsImporters.dll` to the references in your *MonoGame Pipeline Tool*

    ![](https://pic.jonni.it/Pipeline_2020-05-04_01-16-26.png)
    ![](https://pic.jonni.it/Pipeline_2020-05-04_01-18-26.png)

    <details>
      <summary>click if you've already an animated model in your content pipeline</summary>
      
      > In order to be able to import animations, you need to set the processor of the FBX file to `GPU AnimatedModel - Aether`, or `CPU AnimatedModel - Aether` respectively if you want to use the CPU to compute the animations.
      >
      >![](https://pic.jonni.it/Pipeline_2020-05-04_01-19-51.png)
    </details>

3. add `Aether.Animation.dll` as a reference to your *Microsoft Visual Studio 2017* project

    ![](https://pic.jonni.it/2020-05-04_00-55-14.png)
    ![](https://pic.jonni.it/devenv_2020-05-04_00-57-39.png)
    ![](https://pic.jonni.it/devenv_2020-05-04_00-59-24.png)

4. have a look at the provided example project code ([`Game1.cs`](https://github.com/jmgraeffe/monogame-3d-animation-tutorial/blob/master/Game1.cs)), and copy over animation-related stuff to your code base

### Using the sample animated model to test
If you want to use the sample animated model from the example project to test, you obviously need to add the FBX file to your content pipeline too, and not-so-obviously, change the processor to `GPU AnimatedModel - Aether`, or `CPU AnimatedModel - Aether` respectively if you want to use the CPU to compute the animations:

![](https://pic.jonni.it/Pipeline_2020-05-04_01-19-51.png)