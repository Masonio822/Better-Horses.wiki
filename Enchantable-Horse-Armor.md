# Enchantable Horse Armor
Horse armor can now be enchanted with chestplate enchantments such as protection and thorns. These enchantments work the same way as they do on normal armor, with the exception of thorns not dealing durability damage to the horse armor.

![Enchantable Horse Armor](https://github.com/user-attachments/assets/8eb81dac-7f40-4381-9d95-5ecae0d7f160)

## Dev Note
**Why:** Horse armor is enchantable to make horses more durable and maybe viable for PvP purposes.

**Implementation:** Horse armor is enchantable by adding the horse armor tag defined by the mod to the chest armor enchantable item tag. The glint on the horse is created by mixing the `HorseArmorFeatureRenderer` class's render method.