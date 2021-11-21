# Materials & Textures

## Initial remarks

This page exists to document the specifics of adding Textures and Materials onto your creatures.

The Standard Shaders in Unity do _not_ work properly in Subnautica and must be converted to the MarmosetUBER Shader via code. Luckily, ECCLibrary helps make it very easy.

If you do not know what a Material is, you should gain some more experience in using Unity before creating a mod.

## Material conversion

ECC automatically converts materials on Creature Assets. The method that contains the logic for this process is [ECCHelpers.ApplySNShaders](https://github.com/LeeTwentyThree/ECCLibrary/blob/a0ed2296db139967daa2084907d69040c200bd94/ECC%20Library/ECC%20Library/ECCHelpers.cs#L36).

This method takes in a GameObject to apply the Shader conversions to, and also takes in a UBERMaterialProperties struct to control how the conversion is done. In CreatureAssets where this conversion is done internally, the UBERMaterialProperties that are used come from the overrideable MaterialSettings property in the class.