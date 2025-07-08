ItemCondition is a class that is meant to be used like vanilla's Condition system, except for given items instead of world/player conditions.

It has the following public constructors:
ItemCondition(LocalizedText Text, Func<Item, bool> Predicate)
ItemCondition(string LocalizationKey, Func<Item, bool> Predicate)
ItemCondition(Mod mod, string name, Func<Item, bool> Predicate)

Can be checked by calling `condition.IsMet(Item item)`

And the LocalizedText can be fetched by getting `condition.Text`

FaeLib defines a few of these:
- Any
- IsWeapon
- IsMeleeWeapon
- IsWhipWeapon
- IsRangedWeapon
- IsMagicWeapon
- IsSummonerWeapon
- IsMinionWeapon
- IsSentryWeapon
- IsAccessory

FaeLib also adds four methods for creating compound ItemConditions:
- GrammaticalAnd (displays as "x and y", but it checks for x OR y)
- GrammaticalAnd3 (same as above, but for three items)
- Not (negates the condition)
- ThisButNotThis (the first condition must be true and the second one must be false)