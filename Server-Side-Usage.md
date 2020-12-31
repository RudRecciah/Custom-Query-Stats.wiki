# Server Side Usage
### Installation
Remove any instances of `%q%`, `%w%`, `%e%`, `%r%`, `%t%`, `%y%`, and `%u%` from your MOTD. Custom Query Stats uses these sets of characters and having them in your MOTD could cause bugs. From there, simply drop the plugin into your plugins folder and run your server. You can leave the config file as is and the plugin will run.
### Sending Data
Custom Query Stats' data is automatically sent inside your MOTD when queried.
### Updating Data
Custom Query Stats' data will update automatically depending on the value of the `interval` config option. By default, it will update every 30 minutes.
### Dealing with data limits
Due to Minecraft's protocol, Custom Query Stats can't send statistics that take up about 33 kilobytes or more. Once you hit this limit, the plugin will stop logging statistics. If you hit this limit, you can deal with it by disabling specific stats to log in the config. If you know Java, you could [theoretically attempt to code in a way to increase that limit](https://github.com/RudRecciah/Custom-Query-Stats/wiki/advanced-workarounds).
### Using the config file
Custom Query Stats' config includes settings for updating MOTDs and logging. Check the following list for more details on specific options.
1. `interval`
   * The time in between each update in ticks.
   * Set to 30 minutes by default.
2. `silent`
   * Toggles logging of MOTD updates
   * Set to enable logging by default
3. `verbose`
   * Toggles verbose logging of MOTD updates
   * The information logged will spam your console every update and may be confusing to the average user, so I'd recommend keeping this disabled unless you're modifying Custom Query Stats or need the information
   * Currently set to disable verbose logging
4. `stats`
   * Holds toggles to log each specific statistic
   * Set to log all statistics by default
   * Each statistic is per player
   * Stats:
      * `ANIMALS_BRED`
         * Logs amount of animals bred
      * `AVIATE_ONE_CM`
         * Logs distance flown by elytra
      * `BEACON_INTERACTION`
         * Logs amount of interactions with a beacon
      * `BELL_RING`
         * Logs amount of times bells have been rung
      * `BOAT_ONE_CM`
         * Logs distance by boat
      * `BREWINGSTAND_INTERACTION`
         * Logs amount of interactions with a brewing stand
      * `CAULDRON_FILLED`
         * Logs amount of times a cauldron has been filled
      * `CAULDRON_USED`
         * Logs amount of times a cauldron has been used
      * `CHEST_OPENED`
         * Logs amount of interactions with a chest
      * `CLIMB_ONE_CM`
         * Logs distance climbed
      * `CRAFTING_TABLE_INTERACTION`
         * Logs amount of interactions with a crafting table
      * `CROUCH_ONE_CM`
         * Logs distance walked while sneaking
      * `DAMAGE_ABSORBED`
         * Logs amount of damage absorbed
      * `DAMAGE_BLOCKED_BY_SHIELD`
         * Logs amount of damage blocked by a shield
      * `DAMAGE_DEALT`
         * Logs amount of damage dealt to other players
      * `DAMAGE_DEALT_ABSORBED`
         * Logs amount of damage dealt to other players that was absorbed by the victim
      * `DAMAGE_DEALT_RESISTED`
         * Logs amount of damage dealt to other players that was resisted by the victim
      * `DAMAGE_RESISTED`
         * Logs amount of damage resisted
      * `DAMAGE_TAKEN`
         * Logs amount of damage taken
      * `DEATHS`
         * Logs amount of deaths
      * `DROP_COUNT`
         * Logs amount of items dropped
      * `ENDERCHEST_OPENED`
         * Logs amount of interactions with an ender chest
      * `FALL_ONE_CM`
         * Logs distance fallen
      * `FISH_CAUGHT`
         * Logs amount of fish caught
      * `FLY_ONE_CM`
         * Logs distance flown (not elytra, actual flying)
      * `FURNACE_INTERACTION`
         * Logs amount of interactions with a furnace
      * `HORSE_ONE_CM`
         * Logs distance on a horse
      * `INTERACT_WITH_ANVIL`
         * Logs amount of interactions with an anvil
      * `INTERACT_WITH_BLAST_FURNACE`
         * Logs amount of interactions with a blast furnace
      * `INTERACT_WITH_CAMPFIRE`
         * Logs amount of interactions with a campfire
      * `INTERACT_WITH_CARTOGRAPHY_TABLE`
         * Logs amount of interactions with a cartography table
      * `INTERACT_WITH_GRINDSTONE`
         * Logs amount of interactions with a grindstone
      * `INTERACT_WITH_LECTERN`
         * Logs amount of interactions with a lectern
      * `INTERACT_WITH_LOOM`
         * Logs amount of interactions with a loom
      * `INTERACT_WITH_SMITHING_TABLE`
         * Logs amount of interactions with a smithing table
      * `INTERACT_WITH_SMOKER`
         * Logs amount of interactions with a smoker
      * `INTERACT_WITH_STONECUTTER`
         * Logs amount of interactions with a stonecutter
      * `ITEM_ENCHANTED`
         * Logs amount of items enchanted
      * `JUMP`
         * Logs amount of jumps
      * `LEAVE_GAME`
         * Logs amount of sessions played
      * `MINECART_ONE_CM`
         * Logs distance in a minecart
      * `MOB_KILLS`
         * Logs amount of mobs killed
      * `OPEN_BARREL`
         * Logs amount of interactions with a barrel
      * `PIG_ONE_CM`
         * Logs distance on a pig
      * `PLAY_ONE_MINUTE`
         * Logs amount of time played (name is misleading: measured in ticks, not minutes)
      * `PLAYER_KILLS`
         * Logs amount of players killed
      * `RAID_TRIGGER`
         * Logs amount of raids triggered
      * `RAID_WIN`
         * Logs amount of raids won
      * `SHULKER_BOX_OPENED`
         * Logs amount of interactions with a shulker box
      * `SLEEP_IN_BED`
         * Logs amount of times slept
      * `SNEAK_TIME`
         * Logs amount of time spent sneaking
      * `SPRINT_ONE_CM`
         * Logs distance sprinted
      * `STRIDER_ONE_CM`
         * Logs distance on a strider
      * `SWIM_ONE_CM`
         * Logs distance swum
      * `TIME_SINCE_DEATH`
         * Logs time since last death
      * `TIME_SINCE_REST`
         * Logs time since last sleep
      * `TRADED_WITH_VILLAGER`
         * Logs amount of times slavery was profitable
      * `WALK_ONE_CM`
         * Logs distance walked