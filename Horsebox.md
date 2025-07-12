# Horsebox Item
<img width="64" height="64" alt="Horsebox" src="https://github.com/user-attachments/assets/1434f7cd-dbfe-4785-92df-84914a42a6f1" />

<br>

## Usage
The Horsebox item is used to transport horse entities around your world. Using the item on a horse while holding an open horsebox will convert the entity into NBT data and store it inside the horsebox, just like a fish bucket does. When you want to resummon your horse, use the horsebox again and the horse will pop back out.

https://github.com/user-attachments/assets/b3b8c1ae-cbf2-4d6c-9ef8-3d086c30b1ff

***

## Dev Notes
**Why:** This item aims to fix the issue of horses being more a burden when exploring because of their limited terrain capabilities. If you can move your horse portably you will be more likely to take it on adventures.

**Implementation:** The horsebox is modeled after fish buckets with some changes. Fish buckets do not store all the data of the entity, so I had to adapt some code. Horse NBT data is saved to a custom data component called `BOX_ENTITY_DATA` in the item. The leg work for saving the entity is inside an interface called `Boxable` that the `AbstractHorseEntity` class implements via a mixin. It defines two methods for the horse to implement and a static method that saves the data. This is called to convert the horse data and handle some item consume logic. Lastly, the horse bucks on release via the [horse's vanilla temper system](https://minecraft.wiki/w/Horse#Taming) and a static class that implements `ServerTickEvents.EndTick` to make the horse stop bucking after 40 ticks.