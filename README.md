# Bento catalog

The shop picks Bento reads. Edit `catalog.json` on GitHub and every Bento picks it up next time it opens.

- `gameOfTheMonth`: `raGameId` is the RetroAchievements game number (the number in the game's page address). `challenge` is how many achievements to earn for the bonus points.
- `deals`: up to 4 games on sale. `from` and `to` are optional dates (YYYY-MM-DD).
- `shelf`: RetroAchievements game numbers to stock the shelf with first.

A game only shows up for people who have it in their library and have packed it away. Anything missing is filled in from their own packed games.
