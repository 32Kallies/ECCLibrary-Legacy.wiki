Once you have set up your asset bundle and main patch method you are ready to get started on your first creature.

## Step one: Creature class
* Create a new class and name it something unique.
* Add these two lines to the top: `using ECCLibrary;` and `using UnityEngine;`.
* Also ensure this class inherits from CreatureAsset.
## Step two: Basic overrides 
* You should have some errors at this point.
* Automatically implement the abstract class and automatically generate the constructor.
    * To do that (In Visual Studio), simply click on the class name and press `Ctrl + .` and you should see all the actions that I listed, plus a few more.
* Please fill out all these overrides. Leaving **any** override as `throw new NotImplementedException();` **will** cause errors.
    * Most of these overrides are documented! Simply hover over their names and it should show a short description.

### An example of what it may look like now:
```
using ECCLibrary;
using UnityEngine;
//any other necessary 'using statements'

namespace DeExtinctionMod
{
    public class TestCreature : CreatureAsset
    {
        public TestCreature(string classId, string friendlyName, string description, GameObject model, Texture2D spriteTexture) : base(classId, friendlyName, description, model, spriteTexture)
        {
        }

        public override TechType CreatureTraitsReference => TechType.Peeper;

        public override BehaviourType BehaviourType => BehaviourType.SmallFish;

        public override LargeWorldEntity.CellLevel CellLevel => LargeWorldEntity.CellLevel.Near;

        public override SwimRandomData SwimRandomSettings => new SwimRandomData(true, new Vector3(10f, 10f, 10f), 3f, 1f, 0.1f);

        public override EcoTargetType EcoTargetType => EcoTargetType.SmallFish;

        public override void AddCustomBehaviour(CreatureComponents components)
        {
            //if you have special components you want to add here (like your own custom CreatureActions) then add them here
        }

        public override void SetLiveMixinData(ref LiveMixinData liveMixinData)
        {
            liveMixinData.maxHealth = 20f;
        }
    }
}
```