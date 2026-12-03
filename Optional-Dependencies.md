**<p align="center"> All of these dependencies are OPTIONAL. You can run DeathHolgrams on its own, without needing to use any other plugins. However everything listed here will give you extra features, if you choose to use them. </p>**

___

# PlaceholderAPI
Plugin page: [www.spigotmc.org/resources/placeholderapi](https://www.spigotmc.org/resources/placeholderapi.6245/)  

### DeathHologram Placeholders
Use the following PAPI placeholder in other plugins (e.g scoreboards, tablist):
| Placeholder | Description |
| --- | --- |
| `%deathholograms_active%` | Returns the players active death hologram |

### Other Placeholders
You can use any PAPI placeholder in side the hologram designs. Just make sure you register the pack where appropriate (`/papi ecloud download <pack_name>`)

### Examples
<details>
  <summary>KDR ratio</summary>  

Use `/papi ecloud download statistics` to register this pack.  

![alt](https://i.ibb.co/FqkRWBLC/27e5110edb3f45ca0a41b3645967ee6a-1.gif)
```
hologram_groups:
  kdr:
    priority: 5
    design:
      - "&e%player% died"
      - "&7KDR -> &a%statistic_player_kills%&7/&c%statistic_deaths%"
```
</details>
<details>
  <summary>Rainbow placeholder</summary>  

Use `/papi ecloud download RainbowColor` to register this pack.  

![alt](https://i.ibb.co/YBVCVNX8/351a4d5cc947285a465ec4fab44c1c4c-1.gif)
```
hologram_groups:
  rainbow:
    priority: 4
    design:
      - "%RainbowColor_-------------%"
      - "%RainbowColor_%player% died here%"
      - "%RainbowColor_-------------%"
```
</details>

___

# DecentHolograms
<p align="center"> If you are using versions 1.16 - 1.19.3, it is highly recommended that you use this dependency so it controls the spawning of your holograms. </p>  
If you have alot of death holograms spawned at once, then you may get performance issues when not using this dependency on those versions.  

DecentHolograms uses packets to spawn holograms on all server versions. DeathHolograms only uses packets to spawn holograms above 1.19.4, in the versions below, it uses invisble armor stands (which are classed as entities). Packets > Entities. When you have alot of entities it can impact server performance.  
Plugin page: [https://www.spigotmc.org/resources/decentholograms](https://www.spigotmc.org/resources/decentholograms-1-8-1-21-11-papi-support-no-dependencies.96927/)


### Limitations
You cannot use the "Actions" and "Pages" features of DecentHolograms. 

### Benefits
It gives you the ability to place entities, player heads, skull textures, animations, hex gradients, animations and more(see their Wiki) inside the hologram designs.

### Examples
<details>
  <summary>Entity Hologram</summary>  

![alt](https://i.ibb.co/bMMzRh8d/6efa831a03478ef7b79169766fdfa879-1.gif)

```
hologram_groups:
  entity:
    priority: 10
    design:
      - "&e█&0█&e█&0█&e█&0█&e█&0█&e█&0█"
      - "&e&l%player% &0&ldied &e&lhere"
      - "#ENTITY: BEE"
      - " "
      - "&e█&0█&e█&0█&e█&0█&e█&0█&e█&0█"
```
</details>
<details>
  <summary>Hex gradient Hologram</summary>  

![alt](https://i.ibb.co/bRv7fcNq/503a861ab73ee25a6977b984ae1b69d1-1.gif)

```
hologram_groups:
  gradient:
    priority: 5
    design:
      - "<#B22AFE>Gradient Text</#ff8157>"
      - "<#6CF5F3>&nMade possible with the</#1FBF37>"
      - "<#FF7F1C>&lDECENT HOLOGRAMS dependency</#ED7BDB>"
      - "<RAINBOW1>Rainbow Text</RAINBOW>"
      - "<RAINBOW1>-----------</RAINBOW>"
```
</details>
<details>
  <summary>Heads</summary>  

![alt](https://i.ibb.co/XxwnBXK8/8f37b4fae2819511e479da75bffe15f2-1.gif)

```
hologram_groups:
   heads:
    priority: 30
    design:
    - "&c%player%"
    - "#HEAD: PLAYER_HEAD (%player%)"
    - "&cdied to %killer%"
    - "#HEAD: PLAYER_HEAD (%killer%)"
```
</details>
<details>
  <summary>Animations</summary>  

![alt](https://i.ibb.co/4ZZ8c2Kx/7a3a63a948278966d6b60f4e0a8d64ac-1.gif)

```
hologram_groups:
  animation:
    priority: 4
    design:
    - "<ANIM:wave:&b,&f>These animations are</ANIM>"
    - "<#ANIM:burn:&f,&6&l>only possible if you</#ANIM>"
    - "<#ANIM:typewriter>use the Decent Holograms hook</#ANIM>"
```
</details>

___

# FancyHolograms
<p align="center"> Use this plugin if you want to use MiniMessages in your holograms </p>  

If you are using Paper (Not Spigot) and 1.19.4 or above, then you can hook DeathHolograms with FancyHolograms to take advantage of their MiniMessage support.  
Plugin page: [https://modrinth.com/plugin/fancyholograms](https://modrinth.com/plugin/fancyholograms)


### Limitations
You cannot use the "Click", "Hover", "Keybind", "Insersion", or "Selector" features of MiniMessages/FancyHolograms. 

### Benefits
It gives you the ability to use MiniMesasges inside your holograms. This means you can use things like shadows, player heads, gradients, new fonts (when using custom texture packs), NBT data and more ([see the MiniMessages Wiki](https://docs.papermc.io/adventure/minimessage/format/)) inside the hologram designs.

### Examples
<details>
  <summary>Hex Hologram</summary>  

![alt](https://i.ibb.co/7xj76BGX/9d3711b7c028e8421e70676b127dd4c0-1.gif)

```
hologram_groups:
  fancyHoloHexcolour:
    priority: 10
    design:
      - "<#ff8e1c>%killer%%cause%"
      - "<#db162a>killed"
      - "<#6632ab>%player% here"
```
</details>
<details>
  <summary>Shadow Hologram</summary>  

![alt](https://i.ibb.co/qF0t5fx8/9582fae19bad3e0ff889c1c653659fa3-1.gif)

```
hologram_groups:
  fancyHoloShadow:
    priority: 5
    design:
      - "<shadow:red>This is <shadow:aqua:0.5>a shadow</shadow>!"
      - "<yellow><shadow:white>%player% died here</shadow>!"
```
</details>
<details>
  <summary>Heads</summary>  

![alt](https://i.ibb.co/F4h5T2ZK/920fb3e2c1eef0ef10bf83fb7616d5d5-1.gif)

```
hologram_groups:
   heads:
    priority: 30
    design:
      - "&r<head:%killer%> %killer%"
      - "killed"
      - "&r<head:%player%> %player%"
```
</details>