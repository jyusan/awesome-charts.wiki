## Leaderboard links
* [List of leaderboards](http://steamcommunity.com/stats/204300/leaderboards/?xml=1): Gives a malformed XML, but contains the unique leaderboard ids per season (PLAYERRANKING__)
* Individual leaderboards: http://steamcommunity.com/stats/204300/leaderboards/483348/?xml=1&start=6260&end=6270 where `483348` is the leaderboard id. `start` and `end` rank filters can be provided, but maximum 5000 entries per call.

## Leaderboard data
The relevant XML structure is `response -> entries`. entries contains the player data, as:
```xml
<entry>
<steamid>76561198054117546</steamid>
<score>125876</score>
<rank>6260</rank>
<ugcid>-1</ugcid>
<details>020000005f020000a50300009e000000740000000300000008000000120000000a0000000000000000000000</details>
</entry>
```
The first few elements are self explenatory. The `details` element contains 11 8 byte hexadecimal entries that can be decoded by reversing the order of the 2 digit numbers in the block, for example: `5f020000 => 0000025f => 607`

| Position | Value  | Example | Example decoded |
| :---------------: |:---------------:| :---------------:|:---------------:|
| 1 | LCT_ENTRY_VERSION | 02000000 | 2 | 
| 2 | centered        |   $12 | $1600 |
| 3 | are neat        |    $1 | $1600 |
| 4 | LCT_ENTRY_VERSION | 02000000 | 2 | 
| 5 | LCT_ENTRY_VERSION | 02000000 | 2 | 
| 6 | LCT_ENTRY_VERSION | 02000000 | 2 | 
| 7 | LCT_ENTRY_VERSION | 02000000 | 2 | 
| 8 | LCT_ENTRY_VERSION | 02000000 | 2 | 
| 9 | LCT_ENTRY_VERSION | 02000000 | 2 | 
| 10 | LCT_ENTRY_VERSION | 02000000 | 2 | 
| 11 | LCT_ENTRY_VERSION | 02000000 | 2 | 

## Credit
Partially based on [this post](http://www.awesomenauts.com/forum/viewtopic.php?p=401938#p401938)