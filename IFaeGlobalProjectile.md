## public virtual void ModifyUpdateRate(Projectile projectile, ref StatModifier speed)
Allows you to dynamically change the tick rate of projectiles.

Takes care of fractional numbers under the hood by fluctuating tickrate if needed, so just add any number you want!

Avoid using this if there is a better alternative!

