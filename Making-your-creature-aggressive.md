# Initial remarks
So, you want to make a new aggressive fish, huh? A shark? A leviathan? Fun fact: Mods with aggressive leviathans seem to get a disproportionate amount of downloads compared to those without. Unfortunately, that also means peaceful fish go underappreciated. If placed correctly and given unique gimmicks, custom aggressive fauna can have a massive influence on the gameplay. So, let's get into starting on this.

# CreatureAsset properties/methods related to aggression
Below I will list properties you should override and methods you should call in your CreatureAsset that relate to aggression.

***

```public virtual bool EnableAggression {get; }```

You must override this property and set it to true if you want aggression to work correctly on this creature. It is only used internally by ECC and not directly by Subnautica, but still remember to set it to true!

***

```protected AggressiveWhenSeeTarget MakeAggressiveTo(float maxRange, int maxSearchRings, EcoTargetType ecoTarget, float hungerThreshold, float aggressionSpeed)```

Call this method as many times as needed in your "AddCustomBehaviour" implementation. On the internal level, each call adds an AggressiveWhenSeeTarget component with values adjusted based on the given parameters.

Parameters:
* maxRange: The max range in meters that this Creature can target creatures of this EcoTargetType.
* maxSearchRings: Search rings are a rather arbitrary thing, but they tie in with the maxRange. Most smaller sharks use 1 search ring, while Reaper Leviathans and Sea Dragons use 3.
* ecoTarget: This Creature will _only_ target creatures with the specified EcoTargetType.
* hungerThreshold: This creature will only look for creatures of the specified EcoTargetType if this Creature's hunger stat is above that value. Set to 0 for it to always attack.
* aggressionSpeed: The rate at which this Creature's aggressive stat increases per second while it has its eyes on a target.

Remarks:
* If you want more fine control over your Creature's targeting, do not hesitate to create your own Aggressiveness component.
* Most Creatures call method multiple times, so they can target different EcoTargetTypes.
* Some of the EcoTargetType values may be confusing.
 * EcoTargetType.Small includes most small fish.
 * EcoTargetType.Medium includes Rabbit Rays and Peepers.
 * EcoTargetType.Shark includes most aggressive fauna besides leviathans, and the player for reasons unknown
* Reaper Leviathans have an aggressionSpeed of 2 and stalkers have an aggresionSpeed of 1. Oddly enough the Sea Dragon is only 1 per second.

***

```public virtual AttackLastTargetSettings AttackSettings {get; }```

A property that defines how this creature will attack things. You should override this so you can have fine control over how your creature works.