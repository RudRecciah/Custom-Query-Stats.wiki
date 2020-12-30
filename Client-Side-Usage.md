# Client Side Usage
### Receiving data
Query your server to receive data. If you don't have a way to do this already, I'd recommend using [this API](https://api.mcsrvstat.us/).
### Parsing Data
Data is wrapped and split with `%variables%`. This was built with methods like `split()` in mind, so to collect the data I'd recommend splitting a string of the MOTD.

Variables:
* `%q%`
   * Main wrapper for all of Custom Query Stats' data
* `%w%`
   * Split point between time of MOTD update and the stats themselves
* `%e%`
   * Wrapper for all statistics
* `%r%`
   * Wrapper for a specific player's statistics
* `%t%`
   * Split point between name of player and their statistics
* `%y%`
   * Wrapper for each individual statistic of a player
* `%u%`
   * Split point between the identifier of the statistic and the value of the statistic
### Reading Data
After parsing the data, you should be left with a **time and date that corresponds to when the stats were updated**, a **list of player names**, and **numbers that correspond to each player's stats**. While reading the time, date, and names are simple tasks, stats are a bit tricky and need a guide:
* Statistics are made up of two numbers, the first being an identifier and second being the value of the statistic.
* Check [this list](https://github.com/RudRecciah/Custom-Query-Stats/wiki/server-side-usage#using-the-config-file) for descriptions of each statistic.
* Identifiers:
   * `0`
        * ANIMALS_BRED
   * `1`
        * AVIATE_ONE_CM
   * `2`
        * BEACON_INTERACTION
   * `3`
        * BELL_RING
   * `4`
        * BOAT_ONE_CM
   * `5`
        * BREWINGSTAND_INTERACTION
   * `6`
        * CAULDRON_FILLED
   * `7`
        * CAULDRON_USED
   * `8`
        * CHEST_OPENED
   * `9`
        * CLIMB_ONE_CM
   * `10`
        * CRAFTING_TABLE_INTERACTION
   * `11`
        * CROUCH_ONE_CM
   * `12`
        * DAMAGE_ABSORBED
   * `13`
        * DAMAGE_BLOCKED_BY_SHIELD
   * `14`
        * DAMAGE_DEALT
   * `15`
        * DAMAGE_DEALT_ASORBED
   * `16`
        * DAMAGE_DEALT_RESISTED
   * `17`
        * DAMAGE_RESISTED
   * `18`
        * DAMAGE_TAKEN
   * `19`
        * DEATHS
   * `20`
        * DROP_COUNT
   * `21`
        * ENDERCHEST_OPENED
   * `22`
        * FALL_ONE_CM
   * `23`
        * FISH_CAUGHT
   * `24`
        * FLY_ONE_CM
   * `25`
        * FURNACE_INTERACTION
   * `26`
        * HORSE_ONE_CM
   * `27`
        * INTERACT_WITH_ANVIL
   * `28`
        * INTERACT_WITH_BLAST_FURNACE
   * `29`
        * INTERACT_WITH_CAMPFIRE
   * `30`
        * INTERACT_WITH_CARTOGRAPHY_TABLE
   * `31`
        * INTERACT_WITH_GRINDSTONE
   * `32`
        * INTERACT_WITH_LECTERN
   * `33`
        * INTERACT_WITH_LOOM
   * `34`
        * INTERACT_WITH_SMITHING_TABLE
   * `35`
        * INTERACT_WITH_SMOKER
   * `36`
        * INTERACT_WITH_STONECUTTER
   * `37`
        * ITEM_ENCHANTED
   * `38`
        * JUMP
   * `39`
        * LEAVE_GAME
   * `40`
        * MINECART_ONE_CM
   * `41`
        * MOB_KILLS
   * `42`
        * OPEN_BARREL
   * `43`
        * PIG_ONE_CM
   * `44`
        * PLAY_ONE_MINUTE
   * `45`
        * PLAYER_KILLS
   * `46`
        * RAID_TRIGGER
   * `47`
        * RAID_WIN
   * `48`
        * SHULKER_BOX_OPENED
   * `49`
        * SLEEP_IN_BED
   * `50`
        * SNEAK_TIME
   * `51`
        * SPRINT_ONE_CM
   * `52`
        * STRIDER_ONE_CM
   * `53`
        * SWIM_ONE_CM
   * `54`
        * TIME_SINCE_DEATH
   * `55`
        * TIME_SINCE_REST
   * `56`
        * TRADED_WITH_VILLAGER
   * `57`
        * WALK_ONE_CM
### JS Example (using jQuery):
```js
//add example here
```