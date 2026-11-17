If you need a clean copy of the config, get it [here](https://github.com/Soapiee/DeathHolos/blob/master/core/src/main/resources/config.yml)

# Settings
    settings:
      update_notification: true
      language: lang_en
      hologram_spawning_system: priority
      despawn_time: 20
      height_above_death_location: 1
      hologram_on_player_kill_only: false
      max_hologram_per_player: 5
      prioritize_hologram_hook: true

___
### Update Notification
    update_notification: false  
Default: true  
Do you want there to be a notification when there is a plugin update available?  
This includes one sent in console on server startup, and one sent to admins when they log in.

___
### Language
    language: lang_nl
Default: `lang_en`  
Valid languages: `lang_en`, `lang_es`, `lang_fr`, `lang_de`, `lang_nl`  

___
### Selection System
    hologram_spawning_system: selector  
Default: `priority`  
Valid options: `priority`, `selector`  

This settings tells the plugin how to decide which death hologram to spawn for a player who has permissions for multiple holograms. This setting cannot be changed with a plugin reload, the server must be restarted.
  
**Priority**  
The hologram with the highest priority (lowest number) will be used. You must set a priority value for each hologram group.
If they lose permission to their active hologram, then the next higher priority hologram (that they have permission to) will be used.

**Selector**  
!! This only works in 1.15 and above !!  
The player must select which death hologram they want to use. To do this they can use the command `/deathholos select <hologram>`.  
If they lose permission to their active hologram, then a new one (that they have permission to) will be selected at random.

___
### Hologram Duration
    despawn_time: 60
Default: 20  
How long do you want the hologram to remain for? It will despawn after this amount of seconds.

___
### Hologram Height
    height_above_death_location: 3
Default: 0.5  
How many blocks above the players death location do you want it to spawn.  
Can be a decimal number. 0.5 is half a block, 1 is a whole block.  

___
### Spawn on PvP only
    hologram_on_player_kill_only: 3
Default: false  
Should holograms **ONLY** spawn when the player dies to another player?  
If this is set to false, a hologram will spawn when a player to a player, an entity (zombie) or the environment (fall damage)

___
### Maximum Holograms
    max_hologram_per_player: 3
Default: 5  
The maximum amount of holograms that will spawn per player.  
If X holograms already exists for a player and they die again, no more will spawn, until atleast one other has despawned.
This is to prevent server performance abuse from a player dying over and over again.

___
### Prioritize Hologram Plugin
    prioritize_hologram_hook: true
Default: true  
If you have "DecentHolograms" installed on your server, should this plugin be prioritized when spawning the death hologram?  
Set to "false" if you want this plugin to handle holograms.

IMPORTANT: For versions 1.16 - 1.19.3, it is highly recommended that you set this to true and install the DecentHolograms plugin, so it will spawn the holograms. This is due to that plugin using (client based) packets, rather than this plugin using armor stand entities, which could impact server performance if you have a lot of death holograms active at once. If you want more explanation on this, feel free to DM me

___


# Hologram groups
    hologram_groups:
      donator:
        priority: 1
        permission: deathholos.group.donator
        design:
          - "&a★ ★ ★ ★ ★"
          - " "
          - "%player% died to %killer%%cause%"
          - " "
          - "&a★ ★ ★ ★ ★"
      basic:
        priority: 10
        design:
          - "&a------"
          - "%player% died to %killer%%cause%"
          - "example line 2"
          - "&a-----"
___
### Group Name
    hologram_groups:
      donator:
This can be anything. It is the name of your hologram group.  
You will use this to indentify the hologram.

___
### Priority
**This field is only valid when using the priority hologram spawning system (see setting above)**

    hologram_groups:
      donator:
        priority: 1
This must be a whole number.  
"1" is the highest priority you can have. Higher value numbers are lower priorities.  

___
### Permission
**This field is optional**

    hologram_groups:
      donator:
        priority: 1
        permission: deathholos.hologram.permission
If no permission is set for the group, it will default to `deathholos.group.{hologram_group_name}`. In the above example, it would default to `deathholos.group.donator` if a permission node wasnt set up.  

___
### Sound
**This field is optional**

    hologram_groups:
      donator:
        priority: 1
        sound: ENTITY_SHULKER_SHOOT
If no sound is set, then no sound will be played. This feature is optional. Either remove the field, or set it to "null".  
You must enter a valid sound. Find them here: https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Sound.html

___
### Design
    hologram_groups:
      donator:
        priority: 1
        design:
        - "&c+-+-+-+-"
        - "%player% died to %killer%%cause%"
        - "&c+-+-+-+-"
This is a list of the lines you want in your hologram.  
Hex colors and Minecraft colors are supported here.  
You can use the placeholders `%player%`, `%killer%`, `%cause%` or any [PlaceholderAPI](https://wiki.placeholderapi.com/users/placeholder-list/minecraft/) placeholder here.  
IF the player dies to a player, the `%cause%` placeholder will be blank.  
IF the player dies to anything other than a player the `%killer%` placeholder will be blank.  
The idea behind this is so, you can use both placeholders to show how they died, regardless of how it happened.