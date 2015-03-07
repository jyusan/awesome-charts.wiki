## Leaderboard links
* [List of leaderboards](http://steamcommunity.com/stats/204300/leaderboards/?xml=1): Gives a malformed XML, but contains the unique leaderboard ids per season (PLAYERRANKING__)
* Individual leaderboards: http://steamcommunity.com/stats/204300/leaderboards/483348/?xml=1&start=6260&end=6270 where `483348` is the leaderboard id. `start` and `end` rank filters can be provided, but maximum 5000 entries per call.

## Leaderboard data
The relevant XML structure is `response -> entries`. entries contains the player data, as:
```xml
<entry>
<steamid>76561198067138229</steamid>
<score>125870</score>
<rank>6268</rank>
<ugcid>-1</ugcid>
<details>020000005a020000c8030000640000006e00000008000000190000000d0000000b0000000300000000000000</details>
</entry>
```
The first few elements are self explenatory. The `details` element contains 11 8 byte hexadecimal entries that can be decoded to decimal by reversing the order of the 2 digit numbers in the block, for example: `5a020000 => 0000025a => 602`

| Position | Value  | Example | Example decoded |
| :---------------: |:---------------:| :---------------:|:---------------:|
| 1 | LCT_ENTRY_VERSION | 02000000 | 2 | 
| 2 | LCT_WINS | 5a020000 | 602 |
| 3 | LCT_LOSSES | c8030000 | 968 |
| 4 | LCT_KILLS | 64000000 | 100 | 
| 5 | LCT_DEATHS | 6e000000 | 110 | 
| 6 | LCT_PRESTIGE_LEVEL | 08000000 | 8 | 
| 7 | LCT_FAVORITE_CLASS_INDEX | 19000000 | 25 | 
| 8 | LCT_SEASON_WINS | 0d000000 | 13 | 
| 9 | LCT_SEASON_LOSSES | 0b000000 | 11 | 
| 10 | LCT_PRESTIGE_ICON_CONTRIBUTION_PRIMARY | 03000000 | 3 | 
| 11 | LCT_PRESTIGE_ICON_CONTRIBUTION_SECONDARY | 00000000 | 0 | 

## Credit
Partially based on [this post](http://www.awesomenauts.com/forum/viewtopic.php?p=401938#p401938)