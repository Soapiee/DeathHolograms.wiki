# Admin Commands
| Command | Permission | Description | Default |
| --- | --- | --- | --- |
| /adh, /admindh, /adeathholos | `deathholos.admin` | Allows access to the admin command | OP |
| /adh help | `deathholos.admin` | Access to the admin help command | OP |
| /adh version | `deathholos.admin` | Displays the version of the plugin | OP |
| /adh reload | `deathholos.admin.reload` | Reloads the plugin | OP |
| /adh spawn [hologram_group] | `deathholos.admin` | Spawns the hologram at your location | OP |
| /adh select [player] [hologram_group] | `deathholos.admin` | Select a hologram for a player. <br>If the `priority` hologram spawning system is enabled, then this command will be disabled | OP |
| | `deathholos.admin.updatenotif` | Gives the user a notification if the plugin has an update | OP |

# Player Permissions
| Command | Permission | Description | Default |
| --- | --- | --- | --- |
|  | `deathholos.group.{hologram_group}` | Gives a player access to the death hologram attached to this permission. | false |
| /dh, /deathh, /deathholos, /deathholograms | `deathholos.player` | A player will die without a hologram spawning | true |
| /dh view |  | A player can view which death hologram is currently active for them | true |
| /dh view [player] | `deathholos.player.others` | A player can view other players active death hologram | true |
| /dh select [deathhologram_id] |  | If the `selector` hologram spawning system is enabled, then players can select which hologram they want to use with this command.  <br>If the `priority` hologram spawning system is enabled, then this command will be disabled | true |
| /dh disable |  | Players can disable their death hologram with this command | true |
| /dh enable |  | Use this command to re-enable your death hologram | true |
