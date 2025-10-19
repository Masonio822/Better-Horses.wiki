# Horse Movement Speed Buff
Horses have had their base movement speed increased by a slight amount. The buff is calculated by adding `0.06` to this formula: `(0.45F + randomValue * 0.3 + randomValue * 0.3 + randomValue * 0.3) * 0.25` where `randomValue` is always 1 **if nobody else messed with the vanilla code**.

## Dev Note
**Why:** This was changed because in some circumstances horses could be slower than a player's sprint-jumping speed, and simply because horses are often times too slow to warrant maintaining them.

**Implementation:** I added a mixin to the `getChildMovementSpeedBonus()` method in the `AbstractHorseEntity` class which is used to calculate the base horse of the speed. The mixin intercepts the return value and adds `0.06` to it.