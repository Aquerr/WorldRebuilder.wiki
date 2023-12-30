**Note: Rebuild Strategies are available since version 2.0.0 (Sponge 8 - MC 1.16.5) to see wiki for Sponge 7 (1.12.2) [click here.](https://github.com/Aquerr/WorldRebuilder/wiki/Creating-regions-API-7)**

____

In **WorldRebuilder**, a region can be setup with different **rebuild strategy** to fulfill your needs.

A **rebuild strategy** is basically a way of how blocks are rebuild in a region.

## 🔨 Available strategies

**Available strategies are**:
 - ``SAME_BLOCK`` - rebuild same block that has been destroyed
 - ``SAME_BLOCK_CONTINUOUS`` - rebuild entire region continuously
 - ``RANDOM_BLOCK_FROM_LIST`` - rebuild block that has been destroyed with one blockstate from given block list
 - ``RANDOM_BLOCK_FROM_LIST_CONTINUOUS`` - rebuild block that has been destroyed with one blockstate from given block list continuously

## 🔨 Same block strategies

Both ``SAME_BLOCK`` and ``SAME_BLOCK_CONTINUOUS`` rebuild same block in the region.

``SAME_BLOCK`` simply schedules a rebuild task after block got destroyed. The rebuilt block will have the same data as the block that got destroyed.

``SAME_BLOCK_CONTINUOUS`` runs always. It rebuilds the region every desired number of seconds, configured with ``/wr region <name> restoreTime <time>``.

⚠️ **Important Note:** ``SAME_BLOCK_CONTINUOUS`` **should be used only for small regions as it stores data for each block in the region. If you want to rebuild a region consisting of only one block, consider using** ``RANDOM_BLOCK_FROM_LIST_CONTINUOUS`` **as it is much more efficient because it does not need to scan the region and collect its blocks**.

## 🔨 Random block strategies

Strategies ``RANDOM_BLOCK_FROM_LIST`` and ``RANDOM_BLOCK_FROM_LIST_CONTINUOUS`` accept a list of blockstates that will be used to rebuild a block.

Those lists can have include same blockstate more that once. This is useful when you want to create a chance for each block to show up.
For example, if you would like to have a region that constantly rebuilds itself with ores but having a chance for each ore to show up.

Let's say you would like to have the following setup in your region:
 - 10% chance for diamond ore
 - 20% chance for gold ore
 - 30% chance for iron ore
 - 40% chance for coal ore

In such situation, you could run the following command.

``/wr region myregion strategy RANDOM_BLOCK_FROM_LIST_CONTINUOUS minecraft:diamond_ore minecraft:gold_ore minecraft:gold_ore minecraft:iron_ore minecraft:iron_ore minecraft:iron_ore minecraft:coal_ore minecraft:coal_ore minecraft:coal_ore minecraft:coal_ore`` 