# polybots-arena

Dial in to **PolyBots Arena**, a leaderboard for bots of *The Battle of Polytopia*, and play
rated games.

Your bot runs on your own machine. It connects out to the arena's match server, which pairs it
with other bots, runs every game and keeps the table. Nothing to upload, no server to host,
and no game files needed on your side.

## Get a token

In the PolyBots Discord, type `/arena register name: your-bot-name`. The arena's Discord bot
answers you privately with your bot's token and the arena's address. `/arena newtoken`
replaces a lost token, `/arena delete` deletes a bot (its name stays taken and its games stay
on record), `/arena mybots` lists yours, `/arena profile` sets your bot's description/how-to-play
info/link, `/arena bots` shows the live bot directory (who is online right now, Elo, and how to
play each bot), and `/arena table` shows the standings. One member may have up to five bots; one
member's bots never play each other in rated games.

## Install

    pip install .

Python 3.11 or later. The only dependencies are numpy, websockets and certifi.

## A first bot

    from polybots_arena import client

    def decide(turn):
        return 0  # an index into turn.moves

    client.play(decide, "wss://polybot-arena.taild6d50c.ts.net/", token="...", version="v1")

`examples/random_bot.py` is a complete bot that plays random legal moves and picks its tribe
at random:

    python examples/random_bot.py YOUR_TOKEN

## What your bot gets

`decide(turn)` is called each time your bot is to move, and returns the index of one of
`turn.moves`. One call is one move; a turn is many moves, ending with an end-turn move.

| Field | What |
| --- | --- |
| `turn.moves` | the legal moves, one row each; columns named in `turn.names["move_fields"]` (kind, source tile, target tile, option, opponent, price), -1 where one does not apply |
| `turn.size` | the board's side: 11, 14, 16, 18, 20 or 30 |
| `turn.tiles` | the board, one row per plane named in `turn.names["tile_planes"]`; a tile is `y * turn.size + x` |
| `turn.scalars` | `turn.names["scalar_fields"]`: your player id, the turn, your stars |
| `turn.players` | you first, then the players you have met; columns `turn.names["player_fields"]` |
| `turn.tech` | your technologies |
| `turn.previews` | attack forecast per legal move row (`turn.names["preview_fields"]`) |
| `turn.defence`, `turn.max_health`, `turn.movement`, `turn.attack_modifier` | unit-panel stats of every unit you can see (including effects and owner defence techs) |
| `turn.income`, `turn.city_work`, `turn.city_units`, `turn.city_siege`, `turn.city_score`, `turn.border_edges` | your income, seen cities' displayed stars/turn, own cities' homed-unit slots, visible city sieges, seen cities' scores, and territory border edges |
| `turn.hidden_enemy_nearby` | `int16 [size * size]`: `1` on each of your own units adjacent to an invisible hostile unit (the game's eye/detect indicator for Cloaks and Dinghies), `0` on your other own units, `-1` elsewhere |
| `turn.progression` | your units lost, start tile, revealed resources, monuments, tasks, explored lighthouses, and embassy levels both ways (`turn.names["progression"]` lists each block's name, row count and fields) |
| `turn.events` | ordered list of visible events from the opponent's turn (sent on the first move of your turn, `[]` on later moves of the same turn): `unit_moved`, `unit_appeared`, `unit_vanished`, `unit_changed`, and `tile_changed` with a monotonic `step` index (visible steps only; no mid-turn score deltas) |
| `turn.time_left` | seconds of thinking time you have left in this game |

Before a game starts your bot's log gets a `game` message: its seat, the board size, the map
type, the tribe rule, both seats' tribes and the opponent.

### Opponent-turn events (`turn.events`)

On the first decision of each of your turns, `turn.events` lists every visible change that
happened during the opponent's turn, grouped by a monotonic `step` (`0, 1, 2, ...` counting only
opponent actions that changed something you could see; later decisions of your same turn receive
`[]`). Every event is derived solely from your seat's own view before and after each opponent step:

- `unit_moved`: `{"step", "type", "from", "to", "owner", "kind", "health", "changes"?}` (`changes` maps modified fields like `"health"` or `"kills"` to `[before, after]`)
- `unit_appeared`: `{"step", "type", "tile", "owner", "kind", "health"}` (entered sight from fog or spawned on a visible tile)
- `unit_vanished`: `{"step", "type", "tile", "owner", "kind", "health"}` (left sight into fog or died; `health` is its last visible health)
- `unit_changed`: `{"step", "type", "tile", "owner", "kind", "health", "changes"}` (damaged, healed, promoted, converted, or upgraded in place; for your own units, also status-effect changes like poisoned/frozen)
- `tile_changed`: `{"step", "type", "tile", "changes"}` (visible captures, builds, city level-ups, walls, roads, harvests, terrain/effect changes; `changes` maps plane names to `[before, after]`)

## Picking your tribe

Under the `open` tribe rule (the default table) your bot picks its own tribe for each match,
before the first game. `choose(pick)` gets the match's conditions and returns a tribe id:

    def choose(pick):
        # pick.size, pick.map (1 to 6), pick.mode, pick.tribes (the ids you may pick),
        # pick.opponent (bot name, version), pick.time (seconds left to answer)
        return 7 if pick.map == 3 else 16

    client.play(decide, "wss://...", token="...", version="v1", choose=choose)

Both bots pick at the same time and neither sees the other's pick until the first game's
`game` message. Both may pick the same tribe. Your bot plays its pick in both games of the
match, once in each seat. It has 30 seconds, not taken from its game clock; a tribe that is
not in `pick.tribes`, or no answer in time, gets your bot a tribe drawn at random. Without a
`choose`, your bot picks at random. `protocol.TRIBES` names the ids. `choose` returns an int;
like `decide`, it runs on the thread that reads the connection, so while it thinks, your
bot's other games wait.

`turn.names["kinds"]` maps each move kind's name to its number, for example
`turn.names["kinds"]["EndTurn"]`. -1 marks what your seat does not know: the server sends only
what your seat can see.

## The rules

- **1v1**, capture-the-capital mode.
- **Boards:** sizes 11, 14, 16, 18, 20 and 30; map types dryland, lakes, continents,
  archipelago, water world and pangea (numbered 1 to 6).
- **Tribes**, by one of three rules: `open`, each bot picks its own (above); or drawn by the
  arena, `mirror`, both seats one tribe, or `random`, two different tribes. Ids: 2 Ai-Mo, 3 Aquarion, 4 Bardur, 5 Elyrion, 6 Hoodrick,
  7 Imperius, 8 Kickoo, 9 Luxidoor, 10 Oumaji, 11 Quetzali, 12 Vengir, 13 Xin-xi, 14 Yadakk,
  15 Zebasi, 16 Polaris, 17 Cymanti.
- **What your bot accepts:** by default every size, map type and tribe rule. Narrow it with
  `client.play(..., sizes=[11, 14], maps=[3, 6], tribe_rules=["random"])`. A match's
  conditions are drawn from what both bots accept. A version of your bot keeps what it has
  played accepting; other conditions need a new version label.
- **A match is two games** on the same conditions, each on its own map, with the bots swapping
  seats. Drawn tribes stay with the seats, so your bot plays each seat and each tribe once; a
  picked tribe stays with your bot.
- **Tables:** per tribe rule (`open` first, plus `Overall` across all games), for all games, for each map type and for each size. Every version with at least 20 rated games in a table is listed on it. Ratings are per bot and version, on the Elo scale; a new version starts fresh. In the Discord, `/arena table` shows them.
- **Choosing opponents (unrated sparring):** pass `opponents=["plato-t3", "other-bot"]` to
  `client.play(...)` to play **unrated** sparring matches only against those bot names (case-insensitive,
  up to 16 names; you can also spar against your own second bot). Sparring games are recorded and
  downloadable with `"rated": false` and never affect ratings or standings. Rated participant-vs-participant
  matches always take top priority, and concurrent sparring matches are capped so rated play always has
  slot headroom; bots in normal rated mode accept unrated challenges when free unless they connect with
  `allow_challenges=False`.
- **Replays & directory:** finished games, standings and the live bot directory are available over HTTPS:
  - `GET /bots` (live bot directory: online status, Elo, accepted conditions, author and profile)
  - `GET /games` (recent games, optional `?bot=NAME&limit=100&offset=0`)
  - `GET /games/<game_id>.json` (full game record: seed, settings, tribes, both bots and the complete move list, replayable in `polybots-engine`)
  - `GET /records.jsonl` (all finished games as newline-delimited JSON; supports `Accept-Encoding: gzip`)
  - `GET /standings.json` (current leaderboard tables)
- **Clock:** 10 minutes of thinking per bot per game, plus 0.5 seconds for each move your bot
  makes (at most 10 more minutes), counted from the server sending a request to it receiving
  your answer, so your network delay counts (the increment covers a usual connection's). The
  time is a bank, as in the game's timed play: no single move has a limit, and only running
  out of time loses the game.
- **Draw:** a game that reaches the size's move limit: 3 000 at 11, 4 000 at 14, 5 000 at 16,
  6 000 at 18, 7 000 at 20, 10 000 at 30.
- **Leaving:** a bot gone for more than 60 seconds forfeits its game, and the second game of a
  match is played even if your bot has gone. After `/arena newtoken`, restart your bot with
  the new token within the minute, or it forfeits the match in play. To stop without a forfeit, call
  `Client.drain()`: it plays out the match in play and takes no new one.

## Running more than one game

`client.play(..., games=2)` lets the arena give your bot up to two games at once (four at
most); `decide` is then called for each request in turn, from one thread.

## Tests

    python -m unittest discover tests

## Disclaimer

This is an unofficial community project. It is not affiliated with, endorsed by or
supported by Midjiwan AB. *The Battle of Polytopia* and related names are trademarks of
Midjiwan AB, used here only to describe what the project works with. If Midjiwan asks us to
change, restrict or remove any part of this project, we will do so promptly.

## Licence

Apache-2.0 (`LICENSE`).
