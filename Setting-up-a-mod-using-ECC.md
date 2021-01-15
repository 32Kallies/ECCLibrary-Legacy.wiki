You want to begin setting up a mod like usual. Make sure to reference SMLHelper and ECCLibrary.

In your patch file, make sure to add `using ECCLibrary;`.

You might want a static reference to your AssetBundle in your mod class. The first line in your Patch method should be where you set the reference to this. [Go here to learn about loading an AssetBundle](https://github.com/LeeTwentyThree/ECCLibrary/wiki/Creating-&-loading-AssetBundles-for-ECC).

If your mod uses custom audio, in the next line you should access `ECCAudio.RegisterClips` to load all clips from your AssetBundle into ECC's audio list.

Example:
```
using QModManager.API.ModLoading;
using ECCLibrary;
using UnityEngine;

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
Now you are ready to begin writing your own creatures.