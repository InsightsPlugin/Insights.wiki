# config.yml
This file is the main configuration file of Insights v6.
This file will be automatically kept up to date.
The config exists of the following settings:

## settings.concurrent-scan-threads
**Description:** This setting configures the amount of threads Insights will use for scanning. A value of `-1` means all threads will be used.
<br>
**Values:** Integer
<br>
**Default:** `-1`

## settings.chunk-scan-mode
**Description:** Determines the scanning mode of Insights. The `ALWAYS` option means Insights will always scan chunks around the player. Insights will scan a 1 chunk radius around a player, as the player roams around. **Note:** This operation is very expensive if you have a lot of players (especially players with fly mode). The `MODIFICATION` is better for most servers: this will force Insights to only scan chunks when the player modifies a chunk.
<br>
**Values:** `ALWAYS`, `MODIFICATION`
<br>
**Default:** `MODIFICATION`

## settings.notification-type
**Description:** This setting configures the notification type of Insights when displaying limits, or when displaying progress of a scan. When BOSSBAR is not a valid type (1.8 servers) Insights will use `ACTIONBAR` by default.
<br>
**Values:** `BOSSBAR`, `ACTIONBAR`
<br>
**Default:** `BOSSBAR`

## settings.bossbar-notification.color
**Description:** When the **settings.notification-type** is set to `BOSSBAR`, this represents the color of the bossbar. 
<br>
**Values:** `BLUE`, `GREEN`, `PINK`, `PURPLE`, `RED`, `WHITE`, `YELLOW`
<br>
**Default:** `BLUE`

## settings.bossbar-notification.style
**Description:** When the **settings.notification-type** is set to `BOSSBAR`, this represents the style (amount of segments) of the bossbar.
<br>
**Values:** `SOLID`, `SEGMENTED_6`, `SEGMENTED_10`, `SEGMENTED_12`, `SEGMENTED_20`
<br>
**Default:** `SEGMENTED_10`

## settings.bossbar-notification.flags
**Description:** When the **settings.notification-type** is set to `BOSSBAR`, this list allows you to configure any flags you may want to give to the bossbar, while it is being displayed.
<br>
**List Values:** `DARKEN_SKY`, `PLAY_BOSS_MUSIC`, `CREATE_FOG`
<br>
**Default:** `[]`

## settings.bossbar-notification.duration-ticks
**Description:** When the **settings.notification-type** is set to `BOSSBAR`, this is the timeout for the bossbar, ie after how many ticks it will disappear after being shown.
<br>
**Values:** Integer
<br>
**Default:** `60`

***

## settings.worldedit-integration.enabled
**Description:** This setting configures the hook into WorldEdit, which allows Insights to block (or replace!) limited blocks when players are performing WorldEdit actions.
<br>
**Values:** Boolean
<br>
**Default:** `true`

## settings.worldedit-integration.type
**Description:** This setting configures what action Insights should do when it encounters a limited block in a WorldEdit action. When set to `REPLACEMENT`, Insights will use the **settings.worldedit-integration.replacement-block** as replacement for the limited block. When set to `UNCHANGED`, Insights will let WorldEdit not perform any action on the block, which means, that any block which was present at the location will be left untouched.
<br>
**Values:** `REPLACEMENT`, `UNCHANGED`
<br>
**Default:** `REPLACEMENT`

## settings.worldedit-integration.replacement-block
**Description:** When **settings.worldedit-integration.type** is set to `REPLACEMENT`, this block will be used to replace a limited block for the user performing the specified action.
<br>
**Values:** Block ([Materials 1.8-1.12](https://papermc.io/javadocs/paper/1.12/org/bukkit/Material.html) or [Materials 1.13+](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/Material.html))
<br>
**Default:** `BEDROCK`

***