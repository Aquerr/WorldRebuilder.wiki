Here you can find all permissions for **WorldRebuilder**

Recommended is to avoid giving these permissions to the normal players as this plugin should be mainly used by admins.

## 🔏 List of Permissions 🔏

| Command | Usage | Permission | Description |
| :------------- |------|-------------| -----|
| All commands | `/wr` | `worldrebuilder` | Gives access to **all commands** |
| Help Command | `/wr help` | `worldrebuilder.command.help` | Gives access help command |
| Wand Command | `/wr wand` | `worldrebuilder.command.wand` | Gives access to wand command |
| List Command | `/wr list` | `worldrebuilder.command.list` | Shows the list of all regions |
| Create Command | `/wr create_region <name> <rebuild_strategy> [<predefined_blocks>]` | `worldrebuilder.command.create_region` | Create a region |
| Delete Command | `/wr delete_region <name>` | `worldrebuilder.command.delete_region` | Delete a region |
| Region Command | `/wr region` | `worldrebuilder.command.region` | Gives access to all region commands |
| Info Command | `/wr region <region> info` | `worldrebuilder.command.region.info` | Gives access to info command |
| Restore Time Command | `/wr region <region> restore_time <time>` | `worldrebuilder.command.region.restore_time` | Change region rebuild time |
| Active Command | `/wr region <region> active <true\|false>` | `worldrebuilder.command.region.active` | Activate/Deactivate region |
| Drop Blocks Command | `/wr region <region> drop_blocks <true\|false>` | `worldrebuilder.command.region.drop_blocks` | Change if block could drop loot |
| Force Rebuild Command | `/wr region <region> force_rebuild` | `worldrebuilder.command.region.force_rebuild` | Force rebuilds region
| Strategy Command | `/wr region <region> strategy <new_strategy> [<predefined_blocks>]` | `worldrebuilder.command.region.strategy` | Change region rebuild strategy
| Strategy Command | `/wr region <region> list_notifications` | `worldrebuilder.command.region.list_notifications` | List notifications for given region
| Strategy Command | `/wr region <region> add_notification <timeBeforeRebuild> <message>` | `worldrebuilder.command.region.add_notification` | Add notification for given region
| Strategy Command | `/wr region <region> delete_notification <timeBeforeRebuild>` | `worldrebuilder.command.region.delete_notification` | Delete notification for given time before rebuild
| Tasks Command | `/wr tasks` | `worldrebuilder.command.scheduler_tasks` | For debug purposes. Shows list of active WR scheduler tasks