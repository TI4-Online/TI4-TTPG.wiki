"NSID" is the name space string in template metadata used as a locale-independent object name, akin to a GUID.  Each NSID looks like:

> **`type:source/name`**
> * `type`: path identifying the object type, from generic to more specific (e.g. `card.action`).
> * `source`: base or expansion source (e.g. `base`, `pok`, `codex.ordinian`, `homebrew.discordant_stars`).
> * `name`: the specific object (e.g. `direct_hit.2`).

NSIDs are lowercase restricted to `[a-z0-9_]`, using `.` component delimiters.

### Using NSIDs

At runtime fetch the NSID via `GameObject.getTemplateMetadata()`.  When NSID isn't specific enough (e.g. `unit:base/dreadnought` is shared by different player colors) use `GameObject.getOwningPlayerSlot()` to find the associated player.

The `src/lib/object-namespace.js` library provides convenience methods for testing and parsing NSIDs.

### Why?

Using a simple string instead of JSON makes it very efficient to filter objects at runtime using string comparison or prefix check followed by further parsing if necessary.

The vast majority of TI4 objects are scripting inert.  The "Diplomatic Pressure" PoK action card is enforced by players, the only things that need to care about it are the graveyard that moves it to the Action discard pile and game setup packing it away when not playing with the PoK expansion.

The NSID lets the graveyard and setup scripts process those objects without other lookups.  Moreover homebrew can often set the correct NSID to work with existing game scripts without explicitly injecting card metadata.

### What's in a type?

Type names "what" something is, followed by where to find it.  If you don't need to read the whole type to know where to put something the type may be wrong.  For example:

`token.exploration.attachment` is wrong, as `token.exploration` is enough to know where it belongs.
`token.attachment.exploration` is correct.

If an object happens to belong to a faction, place the faction in the type.  If it names the specific faction, place it in the name:

`token.nekro:base/valefar_assimilator_x`
`card.faction_token:base/nekro`

### Examples

* `card.action:base/direct_hit.1`
* `card.planet:pok/mirage`
* `card.exploration.cultural:pok/tomb_of_emphidia`
* `card.objective.public_1:base/diversify_research`
* `card.objective.secret:pok/become_a_martyr`
* `card.agenda:base.only/shard_of_the_throne` (.only is hacky, this card is removed for PoK)
* `card.promissory.winnu:base/acquiescence.omega`

* `tile.strategy:base/leadership`
* `tile.strategy:pok/construction` (:pok version is different from :base)

* `tile.system:base/18`
* `tile.system:pok/71`

* `tile:base/scoreboard`

* `token:base/custodians`
* `token:base/tradegood_commodity_1`
* `token:base/tradegood_commodity_3`
* `token:base/tradegood_commodity_3`
* `bag.token:base/tradegood_commodity_3`
* `bag.token:base/tradegood_commodity_3`

* `token.attachment.exploration:pok/cybernetic_facility`
* `token.attachment.ul/geoform`
* `token.wormhole.exploration:pok/gamma`
* `token.wormhole.creuss/alpha`

* `unit:base/dreadnought`
* `unit:pok/mech`
* `bag.unit:pok/mech`

