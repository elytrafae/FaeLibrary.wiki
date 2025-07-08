## public virtual void ModifyUpdateRate(Projectile projectile, ref StatModifier speed)
Allows you to dynamically change the tick rate of projectiles.

Takes care of fractional numbers under the hood by fluctuating tickrate if needed, so just add any number you want!

Avoid using this if there is a better alternative!

## public virtual bool? CanBenefitFromSummonTagBonuses(Projectile projectile)
Allows you to force certain projectiles to be affected by summon tag bonuses or not.

NOTE: Under the hood this is done by changing what Projectile.IsMinionOrSentryRelated returns, as well as patching vanilla. Anything not using this for tag bonuses... Use standard stuff pls.

Return null if you want to let vanilla behavior through, true if you want this projectile to count for tag bonuses, and false if you don't want it to count

## public virtual void ModifySummonTagEffectveness(Projectile projectile, ref StatModifier effectiveness)
Allows you to dynamically change the summon tag effectiveness of the projectile.

Only runs on projectiles that can benefit from summon tag bonuses!

## public virtual void IgnoreExtraUpdatesBeforeAI(Projectile projectile)
Allows you to run code before the projectile's AI runs.

This also runs once and only once regardless of how many times AI runs in a single frame!

## public virtual void ModifyContinuouslyUpdatingDamage(Projectile projectile, Player owner, ref StatModifier damage)
Allows you to dynamically update the damage of minions, sentries and all "Continuously Updating" projectiles based on more than just the damage stat of the player!

## public virtual void ModifyContinuouslyUpdatingCritChance(Projectile projectile, Player owner, ref float crit)
Allows you to dynamically update the crit chance of minions, sentries and all "Continuously Updating" projectiles based on more than just the crit stat of the player!

## public virtual void ModifyContinuouslyUpdatingArmorPenetration(Projectile projectile, Player owner, ref float armorpen)
Allows you to dynamically update the armor penetration of minions, sentries and all "Continuously Updating" projectiles based on more than just the armor penetration stat of the player!