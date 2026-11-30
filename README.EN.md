Русский: [README.md](README.md)

# gwd_companion_extended — "Extended companions"

A GlobalWar addon: extended companions — selling the loot and other improvements of the companions. For now the addon
has the loot sale: a hired companion who searched the bodies and picked up loot runs, when the player asks, to a trader
of his (or an allied) faction and sells what he found. The money is shared between the fighters of the squad and the
player. Plan and decisions of the developer — `plans/addon_companion_extended/plan.md` (folder `plans` of the workspace).

Until 2026-11-14 the addon was called `gwd_companion_trade` ("Companion trade"); the ids of its dialogs, strings and
options began with `gwd_ct_` then, now with `gwd_ce_`.

No file of the base is replaced and no Lua of the base is changed: the logic section is a DLTX patch of
`scripts\beh_companion.ltx`, the dialogs are an own XML and a patch of the info portion `global_dialogs`, the rest are
`addons.*` registrations (options, scheme) and events of the bus.

## Companion tiles in the command menu

The quick command menu (middle mouse button) shows a row of tiles along the top of the screen: one per living fighter
of every companion squad. A tile sits on the same plate as the command buttons: a picture of the fighter above and a
health bar under it. The picture is a render of the current model visual of the fighter (`tiles_show_visual` in
`configs\gwd_companion_extended\settings.ltx`; until the model is rendered, on R1 and for offline fighters - the
portrait; `tiles_show_visual = false` - always the portrait). The health is refreshed while the menu is open; dead
fighters and those who left the squad are not shown. Tiles are informational only - they are not clickable and do not
interfere with the buttons of the menu. They appear and disappear with it.

Hint: the cursor over a tile shows a window with the fighter's data next to it - name, health in %, faction, rank, how
many items he collected (the loot ledger of the addon; sold items are written off) and how many medkits he has (healing
items of the `medkits` list in `ai_tweaks\xr_eat_medkit.ltx` of the base - what NPCs heal with) and hydrocodone. For
an offline fighter (far from the player) the medkit and hydrocodone counts are unknown. The data is refreshed while the
cursor is over the tile.

Layout: the tiles are always full size, in two blocks of 6 columns x 3 rows centered on the screen - between the
columns of the addon buttons and off the command buttons. The first 18 are in the top block at the top edge of the
screen (left to right, top to bottom), the next 18 in the bottom block at the bottom edge (the first row of the bottom
block at the very edge, the next ones above it). A row that is not full is centered. The order: the wounded first (by
the share of health, equal health - the order of the companion list); it is set when the menu opens, while the menu
is open the tiles do not move - only the health bars change. Over 36 fighters - the rest (the healthiest) are not
shown.

Model framing: waist up with the head by default (`tiles_preview_fit = 0.6`; `1` - the whole model). The engine places
the camera by the skeleton bones (the top above the head bone, the bottom at the feet): every fighter stands the same
in the frame, a backpack or a weapon does not shift it. The frame has the proportions of the tile picture on the
screen - the model is not stretched on 4:3 or on a wide screen. `tiles_preview_pan_y` and `tiles_preview_distance` are small adjustments in
meters (`0` by default). The fit mode needs an engine with `level.ui_preview_fit`; an older engine shows a square
picture, undistorted.

### Tuning on the fly: the "Companion previews" tool

Editor F10 → menu "Addons" → "Extended companions" → "Companion previews" (present when the game build has the ImGui
tools of the addons; without them the addon works as before). The window has all the picture settings of the tiles:
model or portrait, texture size, part of the model in the frame, camera yaw and pitch, vertical frame shift and distance
adjustment (each field has a tooltip, with the value from `settings.ltx`). A change redraws the tiles of the open
command menu at once (a slider applies when released); your own values are marked with "*". The "Open the command
menu" button opens the menu as the middle mouse button does; F10 makes the window transparent, and the menu with the
tiles is fully visible.

- **"Save"** writes your values into the appdata folder of the game (`addons.user_data`, the file `tiles_preview.ltx` in
  `<game folder>\appdata\addons\gwd_companion_extended\`). They are shared by all the saves and applied on
  every game start, over `settings.ltx`. Without "Save" the changes live until a save is loaded or the game is closed.
- **"Reset to settings.ltx"** removes all your values and deletes the file.
- **"Copy as ltx"** puts the `key = value` lines of all the tile settings to the clipboard (the line "Copied to the
  clipboard") and shows them in a field, to paste into the `[gwd_ce_settings]` section of `settings.ltx` as the new
  defaults. On a build of the game without the clipboard in ImGui tools the lines are only in the field - select them,
  Ctrl+C.

Each new value is a new picture in the preview cache of the engine until the game is closed (on DX11 - a file in
`appdata\cached_dyn_textures` too), so the intermediate values of a dragged slider are not rendered.

## Self-healing with hydrocodone

The base gives an NPC a medkit only when his health is below its threshold (`medkit_health` in
`ai_tweaks\xr_eat_medkit.ltx`, 60%). A companion also heals himself with hydrocodone: health below `painkiller_hp` (75%)
and hydrocodone in the inventory - after 1.5-3 s he takes one dose (+`painkiller_heal`, 15% health), the next one not
earlier than `painkiller_cooldown_sec` (60 s) later. Base medkits come first: below the base threshold with a medkit at
hand, hydrocodone is not used. `painkiller_hp = 0` turns hydrocodone self-healing off. Settings are in `settings.ltx`.

## Selling the loot: how to play

1. Hire a companion and let him loot bodies and/or pick up items (the command menu of the companion).
2. The loot is counted for each fighter of the squad separately: everything that came into his inventory after he was
   hired — looting bodies, picking up items (whoever does it: the Lua of the base, the native evaluators of the plugin
   gw_npc or the engine). Not counted: items in the first 10 seconds after the fighter comes online (his inventory at
   spawn) and items the player gives in the exchange or trade window. When enough has piled up, ask any fighter of the
   squad: "Can you go and sell the stuff you found?". All your companions have the dialog — hired and bought squads
   (except quest companions), and with nothing counted it answers "nothing to sell".
3. Answers:
   - nothing to sell / too little (the loot of the whole squad the trader would buy is 4 items or fewer) — he won't go;
   - wounded (health of a fighter below 50%), a fight is on, an emission is on or closer than 30 game minutes — not now;
   - refused recently (60 game minutes) or has just come back from an errand (30 minutes) — not now;
   - a trader in this area — "What's my cut?" → "As agreed - 30%" → he goes;
   - no trader here, one in the next area — he goes if the way is clear; with enemies on the way he refuses (or agrees by
     a roll), and you can talk him into it by raising his cut to 45% (one try per talk, at most 60%). With many enemies
     he can't be talked into it;
   - no base of the own or an allied faction in the next areas either — he won't go.
4. The errand is given to the whole squad. The leader runs to the trader and stands facing him for 3 game minutes, the
   fighters nearby. Every fighter, the leader by the same rules, sells:
   - all the firearms, suits and helmets from his backpack (even if picking one up was not counted);
   - medicine only above a reserve: of every section (medkits, bandages, antirad…) the fighter keeps 6 for himself
     (`medicine_keep`) and sells the rest; medicine is the base category `medical`;
   - the rest of what he found — ammo, food, small things — by the count.

   The things the player gave the fighter in the exchange are sold like any other. Not sold: the gear of the fighter —
   the weapon in his hands and everything in the slots (pistol and main gun, knife, grenades, binoculars, the suit and
   helmet he wears; a gun he picked up and equipped is "his" too), items marked "Don't sell" (a line of the context menu
   of the inventory), a knife and grenades from the backpack unless counted, quest items. An item of the sold set the
   trader does not take for wear (condition below his threshold, usually 30%) is thrown away by the fighter — it is gone,
   the message does not mention it (the log says `discarded`); an item that is not in the buy list of the trader stays
   with the fighter. A started portion item (some stimulants, vodka, rations, repair kits) is not wear: the trader does
   not take it, but the fighter does not throw it away, it stays with him (the log says `portions`); of the medicine the
   fullest items are sold, started ones stay in the reserve. The sold items are gone.
5. Money: every fighter gets 30% of what he sold (into his wallet — it stays on his body), the player the rest, at once.
   The leader sends one PDA message: how many items, for how much and how much the player got; if something was not
   sold because of a mark or the fighters kept medicine, it adds "I didn't sell what you marked "Don't sell": N" and
   "We kept some medicine for ourselves: N". Then the squad catches up
   with the player (during the errand it is not teleported after the player).
   A squad of an allied faction (an ally of yours, not your faction itself) sells with the markup
   `allied_sell_markup` (10%): the price of every item ×1.10; the message adds "Allies get a better deal - a 10%
   markup: +N RU.", the log says `is allied`.
6. The next area: the squad runs to the exit of the level; once out of sight (farther than 60 m), at the level changer
   (closer than 20 m — `exit_reach_dist`, even if the player sees it: the leader stops at the changer so the engine does
   not take him to the other level alone) or after 3 minutes, the
   sale and the message happen at once, the squad is moved to the base of the next area and is "on the way" for the game
   time a walk would take (at least 20 minutes). Then it returns to the player; if the player is more than one area away
   from the base, it waits there (a mark on the PDA map) and goes to the player by itself when he is near.
7. If the player leaves the area while the squad is at the trader, the sale happens at that moment and the squad waits
   at the base.
8. "So, did you sell it?" — with a companion on an errand: "Drop it, come with me" cancels the errand, the items stay
   with the fighters.
9. "Let's swap some stuff." — with the same companions who can sell (not on an errand): an exchange window opens where
   items move both ways, including the companion's own things from his backpack. His gear (the weapon in hands and in
   the slots, the suit and helmet he wears) is not given away: he fights with it, and a fighter stripped in the middle of
   a fight is useless; give him a better gun — he takes it into the slot himself, and the old one goes to the backpack.
   The usual "Exchange" of the base works as before (the companion shows only what the player gave him). Quest and
   non-tradable items of the companion (`quest_item`, `gw_task_item`, `can_trade = false`) are not shown. The companion
   later sells what was moved by the common rules. A found item you take from the companion (here or in the base
   "Exchange") leaves his ledger of found items (one item; a pack of ammo is one item too), so he does not sell an item
   of his own of the same section in its place.
   With the engine of the companion equipment the window shows his gear in the slots and lets you change it — see
   "Companion equipment" below.
10. The mark "Don't sell": the companion does not sell such an item and may use it; marked medicine is not part of the
    surplus. It is set and cleared by the line "Don't sell" / "Allow selling" of the item context menu (right click;
    `gwd_companion_extended_menu.script`, the base API `addons.register_item_menu`). The line is there only in the exchange
    window with a companion (window mode 4 — the base "Exchange" and "Let's swap some stuff"), on the items of both
    sides: on the companion's items — so that he does not sell them, on your own — to mark an item before giving it (the
    mark stays with the item and moves with it). In your own inventory, at a trader, a body or a box there is no such
    line; with the option "Companion sells the loot" off neither. The item menu works only on an engine with the change
    P45 (xrGame has to be rebuilt); on an older build there is no line, the rest of the addon works. The storage is
    `gwd_companion_extended_common.is_kept(id)`, `set_kept(id, flag)`, `toggle_kept(id)`; the marks are in the save and are
    dropped when the item is removed. When the squad goes offline (a level change together with the player, far from
    the player) the base packs the inventories of the fighters and creates the items anew when it comes online: the
    marks move to the items of the same sections of the same fighter.

There is no real risk on the way: refusing because of enemies is only a convention of the dialog. A companion waiting at
a base is not removed by the population limits of the base (companions are not on the board of the smart).

A trader in the next area is any base of an allied (or the own) faction on the nearest level (the owner is known); the
trader squad there is not checked: the companion "came, sold, came back", the sale is computed before he goes offline,
by the trade file of the faction of the owner. Offline the trader may be missing: the entry of a packed trader
(1 fighter) dies first in the offline combat, and a new one appears only when the level is online again. In the own area
a live trader squad is needed — the commander walks up to him. Of several
bases of the level (in the own area too) the companion picks the safest — with the lower threat of the way; threats
differing by at most `threat_tie` (0.05) are equal — then the nearer by the length of the way. The threat is evaluated
for at most `max_route_candidates` (6) nearest bases. The way is a polyline over the levels, on every level in its own meters: the companion →
the level changer to the next level → … → the changer back on the level of the base → the base (changers are the
`level_changer` objects, the server is scanned once per session). Enemies on the way are the squads of the levels of the
way and the packed garrisons of their smarts, hostile to the faction of the player at the moment of the talk (mutants —
with `count_mutants` and the mutant spawn on), closer than `corridor_m` (150 m) to the leg of their level: behind the
start of the leg and beyond its end (beyond the base) they are not counted, service squads (trader, mechanic…) neither.
A fighter closer than `corridor_core_m` (75 m) counts fully, farther — with a weight falling to zero at `corridor_m`. The
threat is the weighted number of fighters / `threat_norm` (12). No changer back on the level of the base — the enemies
within `corridor_m` around the base are counted. The time "on the way" is the length of this way / `offline_speed`. A limitation: with several changers between two
levels (Cordon ↔ Garbage) the exit and the entry are taken separately — the nearest to the start of the leg and to its
target — and the way may "jump" from one changer to another.

While the squad is on an errand (going to sell, trading, on the way, waiting at the base), the general orders to the
companions "wait" / "follow me" / "go to the point" — keys, quick menu, PDA, dialog — do not affect its fighters; the
leader writes in the PDA "We're busy with the sale - that order isn't for us." (at most once in 5 seconds); the other
companions obey. The interception is `addons.hook` on `axr_companions.set_companion_to_wait_state` /
`set_companion_to_follow_state` and `axr_fight_from_cover.set_fight_from_point`, the Lua of the base is not changed.

Likewise, during the errand the fighters of the squad do not loot bodies and do not pick up items: the flags are taken
off at the start, a body a fighter has already chosen to loot is freed at once (`xr_corpse_detection.release_corpse_booking`
of the base), and while the squad is online the flags are kept off (if someone else gives them back, they are taken off
again, the log says `got looting back during the errand`). The "loot bodies" / "pick up items" toggles — key, quick
menu, PDA — do not reach the fighters of a squad on an errand, with the same message (hooks on
`axr_companions.switch_companion_loot_corpses` / `switch_companion_gather_items` / `set_companion_squad_loot_mode` /
`set_companion_squad_gather_mode`). After the errand the flags are back as they were before it.

The base of the errand is taken (its owner is neither the faction of the player nor an allied one, or there is no
owner) — the errand is cancelled with a message in any phase: before the sale the items stay with the fighters; after
the sale (the squad is on the way to the base of the next area or waiting there) the squad leaves it and goes on as a
usual companion. Checked every `trader_check_sec` (10 s). If the leader cannot reach the trader (no path), after
`stuck_sec` (30) seconds without progress he trades from where he stands; a fight or a talk restarts the count.

## Companion equipment

Needs the engine with the companion equipment (`plans/addon_companion_extended/npc_equipment.md`); on an old engine the
phrase "Let's swap some stuff." opens the exchange as before.

- **The window.** "Let's swap some stuff." opens the exchange where the slots and the belt in the middle are **the
  companion's items**: his weapons, knife, grenades, binoculars, bolt, detector, PDA, armor, helmet, backpack, artefacts
  and armor plates on the belt. On the left — his backpack (without what he wears), on the right — the player's. Drag an
  item into a slot / onto the belt of the companion from any backpack; what the slot held goes to his backpack. To take
  off — double click (to his backpack) or drag to the right (to the player). The companion refuses what he cannot carry.
- **Who.** The fighters of the companion squads, except task companions and hostages (as the dialogs of the addon). The
  addon gives them the engine flag `set_equipment_editable` when they come online (before the engine places their
  items, so the armor and the belt survive a save) and before the window; a dismissed companion loses the flag (the belt
  goes to the backpack).
- **Armor and helmet** protect the companion as they protect the player (the engine). The model of the companion
  becomes the model of the armor (the key `npc_visual` of the armor section); without the armor — his own model (the
  addon keeps it in its save). The model survives a save and going offline; if the base puts its own model on the NPC
  when he comes online (`xr_motivator`: `m_data.visual`, `set_visual` of the section), the addon puts the armor model
  back a second later.
- **The belt.** As many cells as the armor gives (`artefact_count`). Artefacts and armor plates protect the companion as
  they protect the player: each item of the belt takes its protection of the hit type off the hit power
  (`hit_absorbation_sect` of its section). Order: handlers of other addons -> the belt: `P = max(P - sum, 0.0001)` -> the
  companion resistance of the base `P * (1 - resist)` -> the engine (rank immunity, model armor, armor). The power does
  not drop to 0: the engine would cancel the hit and the companion would not know he is shot at. A bullet wears a random
  plate of the belt (`[gwd_ce_plate_wear]` in `settings.ltx`, as for the player); a plate at zero breaks and the
  companion writes it in the PDA. Other properties of artefacts (healing, radiation, weight, stamina) do not act on the
  companion: an NPC has no radiation and stamina, and the pluses without the minuses would break the balance.
- **Weapons.** The companion fights with the weapons of the slots 2 and 3 — what the player gave him — and does not
  swap them for a "better" one of the backpack: he **always** uses the weapons given to the slots, even without ammo in
  the inventory — like any NPC of the game he shoots without ammo (the reload fills the magazine without boxes). He takes a weapon of the backpack only when
  the slots 2 and 3 hold no weapon (or its ammo cannot be unlimited, e.g. grenades of a launcher), and only into a free
  slot; a given gun never goes to the backpack (the engine — `ai_stalker_fire.cpp`, `object_actions.cpp`,
  `object_property_evaluators.cpp`).
- **Move rules** (`actor_menu_partner_equipment_before_move`): nothing untradable is taken from the companion
  (`can_trade = false`, `quest_item`, `gw_task_item`), task items are not given to him.
- **The sale** does not touch the equipment: the slots, the hands and the belt are not sold; items given to his
  backpack follow the old rules. The loot count and the "Do not sell" marks work in this window too.
- **Offline.** Companion squads no longer pack their inventory when they go offline (a change of the base,
  `sim_squad_scripted:pack_offline_inventory`): the items of the fighters stay the same — ids, condition, slots, belt.

## Capturing bases: the "Attack" order

The companion command menu (middle mouse button) gets a column "Capture bases" on the right: one button
"Attack "<base>"" per enemy base of the current area, the nearest on top, at most `capture_max_buttons` (6). An enemy
base is one whose owner is known, is a human faction and is an enemy of the player's faction. Mutant lairs are not
listed. The column is built by the API of the base `addons.register_companion_menu_column` (module
`gwd_companion_extended_orders.script`).

- **Who goes.** Only the companion squads of your faction. A squad of another faction, even an allied one, would
  capture the base for its own faction, so it does not take the order (one "We're not of your faction…" message per
  click). Without squads of your faction there is no column.
- **Assault.** The squads stay companions and go to the base the same way as with "move to point": the point is the
  centre of the smart. During the assault the combat mode is "fire at will". After it the previous mode is back,
  unless the player switched it himself. The commander says "Got it, moving on "…"!".
- **Capture.** The simulation (the plugin `gw_eoc`) counts the base: while at least one squad of the owner stays at the
  smart, the base is his. The companions kill the garrison. When the base has no owner any more, the assault is over
  and **all squads come back to the player**: no companion stays at the base. The base is held by a **guide** of your
  faction — the service squad `<faction>_sim_squad_explorer`. It appears at the base at once, like the service squads
  of the game, through `addons.squads.spawn_service` of the base. The simulation counts it, and the base goes to your
  faction. The guide does not leave the base and survives saves and the player leaving the area (garrison packing).
  If a guide of your faction is there already, there is no second one. If the base is yours by then, the guide appears
  only when there is none. If the base is an ally's or neutral, the squads just come back. The commander says:
  ""<base>" is ours, our guide is at the base now". If the guide cannot be made (no section or no free ids), the base
  stays ownerless: "nobody to hold it".
- **Cancel.** The order "wait", "follow me" or "move to point" (menu, keys, PDA, dialog) takes the squad off the
  assault. The assault also ends by itself: on a level change, when the squad dies, and when the squad stays offline
  longer than `offline_grace_sec` (10 s; the player went too far away). In the last case the commander reports it.
- A squad on a sale errand does not take the order ("We're busy with the sale"). Task squads and hostages do not go.

## Wounded, not killed; no AWOL; squad size

**Wounded, not killed** (option "Companion is wounded, not killed", on). A hit that would kill a fighter of a companion
squad is cancelled: the fighter goes down badly wounded (health `down_health` = 10%, below the wound gate of the base,
20% — he lies down by himself like any wounded NPC) and becomes invulnerable. Enemies cannot finish him off: the engine
drops the hits of an invulnerable NPC. Stand him up with a medkit through the dialog with the lying companion (hand over a
medkit); the companion also heals himself (a medkit, hydrocodone), or another NPC helps. Health above
`down_revive_health` (22%) — the fighter stands up, invulnerability is dropped. "Wounded stands up by himself, game
minutes" (180 by default, 0 — never): he gets up without healing after N game minutes with low health
`autorevive_health` (30%) and the short news "Came to his senses" (the options are stored in the player's options
`axr_options`, not in a save: a value of 0 set earlier stays). A hit is lethal when its raw power multiplied by
`down_hit_mult` (2.0 by default) is not less than the health. Armor and immunities are not counted, and the damage to
the health is power × the bone coefficient (the head ×2) × the immunity (≤ 1), i.e. up to ~2× the power, so the
threshold is conservative: better to put a fighter down once too often than to lose him. A bullet hit on a fighter who
already lies "wounded" by `xr_wounded` is always lethal (the engine turns it into 1000 damage); the other hit types go
through the power check. The state is kept in the save of the fighter: after a load he still lies and is invulnerable.
Invulnerability is dropped on standing up, dismissal, switching the option off and unloading the addon.

Limits: **a death in an offline fight (`gw_eoc`, far from the player) is not covered** — nobody intercepts the fighter
there; a scripted removal of the object and hostages under escort are not touched either. Bleeding and radiation bypass
a hit (`npc_on_before_hit` does not come), so every 0.5 s the health of a downed fighter is raised to `down_health` if it
fell lower, and a fighter whose health is below `down_health` and who does not lie yet goes down by himself (a wounded one
does not bleed to death).
Hydrocodone (self-healing) lifts a lying fighter above the wound gate — he stands up.

**No AWOL** (option "Bring back companions that fell behind", on). Every 2 s the squads of ordinary companions (not task
companions, not hostages) are checked. The commander is farther than `awol_distance` (60 m) or the squad is on another
location — first the order "follow me" (like the button "Follow me"), and if after `awol_grace_sec` (20 s) the squad is
still far, it is carried to the player 2.5–8 m behind, out of his field of view (an online squad that the player sees
waits until he looks away; an offline squad and a squad of another location are carried at once). Not carried: the
"wait" and "patrol" modes, the order "move to point" / "fight from point" (the fighters hold a combat point,
`fight_from_point`; seen for online fighters only), the assault on a base from the command menu, an errand of the addon (the ban `companion_cannot_teleport`),
wounded and lying fighters, unique squads. The engine does the carrying with `teleport_object` (as the base does on a
location change): online fighters go offline for a moment and come out again next to the player. The message "Fell behind,
but caught up with you" is switched off with its option.

**Squad size** (option "Maximum companions": 0 — as in the base, 1–50). The option replaces the limit of the base — the
public variable `axr_companions.max_actor_squad_size` (50 by default in GW, `ai_tweaks\axr_companions.ltx`). `gwd_skills`
(the seats of the "Leadership" skill) changes the same variable by deltas, so the addon does not remember an "original"
absolute value: it keeps only its own addition (`option + skill seats − the limit of the base config`) and takes it back
the same way, by a delta: at 0 and when the addon unloads. While the option is above 0 the addon adds the skill seats
itself (`gwd_skills` writes nothing to the variable then). The limit of the base is read from the same
`ai_tweaks\axr_companions.ltx` the base reads. Covered: the check `is_room_in_actor_squad` (the hiring
dialogs in `dialogs.xml`, the squad trade `dialogs_spawn_trader.xml`) and the recruiting of prisoners in the addon
`gwd_prisoners` (it calls the same function). The "Legend" bonus (+2) is added by the base itself, on top of the option.
Not covered: `utils.create_companion_squad` and `addons.companions.add_squad` (the addon API, no limit check — the
calling addon decides), task squads (not counted). Lowering the option dismisses nobody: new ones are just not taken.
Big squads load the AI.

### Reminders about a wounded companion

The module `gwd_companion_extended_reminders`. Every layer has its own option on the tab of the addon, all on:

- **Map spot** ("Map spot of a wounded companion"): while the fighter lies, a spot of the base type
  `ui_pda2_medic_location` is on him (PDA and minimap), the hint is "<name> - badly wounded". The spot is put on the
  object id, so it works offline too. It is removed on standing up, death, dismissal, switching the option off and
  unloading the addon.
- **Tile in the command menu** ("Wounded companion in the command menu"): a red health bar and the line "Badly wounded"
  in the hint.
- **Card at the moment of the fall** ("Report that a companion is badly wounded"): "Companion <name> is badly wounded",
  a click opens the PDA map (through the PDA shell in the modes that have one, Survival and Meatgrinder; the API cannot center the map on a spot). A short news "Came to his senses" — when the
  fighter stood up by himself by the timer.
- **Gone far** ("Remind about the wounded when far away"): farther than `remind_distance` (100 m) — a soft reminder with
  the distance. At most 3 per fall: the first no sooner than 10 game minutes after the fall, the second 30 minutes after
  the first, the third 60 more minutes later (the pauses 10 / 30 / 60 are in the code, not in `settings.ltx`).
- **Location change** ("Warn on a location change"): a warning when you leave for another location and the wounded one
  stays (his squad in the "wait" / "patrol" mode or on an errand; an ordinary squad is carried by the base with you, the
  lying one too).
- The reminders "fell" / "far" / "location change" together — at most one per `remind_antispam_sec` (60 s of real time).
- **Evacuation** ("Wounded left on a location gets to a base"): you are on another location and the wounded one stayed —
  after `evac_game_min` (60 game minutes) the squad goes to the nearest friendly base of his location (the same bases as
  for the errands) and waits for you there in its previous mode (the old held point of "wait" / "move to point" is cleared
  when the fighter is online, otherwise he would run back to it); the spot is on the base, a PDA news comes. The lying
  state of an offline fighter cannot be changed, so he stands up with the health `autorevive_health` when he is online
  again. A squad on an errand is not touched — it waits at the base of the errand by itself.
- **Not made: a call for help by voice.** A wounded NPC of the base already calls by himself (`xr_wounded`, theme
  `help_heavy`, every 4–8 s); a second call would only double it.
- **Help of the neighbours** is already in the base (`xr_help_wounded`: the companion logic `beh@general` does not switch
  `help_wounded_enabled` off, it is on by default): another companion comes to the lying one and heals him. The addon
  changes nothing.

Saved: the records of the wounded (name, time of the fall, evacuation); spots and pauses of the reminders are in memory
only.

## Settings

- Tab "Extended companions": "Companion sells the loot" (off — no dialog, errands already given are finished), "Mark of a
  waiting companion", "Companion is wounded, not killed" and "Wounded stands up by himself, game minutes", "Bring back
  companions that fell behind" (+ distance, time to catch up, message), "Maximum companions", the options `rem_*` of the
  reminders about a wounded one (see the sections above).
- `gamedata\configs\gwd_companion_extended\settings.ltx`, section `[gwd_ce_settings]`: the cut of the NPC (`npc_share`,
  0.30), haggling (`haggle_bonus` 0.15, `haggle_max_share` 0.60), thresholds of the dialog, threat of the way, time of
  the trade, speed "on the way", price mode and multiplier (`price_mode`, `price_mult`), the markup of an allied squad (`allied_sell_markup`, 0.1), the "Attack"
  order (`capture_max_buttons`, `offline_grace_sec`). Every line is commented. Another
  addon changes them with a DLTX patch: `![gwd_ce_settings]` + `npc_share = 0.4`.

## Price

A Lua copy of the engine formula `CTrade::GetItemPrice` (`xray-16\src\xrGame\trade2.cpp`): the price of the item with its
attachments and upgrades, the condition, the attitude of the trader to the player, the buy profile of the trader, the
discounts of the "Heavy pockets" achievement. Computed in float32, as the engine does. A trader in the next area has no
object: the trade file is the one of his faction, the attitude — the attitude of the faction to the player (personal
attitude, rank and reputation are not counted).

## Compatibility and removal

- Works with old saves (the dialog goes through `global_dialogs`).
- Other addons that switch the logic of the companion cancel the errand (the squad returns to its usual behaviour).
- Before removing the addon, wait until the companions are back from errands. If the addon is removed while a companion
  waits at a base, he keeps the ban of teleporting after the player (`companion_cannot_teleport`) and the "wait" mode:
  dismiss and hire him again (dismissal clears the ban; "Follow me" clears only the "wait" mode). The behaviour of a companion saved in the errand section after the
  removal is checked in game (checklist 12.78 of `plans/addons_api_support/18-ingame-verification.md`).
- If the addon is removed while the save holds fighters lying "wounded" (down), the pstor key `gwd_ce_down` stays in the
  save for them. It does no harm: nobody reads it without the addon, the fighters just lie with 10% health like any
  wounded NPC and get up when healed. The options of the addon live in `axr_options`, not in the save.

Logs — `utils.debug` with the prefix `[addon:gwd_companion_extended]` (seen with `-logs` or `-dbgdev`): `loot: <NPC> found <section> (N item(s)
counted)` — a counted find; `dialog: hidden for <NPC>: <reason>` — why there is no dialog; `dialog: ledger of <NPC>: …`
and `dialog: answer for <NPC>: <answer>` — the count of every fighter and the answer when asked. The search of a trader
in the next area and the threat of the way (once per question): `route: base <id> (<base>), level <level>: <fits (live; not checked — not the level of the player) / why
not>` — every base of the found level (in the own area, refused for the trader — what is on the smart: live squads,
packed entries with roles, the trader slot); `route: <local|remote> candidate base <id> (<base>): threat …, way N m` — every
candidate; `route: <local|remote> trader chosen: base …` — the choice; `route: leg on level
<level>: (x, z) -> (x, z), N m` — the legs of the way; `route: + <squad or packed garrison of a smart> (<faction>) xN,
level, d, t, weight` — every counted enemy; `route: threat to <id> (<base>) = …, actor faction …, way N m` — the total.
