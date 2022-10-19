This wiki discusses the player experience differences between the TTPG and TTS TI4 mods.

### The TI4-TTPG mod is designed to be comfortable for players coming from TI4-TTS, many aspects are very similar:

* Initial game setup.
* Player areas.
* Purple graveyards boxes.
* Base and exploration decks groups.
* Faction unpacking.
* "Well known" keys such as (R) to swap/split/combine plastic/1x/3x tokens all work, as well as numpad keys for spawning objects and warping your camera to particular game spots.
* "Place tradegoods and set turns" button to start a round.
* "Deal action cards, command tokens" + "return strategy cards and end status phase" buttons to end one.
* Combat roller counts units and unit modifiers, rolls dice.
* Oversize combat arena to act as a second version of the active system for large combats.
* Map "faction borders" to highlight which players control which systems.
* Milty draft, bag draft, hundreds of premade maps.
* Build area to calculate build cost and spend.
* Customizable player colors.
* Quick roller for simple die rolls.
* Right click to report cards remaining in a deck.
* Right click (some) heroes for complex actions.
* Right click agenda cards to place top or bottom.
* System options to activate, explore, diplomacy, etc.

Same tools, different place: the TTPG mod centralizes tools into a shared game UI (Absol has named "Savant") rather than scattered over the table and inside tools bags.

### TI4-TTS features not (yet) in TTPG:

* On-screen UI.  This includes the turn order in the upper right, the "end turn" button at the top of the screen, and strategy card popups.
* Franken draft.
* Manual combat roller (set the unit counts yourself).

TTPG offers partial screen UI now, but not yet suitable for our needs.  We expect to migrate to screen UI when ready.  In the interim, we've placed turn order on the side of the table (flat on the table surface, not top-right of screen) as well as short reminder of the current turn in front of each player desk.

Likewise strategy card popups currently appear over each player area.

### TI4-TTPG features not in TTS:

* Codex 3 as a setup time option.
* Unit, command token bags show remaining count.
* Faction re-packing, click to put everything back and choose a different one.
* Gravity rifts can roll for all ships in the system, drawing a colored ring showing survivors.
* Whispers play a beep only to the receiving player (instead of the screen flash).
* Tech strategy card popup shows all tech (including faction tech) with fulfilled requirements, clicking a tech draws it into your hand.
* Agenda phase UI showing vote counts, riders, and directing whens and afters.
* Scoring a secret or objective moves the player's token on the scoreboard.
* Bunker draft (variation on Milty draft).
* Fog of war support where players can only see units in adjacent systems.
* Whisper stats showing who whispered who over the last 10 minutes.
* Every generic container (token boxes, command/control token bags, unit bags) is a graveyard.  Throwing a command token in your destroyer bag will return it to the correct place.
* Right click planet and exploration cards for option to fetch to your planet board.
* Fewer cards require "active/idle" toggle because combat rolls know more about the situation.

Mentak:
* Combat roller adds an "ambush" button when appropriate.

Naalu:
* M'aban Ω (commander) right click option to report agenda top/bottom or all neighbors' promissory notes.

Naaz-Rhoka:
* Exploring with a mech deals two cards, with a button to select which to use.

Yssaril:
* Mageon Implants right click to tell the player with the card your action cards.
* So Aya (commander) right click to tell the player with the card your cards of the given type.

Homebrew:
* Generic strategy card and per-type (e.g. Agenda) cards work with graveyards, etc, homebrew only need set the card image.

Graphics:
* Ship models have baked in shadows.
* System tiles are much higher quality images, color matched to TTS versions.

Behind the scenes technical goodness:
* Hundreds of technical tests to help validate changes don't break anything.
* Optional error reporting sends report if a script fails in game.
* Simple translation framework to build in multiple languages (not yet used).

For Streamers:
* Overlay data updates in 5 seconds intervals instead of 45.
* Integration into Twitch overlay and custom modules support.

### Known TTPG bugs:

TTPG has been extremely responsive, fixing bugs usually within a single release cycle.  Known bugs at the time of this writing:

* Alt-zoom on a card sometimes drops, pressing alt again restores the zoom (have not been able to reproduce reliably).

Not a bug per-se, but the default TTPG graphics settings are cranked to 11 and may not be suitable especially for laptops.  See the "getting started" wiki here for recommended graphics settings.