The following steps are taken to determine the cost of combining enchantments from two **compatible items.**

### Compatible Items: 
Any two of the same item, an item and an enchanted book, or two enchanted books, can be combined at an anvil.
***
### Procedure:
Let **levelCost** be the amount of levels required for this operation. **levelCost** has an initial value of one.

Let **toForge** be the item in the first slot of the anvil. (This is the item being modified), and **catalyst** be the item in the second slot of the anvil.

For every enchantment on **catalyst**, do the following:
* If the enchantment is also present on **toForge** with the same level, and the enchantment is not at its maximum level, the resulting item will have the level of this enchantment raised by one. **levelCost** will be increased by 1.  
* If the enchantment is not present on **toForge**, and is not directly incompatible with the other enchantments on **toForge** (e.g, Sharpness, Smite and Bane of Arthropods are directly incompatible), then:
    * If **toForge** is a book or an enchanted book, the resulting enchanted book will have this enchantment applied.
    * If **toForge** is a weapon, armor piece, or other durability-based item, and the enchantment is compatible with **toForge**, then the resulting item will have this enchantments applied.


