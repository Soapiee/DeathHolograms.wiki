# Admin Commands
| Command | Permission | Description | Default |
| --- | --- | --- | --- |
| /adh, /admindh, /adeathholos | `deathholos.admin` | Allows access to the admin command | OP |
| /adh help | `deathholos.admin` | Access to the admin help command | OP |
| /adh version | `deathholos.admin` | Displays the version of the plugin | OP |
| /adh reload | `deathholos.admin.reload` | Reloads the plugin | OP |
| /adh spawn [hologram_group] | `deathholos.admin` | Spawns the hologram at your location | OP |
| | `deathholos.admin.updatenotif` | Gives the user a notification if the plugin has an update | OP |

# Player Permissions
| Command | Permission | Description | Default |
| --- | --- | --- | --- |
|  | `deathholos.silentdeath` | A player will die without a hologram spawning | false |
|  | `deathholos.group.{hologram_group}` | The hologram with this permission, will spawn when the players dies. If one isnt set for a player, the hologram with the lowest priority will spawn. If a player has multiple hologram group permissions, the one with the highest priority will be used. | false |
