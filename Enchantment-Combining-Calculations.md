The following steps are taken to determine the cost of combining enchantments from two **compatible items.**

### Compatible Items: 
Any two of the same item, an item and an enchanted book, or two enchanted books, can be combined at an anvil.
***
### Definitions:
Let **levelCost** be the amount of levels required for this operation. **levelCost** has an initial value of one.

Let **toForge** be the item in the first slot of the anvil. (This is the item being modified), and **catalyst** be the item in the second slot of the anvil.

Let **finalItem** be the resulting item of the operation. Initially, **finalItem** and **toForge** are the same.

Let the **weight** of an enchanted item be the value of its enchantments. It is calculated as follows:
* Initially, **weight** is set to 0. 
* For every enchantment on the item:
    * Multiply the level of the enchantment by a value based on its rarity (COMMON = 1, UNCOMMON = 1.5, RARE = 2, VERY_RARE = 2.5)
    * Add this number to **weight**.

Let **weight()** be a function which returns the **weight** of the enchanted item, based on the previous procedure.
***
### Procedure:

For every enchantment on **catalyst**, do the following:
* If the enchantment is also present on **toForge** with the same level, and the enchantment is not at its maximum level, then **finalItem** will have the level of this enchantment raised by one. **levelCost** will be increased by 1.  
* If the enchantment is not present on **toForge**, and is not directly incompatible with the other enchantments on **toForge** (e.g, Sharpness, Smite and Bane of Arthropods are directly incompatible), then:
    * If **toForge** is a book or an enchanted book, the resulting enchanted book **finalItem** will have this enchantment applied.
    * If **toForge** is a weapon, armor piece, or other durability-based item, and the enchantment is compatible with **toForge**, then the resulting item **finalItem** will have this enchantments applied.

Then, take the smaller of **weight(**finalItem**)** - **weight(**toForge**)** and **weight(**finalItem**)** - **weight(**catalyst**)**, and add it to **levelCost**.

If **levelCost** is greater than 39, it is set to 39. If for some combination this procedure has no effect, vanilla behaviour will be used instead.









