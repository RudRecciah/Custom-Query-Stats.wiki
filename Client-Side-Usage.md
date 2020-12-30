# Client Side Usage
### Receiving data
Query your server to receive data. If you don't have a way to do this already, I'd recommend using [this API](https://api.mcsrvstat.us/).
### Collecting Data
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
### Parsing Data
### JS Example:
```js
//add example here
```