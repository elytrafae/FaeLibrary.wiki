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

