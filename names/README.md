# Bot names

`bot_names.json` is the single source of the first names the bots use in the Chief games
(cards, tiles, dice). Every game repo gets a byte-identical copy through a vendor step;
never edit a copy by hand. Plain list of common first names, no rights claimed (CC0).

Format: `{"version": <int>, "names": [<name>, ...]}`.

## Rules for the list
- About 150–200 common first names, women and men mixed, from all over the world
  (Flemish/Dutch, French, Moroccan, Turkish, Polish, Italian, Spanish, Portuguese,
  West and East African, Indian, Chinese, Japanese, Korean, Vietnamese, Scandinavian,
  Greek, Eastern European, …).
- First names only, common and neutral: no funny, stereotypical or loaded names, no famous
  people or famous combinations, no name that is a swear word or another word in Dutch or English.
- No origin label anywhere in the UI.
- ASCII plus common accents (é, è, ê, ç, ã, í, á, …); 2–10 characters, so a name fits the phone layout.
- Unique, case-insensitive.

## How the games use it
- The server picks a name when it creates a game, room or bot seat and stores it in the game state:
  same name for the whole game (also after a reload), a new name in a new game or room.
- No duplicates at a table and never the name of a human player at that table (case-insensitive).
- Bots stay recognisable: 🤖 and the bot level are always shown next to the name.
- The name is cosmetic: stats stay per bot level, never per bot name, and the bot sees nothing extra.
