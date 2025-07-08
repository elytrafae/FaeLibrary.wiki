FaeLib offers multiple interfaces that can be added onto certain classes to give them additional functionality through hooks, similarly to tModLoader. However, the methods cannot be "overridden" due to interface methods not being able to be overridden. Instead, the methods have to be implemented.

I would recommend using the method's full name for implementation to minimize user error, as implementing with the simple name runs the risk of misspelling something and nothing happening, with no warnings.

The following is an example for making every magic projectile benefit from summon tag bonuses.

```cs
public class MyExampleGlobalProjectile : GlobalProjectile, IFaeGlobalProjectile {

    bool? IFaeGlobalProjectile.CanBenefitFromSummonTagBonuses(Projectile projectile) {
        if (projectile.CountsAsClass(DamageClass.Magic)) {
            return true;
        }
        return null;
    }
}
```