## Including your own custom audio.
* ECC uses Unity's audio system.
    * This audio system does not work very well with Subnautica.
    * However until we find out how Subnautica handles sound we will have to do this.
* On the bright side, Unity's audio system is very easily compatible with AssetBundles.
    * Simply include any audio files related to the mod in the Asset Bundle.
        * Multiple audio files used for the same thing, for example Idle sounds, should all start with a common prefix.
        * There should not be two audio clips with the same name.