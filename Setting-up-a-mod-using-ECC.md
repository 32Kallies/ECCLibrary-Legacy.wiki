You want to begin setting up a mod like usual.

You will want to reference the following DLLS:
* In `Subnautica\Subnautica_Data\Managed`:
    * `Assembly-CSharp`
    * `Assembly-CSharp-firstpass`
    * `UnityEngine.AssetBundleModule`
    * `UnityEngine.AudioModule`
    * `UnityEngine.CoreModule`
* DLLs from other mods:
    * `ECCLibrary`
    * `SMLHelper`
* In `Subnautica\BepInEx\plugins\QModManager`:
    * `QModInstaller`

In your patch file, make sure to add `using ECCLibrary;`.

You might want a static reference to your AssetBundle in your mod class. The first line in your Patch method should be where you set the reference to this. [Go here to learn about loading an AssetBundle](https://github.com/LeeTwentyThree/ECCLibrary/wiki/Creating-&-loading-AssetBundles-for-ECC).

If your mod uses custom audio, in the next line you should access `ECCAudio.RegisterClips` to load all clips from your AssetBundle into ECC's audio list. [For more info click here.](https://github.com/LeeTwentyThree/ECCLibrary/wiki/Audio-with-ECC)

Example:
```
using QModManager.API.ModLoading;
using ECCLibrary;
using UnityEngine;
using System.Reflection;

[QModCore]
public static class QPatch
{
    public static AssetBundle assetBundle;

    [QModPatch]
    public static void Patch()
    {
        assetBundle = ECCHelpers.LoadAssetBundleFromAssetsFolder(Assembly.GetExecutingAssembly(), "deextinctionassets");
        ECCAudio.RegisterClips(assetBundle);

        //Patch creatures and stuff here
    }
}
```
Now you are ready to begin [writing your own creatures](https://github.com/LeeTwentyThree/ECCLibrary/wiki/Creating-a-basic-creature).