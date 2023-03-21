# Usage

The first step (after selecting a save game and connecting to the database) is to select a franchise. All of the exports are disabled until one is selected. All exports are in CSV format.

## Team Exports

The following team exports are available:
1. Season standings
2. Playoff standings

## Player Exports

The following player exports are available:
### Batting
1. Career season batting
2. Career playoff batting
3. Batting by season
4. Batting by playoff

Important to note that #3 and #4 will ONLY work for current players. If a player retires, the data will not be available (TBD). As such, if you really want to see the data for a player who retires, you should use the breakdown by season exports for the save game BEFORE moving on to the next season.

### Pitching
1. Career season pitching
2. Career playoff pitching
3. Pitching by season
4. Pitching by playoff

#3 and #4 are affected by the same caveat as the batting exports above.

## Understanding the data

### Team Exports

1. Season standings
  - Each row represents a team for a season and is sorted by the season, then number of wins by division, then by the run differential to break ties (as is the case in baseball)
  - This default sorting is enforced by the `index` column, to which you can sort by to go back to the default sort

2. Playoff standings
  - Each row represents a team for a playoff and is sorted by the playoff, then by the number of wins
  - This default sorting is enforced by the `index` column, to which you can sort by to go back to the default sort
  - This might be obvious, but the team with the most wins is the champion
  - Similarly, the team with the second most wins is the runner up (conference champion for their respective conference)

### Player Season/Playoff Exports

1. Career exports
  - For pitching, the default sort is by the number of pitches descending
  - For batting, the default sort is by the number of games batting descending

2. Season exports
  - For all season player exports, the default sort is by the player's ID, then by the season ID
