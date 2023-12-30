**Note: Rebuild Strategies are available since version 2.0.0 (Sponge 8 - MC 1.16.5) to see wiki for Sponge 7 (1.12.2) [click here.](https://github.com/Aquerr/WorldRebuilder/wiki/Creating-regions-API-7)**

___

## 🛠️ Creating/Deleting Regions

To create a region that will rebuild itself you need to do the following things:
 - Get the **WorldRebuilder wand**. To get it simply use ``/wr wand`` command.
 - Mark the desired region corners with your left and right click.
 - Use the ``/wr create_region <name> <rebuild strategy>`` command to create the region. [Check this page to see what strategies are available](https://github.com/Aquerr/WorldRebuilder/wiki/Rebuild-Strategies)

After that, your region is fully created and active.

To remove a region, simply type ``/wr delete_region <name>``.

## 🟢🔴 Marking regions as active or not active

Because regions rebuild themselves after being destroyed, it may be hard for you to edit them. You may want to delete a region and then create it again, but there is a better way for doing that.

Instead of deleting a region you can also mark is as **not active**. You can do it by using the following command ``/wr region <name> active <true|false>``. 

**Not active regions will not rebuild their blocks** and thus you will be able to edit them (build in them) how you want.

It is useful if you want to edit blocks inside a region you don't want to delete it and then create it again.

## 🔨 Change region rebuild time

It is possible to change the time after which the region will be rebuilt.

Simply run ``/wr region <name> restore_time <time>`` to change region's rebuild time.
``<name>`` is the name of the region you want to update and ``<time>`` is the new rebuild time.

## ⛏️ Change block drop in region

**By default** blocks inside region are being dropped on the ground after being destroyed. 

You can change this behaviour by using following command ``/wr region <name> drop_blocks <true|false>``

## 🔔 Notifications

Notifications can be used for **regions with continuous rebuild** to display messages at the certain point of time **before region rebuild**.

To list all existing notifications for a region use ``/wr region <name> list_notifications``.

To add a notification simply type ``/wr region <name> add_notification <timeBeforeRebuild> <message>``.

``<timeBeforeRebuild>`` accept values like ``10s``, ``25m``, ``1h`` etc.
``<message>`` is a message that will be displayed in the chat at that point of time. You can use a placeholder ``{REGION_NAME}`` to include region's name in the message.

For example:
``/wr region <name> add_notification 30s Region &a{REGION_NAME}&r will be rebuild in 30 seconds!``

Will result in message displayed 30 seconds before rebuild and the message will include region name in green.

⚠️ **Note: You can only have one message at the given point of time.**

To delete a notification use ``/wr region <name> delete_notification <timeBeforeRebuild>``.