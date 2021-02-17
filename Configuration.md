# config.yml
This file is the main configuration file of Insights v6.
The configfile will be automatically kept up to date, so you don't have to worry about manually updating config entries.

The default configuration:
```yaml
settings:
  update-checker:
    enabled: true
    interval-seconds: 10800
  scans:
    concurrent-threads: -1
    iteration-interval-ticks: 1
    chunks-per-iteration: 4
    info-interval-millis: 50
  chunk-scan-mode: "MODIFICATION"
  notification:
    type: "BOSSBAR"
    bossbar:
      color: "BLUE"
      style: "SEGMENTED_10"
      flags: []
      duration-ticks: 60
    actionbar:
      segments: 50
      progress-sequence: "|"
      done-color: "&a"
      total-color: "&8"
      separator: " "
  spigot:
    entity-tracker-interval-ticks: 10
  apply-piston-limits: true
  disabled-listeners:
    - "BlockFromToEvent"
    - "FluidLevelChangeEvent"
    - "SpongeAbsorbEvent"
    - "LeavesDecayEvent"
```


***

## settings.update-checker.enabled
**Description:** Whether or not the periodically update checker should be enabled.
<br>
**Values:** Boolean
<br>
**Default:** `true`

## settings.update-checker.interval-seconds
**Description:** Configures how many seconds must be in between update checks.
<br>
**Values:** Integer
<br>
**Default:** `10800` (3 hours)


***


## settings.scans.concurrent-threads
**Description:** This setting configures the amount of threads Insights will use for scanning. A value of `-1` means all threads will be used.
<br>
**Values:** Integer
<br>
**Default:** `-1`

## settings.scans.iteration-interval-ticks
**Description:** The interval of a scan task. This configures how frequent iterations will take place.
<br>
**Values:** Integer (ticks)
<br>
**Default:** `1`

## settings.scans.chunks-per-iteration
**Description:** This configures how many chunks Insights should scan each iteration. Although the default value is set to 2, you can likely set this value much higher for faster scans.
<br>
**Values:** Integer
<br>
**Default:** `4`

## settings.scans.info-interval-millis
**Description:** Configures the interval of broadcasting progress to the user (through bossbar/actionbar).
<br>
**Values:** Integer (milliseconds)
<br>
**Default:** `50`


***


## settings.chunk-scan-mode
**Description:** Determines the scanning mode of Insights. The `ALWAYS` option means Insights will always scan chunks around the player. Insights will scan a 1 chunk radius around a player, as the player roams around. <br>**Note:** This operation is very expensive if you have a lot of players (especially players with fly mode). The `MODIFICATION` is better for most servers: this will force Insights to only scan chunks when the player modifies a chunk. <br>**Note 2:** Toggling this option requires you to restart your server!
<br>
**Values:** `ALWAYS`, `MODIFICATION`
<br>
**Default:** `MODIFICATION`


***


## settings.notification.type
**Description:** This setting configures the notification type of Insights when displaying limits, or when displaying progress of a scan.
<br>
**Values:** `BOSSBAR`, `ACTIONBAR`
<br>
**Default:** `BOSSBAR`

## settings.notification.bossbar.color
**Description:** This represents the color of the bossbar. 
<br>
**Values:** `BLUE`, `GREEN`, `PINK`, `PURPLE`, `RED`, `WHITE`, `YELLOW`
<br>
**Default:** `BLUE`

## settings.notification.bossbar.style
**Description:** This represents the style (amount of segments) of the bossbar.
<br>
**Values:** `SOLID`, `SEGMENTED_6`, `SEGMENTED_10`, `SEGMENTED_12`, `SEGMENTED_20`
<br>
**Default:** `SEGMENTED_10`

## settings.notification.bossbar.flags
**Description:** This list allows you to configure any flags you may want to give to the bossbar, while it is being displayed.
<br>
**List Values:** `DARKEN_SKY`, `PLAY_BOSS_MUSIC`, `CREATE_FOG`
<br>
**Default:** `[]`

## settings.notification.bossbar.duration-ticks
**Description:** This is the timeout for the bossbar, ie after how many ticks it will disappear after being shown.
<br>
**Values:** Integer
<br>
**Default:** `60`

## settings.notification.actionbar.segments
**Description:** The amount of segments the progressbar should consist of.
<br>
**Values:** Integer
<br>
**Default:** `50`

## settings.notification.actionbar.progress-sequence
**Description:** This allows you to configure how a single segment looks like.
<br>
**Values:** String
<br>
**Default:** `|`

## settings.notification.actionbar.done-color
**Description:** The color used to indicate "done"
<br>
**Values:** String
<br>
**Default:** `&a`

## settings.notification.actionbar.total-color
**Description:** The color used to indicate "not yet done"
<br>
**Values:** String
<br>
**Default:** `&8`

## settings.notification.actionbar.separator
**Description:** The separator used for separating the progress bar from text.
<br>
**Values:** String
<br>
**Default:** ` `


***


## settings.spigot.entity-tracker-interval-ticks
**Description:** This setting is only used on spigot servers (paper & forks have proper events to detect this). It configures the interval for which insights will check all entities to detect which ones have been removed for unknown reasons from the world.
<br>
**Values:** Integer (ticks)
<br>
**Default:** `10`


***


## settings.apply-piston-limits
**Description:** This setting allows you to toggle whether or not Insights should purposefully cancel piston movements whenever a limit has been reached. Insights **always** cancels the first piston movement, as it needs to scan the chunk/area (asynchronously) first. Pistons will behave normally after the area has been scanned. This process of scanning is fairly quickly (also depending on the setting you chose above for **chunks-per-iteration** if addons are installed). 
<br>
**Values:** Boolean
<br>
**Default:** `true`


***


## settings.disabled-listeners
**Description:** This setting allows you to disable arbitrary cache listeners from Insights, ie to prevent lag on very heavily called events. An example of this is to disable fluids, as these events may be called hundreds of times per second on busy servers.
<br>
**List Values:** `BlockBurnEvent`, `BlockDispenseEvent`, `BlockExplodeEvent`, `BlockFadeEvent`, `BlockFromToEvent`, `FluidLevelChangeEvent`, `BlockGrowEvent`, `BlockIgniteEvent`, `BlockPistonExtendEvent`, `BlockPistonRetractEvent`, `BlockSpreadEvent`, `EntityBlockFormEvent`, `LeavesDecayEvent`, `SpongeAbsorbEvent`, ``
<br>
**Default:** [`BlockFromToEvent`, `FluidLevelChangeEvent`, `SpongeAbsorbEvent`, `LeavesDecayEvent`]


***