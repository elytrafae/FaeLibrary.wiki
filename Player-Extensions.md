These are methods that can be called on the vanilla Player class if FaeLib is included in the project

## public static ref StatModifier GetRangedVelocity(this Player player)
Gives you a StatModifier you can use to change ranged projectile velocity.
NOTE: This actually increases the projectile's tick rate, not velocity. I wish I could confidently change velocity, but... yeah...

## public static ref StatModifier GetSummonSpeed(this Player player)
Gives you a StatModifier you can use to change the tick rate of minions and sentries.

## public static ref StatModifier GetSummonTagEffectiveness(this Player player)
Gives you a StatModifier you can use to change summon tag effectiveness of all projectiles the player has.

## public static ref StatModifier GetWingTimeStat(this Player player)
Gives you a StatModifier you can use to change the player's wing time. Does not affect rocket boots!

## public static ref StatModifier GetItemSizeStat<T>(this Player player) where T : DamageClass
Gives you a StatModifier you can use to change the size of items swung by the player, by damage class.

## public static ref StatModifier GetItemSizeStat(this Player player, DamageClass dmgClass)
Gives you a StatModifier you can use to change the size of items swung by the player, by damage class. 

For melee size, pass in DamageClass.Melee

For whip size, pass in DamageClass.SummonMeleeSpeed

# Mount Stats
## public static ref StatModifier GetMountAcceleration(this Player player)
Gives you a StatModifier you can use to change the player's mount's acceleration

## public static ref StatModifier GetMountDashSpeed(this Player player)
Gives you a StatModifier you can use to change the player's mount's dash speed

## public static ref StatModifier GetMountRunSpeed(this Player player)
Gives you a StatModifier you can use to change the player's mount's run speed

## public static ref StatModifier GetMountJumpHeight(this Player player)
Gives you a StatModifier you can use to change the player's mount's jump height

## public static ref StatModifier GetMountJumpSpeed(this Player player)
Gives you a StatModifier you can use to change the player's mount's jump speed

## public static ref StatModifier GetMountFallDamage(this Player player)
Gives you a StatModifier you can use to change the player's mount's fall damage