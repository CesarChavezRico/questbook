# QuestBook: design and decisions

What the addon is for, what was decided and why, what has been seen working, and what is still open.
Written for a new contributor. Status is as of **2026-10-13 (v0.8.0)**. A claim marked *seen* was
reported working in the game by Cesar; *written* means the code exists and has not been seen working;
*unverified* means it rests on a reading of Blizzard's UI source that nobody has confirmed in the client.

## Purpose

Three annoyances with the stock Forever UI, and one addon that answers all of them:

1. The quest log's text is small and cramped, and reading it is how you navigate (the project
   deliberately avoids quest-finding addons).
2. On a 21:9 ultrawide the minimap is small and far from where you look, and the full map covers the
   screen. The wanted feel is an action-RPG overlay: a translucent map over the playfield.
3. The default menu icons, bags and addon buttons sit in awkward places.

The target is the Forever client's UI (it is derived from Blizzard's retail 12.x UI). Retail is untested.

## How it is built

One addon, five isolated modules (`questlog`, `overlay`, `camera`, `strip`, `drawers`) on a small Core.
The module contract and its rules are in [CONTRIBUTING.md](../CONTRIBUTING.md). The reasons for the split:

- **A fault in the risky parts must not take down the quest log.** Camera settings and re-anchored
  Blizzard frames are the risky parts; the quest log is the one thing you cannot play without.
  Every entry point is protected, every module has an off switch, and a module that cannot run on a
  client reports `unavailable` with a reason.
- **Everything we change on a Blizzard frame is restored** on "off" and on disable, so any module can
  be switched off live.
- **Blizzard's quest log stays reachable** as a fallback (`/qb blizzlog`, `/qb log blizzard`) until the
  replacement has been lived in.

It was one addon (the quest reader) and one idea (the map) before; they were merged because they share
a layout (the freed corner slot) and a link (the active quest), and the reader's old "no navigation help"
charter was dropped on purpose.

## Decisions

### The map overlay

- **Two separate modes on one key: Off, Minimap, Map.** They were layered once (Minimap with the map
  behind it); the layered view did not work in the game and was replaced. The key is an assignable
  keybinding; which physical key it gets is the user's choice. A toggle, not hold-to-peek.
- **The Minimap mode is the real native `Minimap` widget**, moved into our panel and enlarged. It is not
  a copy and not our own drawing. Reason: blips (gather nodes, tracked units), quest areas and the
  player arrow are drawn by the client; we found no API that exposes them to Lua (searched the generated
  API docs; not proven), so a custom minimap could not show them.
- **The widget must stay square.** Stretched to a rectangle, the ground (drawn square) and the pins
  ended up on different scales (seen 2026-10-10). The panel is square for Minimap mode and follows the
  `aspect` setting for Map mode.
- **The soft edge is a mask texture on the native minimap** (`Textures/mask_*.tga`, a wide smooth
  alpha falloff). *Seen working* 2026-10-10 ("our soft mask looks great"). History worth knowing:
  an earlier note claimed the native minimap ignores soft masks; that was wrong, a confound of the
  stretched widget (the visible line was the ground's own edge). The wrong claim cost a build.
- **Do not use Blizzard's hybrid minimap art as the default ground.** It draws the painted zone map at
  minimap scale: pixelated and not the real terrain (rejected 2026-10-10). It exists as
  `ground hybrid`, and Blizzard turns it on itself in some places (indoors); `ground native` suppresses
  that. Whether the native ground has anything to draw in those places is *unverified*.
- **The Map mode is Blizzard's own `WorldMapFrame`, restyled**: borderless as far as possible,
  translucent, click-through, centred on the player, soft-edged. *Seen working* ("perfect",
  2026-10-10). Two things made it work that are easy to break:
  1. Blizzard's map canvas only masks textures **registered** with it (`AddMaskableTexture`), and only
     while a mask is set. Tiles built before our mask existed were never masked (a hard edge). The mask
     is set before the map is shown and every live tile is registered.
  2. The map is kept fully transparent until it is styled, masked and positioned (three frames), or the
     whole zone flashes before it zooms to the player.
- **Its pins are Blizzard's own** (quest markers, party, waypoint) and stay visible; we only stop them
  catching the mouse. A custom map canvas that rotates with the player was designed (a grid of tile
  textures from `C_Map.GetMapArtLayers` / `GetMapArtLayerTextures`, scale matched with
  `C_Map.GetMapWorldSize` and `C_Minimap.GetViewRadius`, behind a small show/hide/centre/rotation
  interface) and **deferred** until the restyled frame has been lived with. Its cost is redrawing the
  pins ourselves. It needs per-texture rotation and a player-facing getter, which nobody has checked
  exist in this client.
- **Rotation:** the Minimap mode rotates with facing by default (`rotateMinimap`), toggleable. The
  hybrid ground cannot rotate. The Map mode is always north-up (a frame cannot rotate).
- **Combat guard:** the toggle is ignored in combat and the overlay closes when combat starts (both
  settings). The frames involved are not protected as far as the UI source shows; every step is
  protected and retried after combat, but this is *unverified* in real combat.
- **A small corner minimap, for glancing in combat** (*written*, v0.7.5). There is one native `Minimap`
  widget, so there cannot be a second live copy: it has two hosts, the big panel (Minimap mode) and a
  small square panel in the top-right corner, where the retired minimap used to be. The corner one is up
  whenever the big one is not in use: overlay Off, Map mode (until v0.14.3), and after the overlay closes itself at combat
  start, which is exactly when it is wanted (v0.14.3: not in Map mode either; Cesar, 2026-10-17: "remove the minimap in both the
  big mini and overland"; the widget stays in its corner panel, which is hidden). Defaults, all tunable live with `/qb overlay corner`: 16%
  of screen height, just under the text strip, 0.9 opacity, rotating with facing, click-through so it never eats a combat click. Chosen as
  defaults to be tuned in the client, not decided by anyone; moving the widget between hosts in combat
  rests on it not being a protected frame (*unverified*). **Its edge** (v0.14.2, *written*; Cesar, 2026-10-17: "lets add the bleed
  out that we have on the big map. I don't like the clear circle form"): v0.7.5 chose the crisp stock circle because the big
  map's soft circle fades over most of its radius and leaves only a small core at this size. v0.14.2 adds `mask_corner.tga`
  (generated by `dev/art/gen_kit.py`): full strength to 58% of the radius, then a smooth bleed to nothing at the edge. It is the
  default (`corner mask soft`; a saved "stock", the old default, moves once); `wide` is the big map's broad circle, `stock` the
  crisp circle. A square or rounded-square corner minimap is not offered.
- **The action bars fade out while a map mode is open** (`bars` setting: actions, all, none). "The
  bars" was read as the action bars; xp and reputation bars are the `all` option.
- **Opacity** has defaults and is tuned live (`/qb overlay alpha`); no target value was ever chosen.

**Region view** (v0.20.0, *written, not yet seen in game*; Cesar, 2026-10-20: in Darnassus the overland map showed only the city, but
the quest (Tears of the Moon, in the Oracle Glade) is on the Teldrassil map above it; "I don't want another keybind ... add it to our
current rotation with the same keybind"). The map shows the player's own map (`TickZone` forces it each tick), and a city's quests are
on its parent zone. The map key's rotation is now Off, Minimap, Overland, Overland one level out, Off: in the overland map the next
press shows the parent map (`C_Map.GetMapInfo(...).parentMapID`, never the world or cosmos) whole, at zoom 1 instead of the 2x
close-up on the player, and the press after that is off. Where the player's map has no parent the extra stop is skipped. The level goes
back to 0 when the state changes or the player's own map changes. UNVERIFIED in game: that the client's `GetMapInfo` gives
`parentMapID` for Darnassus and that the world map can be set to the parent while the player is in the city.

### Quest icons on nameplates (v0.21.0; 4BI-36)

Cesar, 2026-10-21: "display an icon if there's a quest associated with killing the unit or if it drops something for a quest".
`modules/Plates.lua`, *written, not yet seen in game*. Research (2026-10-20, Forever UI source `forever` branch 1.60.1 and public addons):
nameplates exist for the Classic game type (`C_NamePlate.GetNamePlateForUnit`, `NAME_PLATE_UNIT_ADDED`);
`C_QuestLog.UnitIsRelatedToActiveQuest(unit)` is documented (Blizzard's own UI never calls it); `C_TooltipInfo.GetUnit` returns lines typed
QuestTitle (17), QuestObjective (8), QuestPlayer (18). The module: on each plate (and again after a quest-log change, debounced) it asks
`UnitIsRelatedToActiveQuest`; if true it reads the tooltip's QuestObjective lines up to the first QuestPlayer line, matches each, by its
text without the counts, to `C_QuestLog.GetQuestObjectives` of the quests in the log, and takes the kind from the objective's `type`
("monster" = kill = sword, "item" = loot = bag, else a plain mark) and the counts from `numFulfilled / numRequired`. Done objectives show
nothing; players and units you cannot attack are skipped; forbidden plates are not touched (the game does not hand them out). The kill/loot
split by matching tooltip text to objective text is our own method, not seen elsewhere. UNVERIFIED in game: that the calls answer as the
dump says, that the tooltip text matches the log's, and the icon art paths (stock icons `INV_Sword_04`, `INV_Misc_Bag_08`,
`GossipFrame\AvailableQuestIcon`). `/qb plates diag` prints what the module sees for the target or the unit under the mouse.

*Seen in the game (2026-11-04, v0.21.1):* the icon (a bag, with "0/10" beside it) appeared, but in the wrong place: on top of the nameplate's
small level box, and higher than the health bar. Cause (from the screenshot and Blizzard_NamePlates): the plate frame is bigger than its bar (name
above, bar, and the level box 5 px right of the bar), and the icon was anchored to the plate frame's right edge and vertical centre. v0.21.2 anchors it
to the parts instead: right of the level box when it is showing (else of the health bar), centred on the bar; `left` goes past the raid mark and the
elite mark; `top` goes above the name. It looks again 0.1 s after the plate appears, because Blizzard sets the level box up around then.
The level box's own "4" and the icon art itself were fine.

### The camera

- While the overlay is open the camera is slid sideways so the character sits left of centre and the
  map takes the freed right side, and pulled back a little. *Seen working* (the sideways shift,
  reported 2026-10-12); the zoom-out (default 3, `/qb camera zoomout`) is *written*.
- Method, borrowed from the Dialogue UI addon (public source): the `test_cameraOverShoulder` CVar,
  scaled with camera zoom, eased in and out. Gentler than Dialogue UI by design. While shifted,
  `CameraKeepCharacterCentered` and `CameraReduceUnexpectedMovement` are forced to 0 (they override the
  offset).
- **Every CVar is backed up in saved variables before the first change and restored from there**, also
  at the next login if the game was closed with the overlay open (*unverified*: nobody has crashed it).
- **Dialogue UI at the same time** (Cesar, 2026-10-17, v0.10.1: "the camera wobbles going in and out" when talking to a
  quest NPC with the minimap open). Cause from reading Dialogue UI's public source (`Code/Camera.lua`), not observed in
  the game: it also writes `test_cameraOverShoulder` every 0.03 s towards its own target and moves the zoom, and our
  zoom poll answered each zoom step with a second ease towards ours. Two writers, one CVar. v0.10.2 pauses the camera
  module while a gossip or quest dialogue is open (`GOSSIP_SHOW`, `QUEST_GREETING`, `QUEST_DETAIL`, `QUEST_PROGRESS`,
  `QUEST_COMPLETE`) and takes the CVar up again 0.8 s after it closes (`GOSSIP_CLOSED`, `QUEST_FINISHED`), easing to
  the shift from wherever the dialogue left it; a safety timeout of 120 s covers a close event that never comes.
  *Written, not played.* Unverified: which of those events this client sends.

### The quest log

- **It is a one-page reader** (v0.13.0, *written, not played*; Cesar, 2026-10-17: "I am not fully convinced on the book anymore,
  let's just keep a simple quest reader with the voice options ... right click on the quest opens the detail view, left click
  selects it as active", then: "the position of the dialog should be the same as the big map and there should be the same zoom
  as with the map. If the map is open and a quest is clicked this dialog should replace the map, if the map keybind is clicked
  when this dialog is open the map should come up and this moved off"). It replaces the open book of v0.8.x (two pages, a map
  plate, a right-hand list, a leather cover, a paper/dark theme, a docked walking panel), which is removed; git history keeps it.
- **Where and how:** one torn-paper page (`Style.Paper`, laid out in physical pixels) at the big map's centre and height
  (`Overlay:ReaderRect`), width 0.84 of the height. Title in the book font, the tapering rule, a meta line (level, zone, ready,
  active), a scrolling area with the description and the objectives as rows with check boxes, a row of ink links (previous,
  talk, next on the left; track, share, abandon on the right), the one strong button (make active / clear active quest) and a
  quiet Close with the Esc key cap. Text size: `/qb size <px>` (default 22).
- **It trades places with the map.** Opening it announces `reader_state` true, then closes the map overlay; the camera follows
  both topics, so the shift and the zoom-out never let go in between. The map key while it is open brings the map up
  (`overlay_state` anything but "off") and the reader hides itself. It closes for combat and does not open in combat, like the map.
- **The list is the tracker** (default mode "all", moved once from a saved "tracked"): left click on a quest makes it the active
  one, right click opens it here; the header link is "Log" (opens it on the active quest). The default key, the micro menu
  button and the objective tracker's "open quest" clicks open it too: `ToggleQuestLog`, `OpenQuestLog`,
  `QuestMapFrame_OpenToQuestDetails`, `QuestUtil.OpenQuestDetails` (all restored by `/qb log blizzard` or disabling the module).
- **Walking and the bars** (v0.13.1, *written*; Cesar, 2026-10-17: "we are not dismissing the page when we start walking with
  speak ON ... we need a way to stop the speech with the page minimized, maybe a toggle in the list", and "the quest page should
  also hide the action bars, same as the maps"): the first step with voice on reads the quest and, when the reading started,
  puts the page away (the reading is not stopped by that); with voice off the page stays. The tracker header's voice link says
  "Stop" while a quest is being read (stops it), otherwise "Voice on" / "Voice off" (the walk-and-listen switch). The reader
  hides the action bars like the map modes do (`Overlay:ReaderBars`, same `bars` setting), through the swap with the map too.
- **Room, and what else hides** (v0.14.1, *written*; Cesar, 2026-10-17, with the list at 600 px: "space on top and bottom ... no
  vertical scroll bar for the quest text ... show more quests in the list ... I couldn't find a way to increase the vertical
  size ... not sure what to do with my char portrait and the corner minimap when the page is shown, I am thinking on hiding and
  being more aggressive with the zoom"): the page has no scroll bar (the wheel still scrolls); `/qb reader height <0.3-0.95>|auto`
  gives it its own height (same centre; auto = the map's), `/qb reader aspect`; the list may use 0.62 of the screen height
  (`/qb tracker max`; a saved 0.42 default moves once); while the reader is open it hides the small corner minimap (and so the
  markers) and the player and target frames (alpha, restored on close; `/qb reader hide minimap|frames on|off`, both on by
  default); the camera has a zoom of its own for the reader, `/qb camera readerzoom <n>` (relative like `zoomout`, negative
  zooms in, default 3 = same as the map), and the two trade zooms when the reader and the map trade places.
- **Buffs and debuffs** (v0.15.3; Cesar, 2026-10-17, from a screenshot: "we are hiding the unit frame but not the buffs"): the player's buffs
  and debuffs are their own frames (`BuffFrame`, `DebuffFrame`, Blizzard_BuffFrame/BuffFrame.xml), not children of the player frame, so
  hiding the frame left them floating. They are now hidden with the same alpha tweak (`/qb reader hide auras on|off`, on by default,
  independent of `frames`). The target's auras are children of the target frame and go with it. The big deadly-debuff warning
  (`DeadlyDebuffFrame`) is never hidden.
- **Duties** (unchanged, through Blizzard's own flows): active (the "super-tracked" quest the game points at), track and
  untrack, abandon (through Blizzard's confirmation), share. Walk-and-listen: the first step with the reader open reads the quest
  (once per quest); Talk / Stop reads on demand; the arrows read the quest they land on.
- **Removed with the book:** the map plate and Overlay's "plate" host of the world map frame, `/qb book`, `/qb bg`, `/qb dock`,
  the dark theme of the reader, and the idea of a three-panel layout. The quest-area art stays the client's; the markers module
  draws our own markers on the minimap.
- **Unverified (the client has to say):** how the page looks and fits (text size, scrolling, the link row at the real width), that
  Esc closes it, that the swap with the map looks and feels right, that the camera really holds across the swap.

### The quest areas on the enlarged minimap

- **The problem** (Cesar's screenshot, 2026-10-15): at about six times the stock size the client's own quest-area art
  becomes thick glowing blue outlines and a grey band of large squares, which fights the paper-and-brass look.
- **What was tried and did not work** (v0.9.1, seen in the game 2026-10-16): the Minimap widget has setters for the
  quest, task and archaeology blobs (alpha and texture for INSIDE, OUTSIDE and RING, a ring scalar;
  `MinimapFrameAPIDocumentation.lua`, no getters, no descriptions). Calling them with flat brass textures and
  different alphas was accepted without error and changed nothing visible: `solo` on each layer, and every layer at
  alpha 0, left the same green disc with a pale glow. The texture files were valid. The forever-bugs issue 156
  (2026-09-26) reports that these areas also ignore the minimap's own alpha, which points to the client drawing them
  outside the widget's normal path. Older addon work only ever hid the "waffle" ring (`SetQuestBlobRingScalar(0)`);
  nobody documents replacing the art. The restyle code was removed in v0.10.0.
- **What v0.10.0 does** (*written, not played*): the `markers` module. It switches the areas off through the minimap's
  "Quest POIs" tracking filter (`Enum.MinimapTrackingFilter.QuestPOIs`, `C_Minimap.SetTracking`; remembered and
  given back on disable) and draws its own marker per quest over the big and the corner minimap, from
  `C_QuestLog.GetQuestsOnMap` and `C_Map.GetPlayerMapPosition`, with the distance scale from
  `C_Minimap.GetViewRadius()`. This also gives every quest in the log a marker with the active one highlighted, which
  is what Cesar remembers from retail; the client itself draws only one area.
- **Seen in the game (2026-10-17, v0.10.0):** the markers line up with the client's own quest-giver blips with scale 1.00
  (`/qb markers map`), also while rotating; the look is "ok" and open to rework. Two findings: (1) the markers trailed the
  minimap when turning, because positions were redone 10 times a second; v0.10.1 re-reads where you are 20 times a second
  and rotates the cached offsets every frame, and repaints nothing unless the quest list changes. (2) The client's own
  areas stayed: the status line read "Quest POIs ... now true" after our call. v0.10.1 only adds diagnostics (the status
  shows the entry's name and what the call returned) and answers `MINIMAP_UPDATE_TRACKING`; the cause is not known.
- **Lead, unverified:** the green disc of v0.9.1 disappeared when its setters were removed, so the blob *texture* setters
  may reach the client even though the *alpha* ones did not. A fully transparent texture on the layers could then hide the
  areas without the tracking filter. Not tried.
- **The name label** (v0.14.4; Cesar, 2026-10-17: the active quest's name ran into the action bars on the small minimap): the
  active marker's name is drawn beside it on the big minimap only; the small minimap shows the marker without a name, since the
  list already names the active quest with its gold bar. (Fitting the name inside the small minimap, or a short form, were the
  alternatives.)
- **Unverified (the client has to say):** that the tracking filter removes the areas (and not the quest-giver "!"
  blips with them); that `GetViewRadius()` is centre-to-edge as drawn on the enlarged widget (`/qb markers scale`
  corrects it, `/qb markers map` draws quest givers so the markers can be lined up with the client's own "!" blips);
  that the rotation formula matches the client's.

### The tracker

- **A compact list replaces Blizzard's objective tracker** (*written*, v0.9.0; Cesar, 2026-10-15: "a replacement of
  the original quest list, with a toggle to open the book"). Under the corner minimap: your tracked quests
  (`/qb tracker all` for every quest) with up to three objective lines each, the active quest marked, "ready"
  quests in green, a "Book" link in the header. Since v0.11.0: left click makes a quest the active one, right click opens
  it (Cesar, 2026-10-17). It is a glance
  surface, so it uses the dark panel, not paper. Blizzard's `ObjectiveTrackerFrame` is hidden while it is on and
  restored by `/qb disable tracker`. **Interpretation, not confirmed:** I read "the original quest list" as that
  tracker. *Unverified*: that hiding the frame is honoured, and what else lives in it (world quest, bonus and
  scenario objectives, achievements, auto-accept pop-ups) that is lost while it is hidden.

- **The list in the new look** (v0.14.0, *written, not played*; Cesar, 2026-10-17: "lets move on to the list"): the type ramp
  of the kit in whole pixels (quest title 21, objective lines 17, header 16; `/qb tracker size <px>` scales all three), the
  panel 400 px wide (`/qb tracker width <px>`; the older `width` in UI units is no longer used), a rule under the header that
  tapers to nothing (the reader's art, tinted for the dark panel), the active quest as the only accent (gold title and a 3 px
  bar at the row's left edge), "ready to turn in" in green, counted objectives (`numFulfilled / numRequired`, summed over the
  quest) as a 4 px bar under the lines, links drawn with `Style.InkLink` (pixel text, 1 px rule) in cream on dark. The
  "(ready)" and ">" text marks are gone. Not done: a quest-type icon (campaign, daily): the client's icon assets for it are
  not known here.
- **Level and toggle** (v0.14.5, *written*; Cesar, 2026-10-17: "do we have access to the quest level? let's add it to the list, also we need a
  way to toggle the list"): yes, `C_QuestLog.GetInfo` gives `level` (the reader's meta line already showed it). It is a faded
  numeral before the title (`/qb tracker level on|off`); difficulty colours were not used, to keep the active quest the only accent. The
  whole list is put away and brought back with a key binding ("Show / hide the quest list", none bound by default) or
  `/qb tracker toggle|show|hide`; the state is saved, a log update does not bring it back, and `/qb tracker move` shows it first.
  v0.14.6 adds the state between: the title ("QUESTS 9") is a link; a click collapses the list to its title row (the
  Voice and Log links stay, so there is always something on screen to click), another click expands it; saved,
  `/qb tracker collapse|expand`.
- **Rows: level at the right, indented objectives, Play** (v0.18.0, *written, not yet seen in game*; Cesar, 2026-10-20: "a button to
  play the read out loud from the quest list", "the quest objectives indented from the title", "the level on the right hand side of the
  quest in between [ ]"): each row has a right-hand column 64 px wide: the level as `[9]` (faded, same size as the title, replacing the
  numeral before the title; `/qb tracker level off` still hides it) and, under it, a Play link. Play is a button of its own (a click on it
  does not make the quest active) that calls `questlog:PlayQuest(questID)`: it reads that quest with its giver's slot whatever the reader
  shows, and says Stop while that quest is the one being read (`SpeakingQuestID`); a second quest replaces the first. The title and the
  objectives stop short of the column; the objectives (and the progress bar) are indented 18 px from the title. A title longer than the
  column wraps earlier than before: widen the list with `/qb tracker width`.
- **Shift-click a quest** (v0.18.1, *written, not yet seen in game*; Cesar, 2026-10-20: "shift click the quests from the list into the
  chat or the ai chat"): shift + left click on a row calls the game's link-insert function (`ChatFrameUtil.InsertLink`, else
  `ChatEdit_InsertLink`) with the quest's link (`C_QuestLog.GetQuestLink`, else `GetQuestLink`, else one built by hand). Blizzard's
  boxes take it as usual; the WoW AI chat's input takes it through a hook already in the relay addon (`TakeLink`, when that box has
  the keyboard; its `ExpandLinks` then sends the quest's tooltip with the message). With no box open nothing is inserted and a chat
  line says so. Shift + right click still opens the reader; the active quest is not changed by a shift-click.
- **Pages** (v0.19.0, *written, not yet seen in game*; Cesar, 2026-10-20: "show more quests in the list, maybe pages ... a tab controller
  next to QUESTS to move between the pages of 10"): the list shows up to `perPage` quests (default 10; `/qb tracker perpage <n>`, 1 to
  40) and never more than fit in the panel, so a bigger font makes shorter pages and no quest is out of reach (the old "+ N more in
  the log" link is gone). Row heights are measured on a scratch row, pages are cut greedily, and the current page is kept in memory
  only (`/qb tracker page <n>` too). The tabs "1 2 3" sit right of the title, the current one in the warn colour, and show only when
  there is more than one page. The game's limit on quests in the log is `Constants.QuestLogConsts.MAXIMUM_NUM_QUESTS_LOG_CAN_ACCEPT`,
  40 in the Forever API dump (`C_QuestLog.GetMaxNumQuestsCanAccept()` in game says what this client really allows; UNVERIFIED).
- **It has a position of its own** (v0.11.0, *written*; Cesar, 2026-10-17: "when I open the big overlay the quest list
  moves up", then "the list position should be independent from the map"). The list used to hang under the corner
  minimap and jumped to the screen corner whenever the big overlay hid the small minimap. Now its position is its own
  (`x`, `y`: the offset of its top-right corner from the screen's, seeded once from where the corner minimap sits so it
  starts where it was). `/qb tracker move` drags it, `pos <x> <y>` sets it, `reset` seeds it again; `/qb overlay corner
  move` drags the small minimap. Both use one drag handle (`Style.Mover`): drag, right-click to finish.

### The paper look and pixels (v0.12.0)

- **Direction** (Cesar, 2026-10-17: "take better advantage of our big display ... pixel perfect ... spectacular"): take
  design *principles* from Dialogue UI (torn parchment, quiet type hierarchy, one strong colour, key-cap hints), with
  our own art, and build the reader and then the tracker from a shared kit. See docs/STYLE.md, "Pixels and the next
  paper look".
- **Order** (Cesar chose A): the kit and the reader together (the reader replaces the book: one page, right click opens
  it, the key opens it on the active quest), then the tracker restyle. v0.12.x was the kit's first step (v0.13.0 builds the
  reader on it, see The quest log); the tracker restyle is next. v0.12.0 itself was only: the
  textures, `Style.Px` / `Style.Paper` / `Style.Hairline`, `/qb screen` and a `/qb kit` sample page, so the look can
  be judged in the game before the reader is built on it.
- **Decided for the reader** (Cesar, 2026-10-17, "on point"): one page (title, objectives, text, voice controls), previous
  and next arrows; the default key and the micro-menu button open it on the active quest; the book's right-hand list, the
  map plate and the open-book look are removed; the tracker defaults to "all quests"; the Book link becomes "Log".
- **Seen in the game (2026-10-17, v0.12.0 `/qb kit`):** screen 3440x1440 px, UI 2867x1200 units, effective scale 0.640,
  so 1 px = 0.8333 units. Text "looks good". Two findings: (1) the page interior was darker than its rim, a layering bug
  of mine: the full-screen darkening shared a sublevel with the paper fill and drew over it, so only the strips and
  corners showed true colour (fill is now one sublevel above the darkening, strips and corners above the fill);
  (2) the torn edge wanted "bigger tears", as in Dialogue UI's page (notches several tens of pixels long): v0.12.1 adds
  bites (a slow ramp, a steep drop) and narrow V cuts, tears are 1024 px long on top and bottom and 512 px at the
  sides so they are not stretched much, and each of the four sides has its own tearing, not a mirror of its opposite.
  The scroll-like curled corners of Dialogue UI's page are not attempted.
- **Seen in the game (2026-10-17, v0.12.1):** "the kit looks great", the interior bug is gone, the 1/2/3 px lines read as
  three distinct widths. Asked for: darker borders and a few more tears. v0.12.2: the page darkens toward its edge (a
  scorched line in the last 5 px and a broad soft shade over about 34 px, browner as it darkens), bites about one per 155
  px (was 210), V cuts one per 330 px, plus small nicks about one per 130 px.
- **Unverified (the client has to say):** that the generated page looks right at Cesar's size (3440x1440 physical), that
  `SetRoundLayoutToNearestPixel` and the pixel arithmetic give 1 px lines, and that tiling the 256 px grain with
  `SetTexture(file, "REPEAT", "REPEAT")` shows no visible repeat.

### The story while questing (v0.36.0; 4BI-38)

Cesar, 2026-11-23: "a better way to read the quest that I am working on (based on the guide step). I feel like I am losing a lot of
content just by running around following the guide and I have time to listen while actually doing the quest"; chose "1 with 3"; and
asked for the texts of earlier quests of a chain. *Written, not yet seen in game.*

- **When a quest is read.** Before: at accept (five quests at a hub queued minutes of story while still picking up). Now: once, when
  an active guide step WORKS the quest, behind the step's own line. A work line is a RestedXP element tagged `complete` with that
  `questId` (not yet completed); a quest with no such line (a delivery) is read on its `turnin` line. At accept the audio is only made
  ready (`prefetch`), so it starts at once later. A quest the loaded guide never works (`guide:WorksLater`) is read at accept as before.
  What was read is kept in `guide.told` so a reload does not repeat it. Tags and `questId` are from RestedXP's source
  (`functions.lua` accept / complete / turnin, `GuideLoader.lua` sets `element.tag`; commit 608f4c3, read 2026-11-23). UNVERIFIED in the client.
- **The hand-in is read.** `modules/Story.lua` takes `GetRewardText()` and who is speaking (the `npc` unit) while the reward dialog is
  up (`QUEST_COMPLETE`) and, when the quest is really handed in (`QUEST_TURNED_IN` with the same quest number), queues the words in
  that NPC's voice slot (`questlog:QueueWords`, ref `t<questID>`). `/qb guide turnins on|off`. UNVERIFIED in the client: that these
  calls answer on Forever and that the event carries the quest number.
- **The words are kept.** The game gives a quest's text only while it is in the log or its dialog is open, so an earlier quest of a
  chain can only be replayed if its words were kept when they passed. `story` keeps title, accept text, hand-in text, giver, receiver,
  zone and times per quest, in order, newest 600 (about 1 to 2 KB each). Quests done before v0.36.0 have nothing. No UI yet: the page
  that reads from it ("the story so far" for a quest's chain) is not designed. Open: how a chain is known. Candidates: the client's
  `C_QuestLine` (documented in the shared API dump, unverified on Forever), RestedXP's quest data (its Forever `DB/forever/quest.lua`
  has no prerequisite fields as of 608f4c3), or simply the same giver / the order done.

### The queue display (v0.39.0; 4BI-38)

Cesar, 2026-11-23: "let's add a 'playlist' display that shows the queue"; of the game's own list, the bridge's real one, or both, he
chose both, and approved a mock-up. *Written, not yet seen in game.* A **Queue N** link on the reader bar opens a panel under it
(`modules/Playlist.lua`; `/qb queue | open | close | sync`): one line per reading with its kind (Guide, Quest, Hand-in, Story, Lore),
title and time left; the one playing is marked; a footer says how many more, about how long in all, and where the list came from.
The game cannot watch the bridge's queue (the strip is one way; reading back costs one of the session's 200 reply slots), so:
- **estimated**: the game lists what it asked for (guide step, quest, hand-in, place, the Talk link) and drops each when its estimated
  time is up (14 characters a second; a place uses a usual length, a Story is one line of unknown length shown with "~"). Skip, Pause,
  Play and Voice off change it at once.
- **from the bridge**: the bridge's real list (`WoWAI.Playlist`, wow-relay) replaces it whenever a slot is read for any reason (free),
  and one slot is spent on purpose `storySync` (8) seconds after a Story click and on the **Sync** link. The list is moved on by its
  age, and what the game asked for after the bridge wrote it stays behind the bridge's items.
Display only: a line cannot be clicked. Lengths from the bridge are exact for its mp3 output; the game's own are estimates.

### The lore of a place (v0.38.0; 4BI-38)

Cesar, 2026-11-23: "I am thinking about adding the zone lore to qb too"; of three options (install Spoken's Places addon, read each
new place by itself, read on request) he chose on request, "with an indicator of already read". *Written, not yet seen in game.*
The reader bar has a **Lore** link (`modules/Places.lua`; `/qb lore | read | forget`): hidden where the place has no story, "Lore" in the
attention colour for a story not asked for yet, "Lore (read)" after. A click sends `WoWAI.SendTts("place", "", "p<uiMapID>", "",
{ area = <name> })`; the bridge (wow-relay `bridge/places.js`) has the words and reads them in the narrator's voice. The place is the
most specific one with a story: the area (`GetSubZoneText`), else its zone. The game only holds WHICH places have a story
(`data/Places.lua`, names only, written by `dev/places/gen.js`: 54 zones, 871 areas) and which were asked for (`places.read`, saved;
one list for all characters). "Read" means asked for: the strip is one way. The stories are from the Spoken addon's Places data
(github.com/rusty-key/spoken-wow), text from warcraft.wiki.gg under CC BY-SA 4.0; they are not in this repository. UNVERIFIED in the
client: that `GetSubZoneText()` gives the names the list uses and that the player's map (or a parent) is one of its zone map ids.

### The story so far (v0.37.0; 4BI-38)

Cesar, 2026-11-23: the texts of earlier quests of a chain, started "from the reader bar while running ... to fill empty running or
questing time", from a quest database ("yes build it" after a spike on a Forever database). *Written, not yet seen in game.*
The reader bar has a **Story** link (`/qb guide story [questID]`). It sends `WoWAI.SendTts("story", "", "q<id>", "", who)`: the quest
the active guide step works (a `complete` line first, then `turnin`, then `accept`; else the game's active quest) and who is playing
(name, race, class, sex). Everything else is the bridge's (wow-relay `bridge/story.js`): it walks the chain back and queues the
earlier quests' accept and hand-in words, from what it has read before and from quest data downloaded on the rig. The game is not
told what will be read (the strip is one way): when there is nothing, the narrator says so. An older relay addon answers
"bad action" and the chat line says to update it. The `story` module's own record (v0.36.0) is not used by this yet: the bridge keeps
its own copy of what it reads.

### The relay voice (v0.17.0; 4BI-38 steps 2 and 4, the QuestBook side)

- **Direction** (Cesar, 2026-10-18): a much better voice than the game's text-to-speech. The audio plays OUTSIDE the game: with
  `/qb voice engine relay` the reader sends the words to the WoW AI bridge on the rig over the pixel strip (`WoWAI.SendTts`, in the
  wow-relay addon; the bridge's `bridge/tts.js` makes the audio with ElevenLabs, caches it by hash and plays it). The default engine is
  still the game's own voice; a missing or disconnected relay falls back to it (and says why, at most once a minute).
- **What goes out:** `play` with the title and the description (no "ready to turn in" prefix, so the text does not change between the
  prefetch and the reading and the bridge's cache holds); `stop`; `prefetch` when a quest is accepted (after the giver is recorded; off with
  `/qb voice prefetch off`). The slot goes in the record's name field; the reference is `q<questID>`.
- **Voice slots by giver:** narrator (no giver recorded), male or female by the giver's gender, creature for a beast, dragonkin, demon,
  elemental, giant, mechanical, aberration or critter (an undead person is still a man or a woman). The bridge maps slots to ElevenLabs
  voices (`tts.voices` in its config). Per-NPC overrides and the reader's quick-pick are not built yet.
- **Talk / Stop is an estimate:** the strip only goes one way, so the game is not told when the reading ends. The state lasts about
  14 characters a second (at least 3 seconds), or until Stop or the next reading. Stop and the tracker's Stop link send a `stop`.
- **Commands:** `/qb voice engine game|relay`, `/qb voice prefetch on|off`, `/qb voice test` (the bridge speaks a test line),
  `/qb voice slot` (what the quest on the page would use).
- **Unverified (needs the rig):** all of it end to end; the ElevenLabs call and the playback live in wow-relay (pull request 12 there).

**Casting (v0.21.1):** the request also carries who is speaking (`meta`: NPC number, giver name, sex, creature type, zone, quest title,
from the recorded giver; nothing when no giver was recorded), so the bridge can have Jev pick a voice for each quest giver from the
ElevenLabs Voice Library (`tts.casting` in the bridge; wow-relay `bridge/voices.js`). The slot is still sent, and is what speaks when
casting is off or fails. Nothing else changes on this side.

**The relay goes quiet (v0.21.3; Cesar, 2026-11-05: "it goes idle and almost every time I want a quest read, I get the default voice. I need to go
and reconnect the relay, and wait for a bit to be able to read it with the ElevenLabs voices").** The relay addon counts the bridge as
connected only for a while after it last heard from it (90 s with the sound-file presence beats working; about 12 minutes without them), and
`WoWAI.SendTts` refuses a request while it is not: so after a quiet spell the reader fell back to the game's voice until the Reconnect
button was pressed. Now, when a reading needs the relay and it is not connected, the reader does what that button does (`WoWAI.Connect`:
say hello; the bridge acks and refreshes what the addon reads), shows Stop while it waits, polls every half second for up to 10 seconds, and
speaks through the relay as soon as it answers; only if it does not answer does it use the game's voice, with the reason and how long the
bridge has been quiet. After a failed try it does not try again for 45 seconds (each hello costs one of the relay addon's 200 slots, and a
bridge that is really gone should not make every Talk wait). Stop, or a newer reading, cancels a waiting one; the prefetch at accept does
the same quietly. `/qb voice status` says in one line why the relay voice would or would not be used. *Unverified:* that Connect brings
the bridge back in under 10 seconds on the rig, and WHY it goes quiet in the first place (the relay's own `/ai diag` is needed for that:
whether its sound channel is usable, how many presence beats it hears). One thing seen in the relay's code: where the sound channel is
unusable, the idle poll reads a slot whose clock only changes when the bridge publishes (on a reply or a hello), so the light cannot stay
green by itself there.

### QuestBook's settings in EllesmereUI's options panel (v0.23.0; 4BI-38)

- **Why** (Cesar, 2026-11-09, after the Play button: "build the questbook settings into the panel"): about forty settings lived only behind slash commands.
- **How:** `EllesmereUI.RegisterPlugin("QuestBook", spec)` (its `PLUGINS_API.md`, version 5) gives a section of our own at the bottom of its sidebar: one row,
  "QuestBook", five tabs. *Voice*: walk-and-listen, the engine (game or ElevenLabs relay), prepare-at-accept, the game voice's speed, a test button, a "why" button.
  *Reader*: text size, the page's height (same as the map, or its own), width, scroll bar, what it hides, an open button. *Experience bar*: the number, rested,
  Blizzard's bar, width, height, gap, number size. *Top right*: the strip's coordinates and mail, the Play button's room. *Modules*: a switch for each
  module, and a reload button. Open with `/qb settings`.
- **One code path:** a setter runs the same command line as typing it (`QB:Run`, which is `HandleSlash` with the chat output switched off), so clamping and live
  apply are what the commands already have and the tests already cover; a getter reads the module's saved value. A page for a module that is off says so in its header.
- **Widgets:** the guide documents the factory's `SectionHeader` and `Toggle`. `Slider`, `Dropdown` and `Button` are what Ellesmere's own pages use; their signatures
  were read from its source (`EllesmereUIOptions/EllesmereUI_Widgets*.lua`), nothing was copied, and every call is guarded: a widget that is missing or throws is skipped and reported.
  The guide's other rules are kept: only a section of our own, plain-text labels, no side effects while building (it also runs once in a hidden search pass with a
  stub factory), protected callbacks. Our section does not take part in Ellesmere's profiles.
- **Unverified (the client has to say):** how the pages look and behave in the real panel, and the three undocumented widget signatures on the version in use.

### The Play / Stop button on EllesmereUI's tracker (v0.22.0; 4BI-38)

- **Why** (Cesar, 2026-11-09, after leaving our list for EllesmereUI's: "playing the quest text looks painful. Can we integrate the play/stop button into the
  elle's tracker?"): the list's per-quest Play button went with the list, and the reader needs three steps to read a quest.
- **How:** EllesmereUI publishes a plugin API (its `PLUGINS_API.md`, `PLUGIN_API_VERSION` 5, "the API only ever grows; existing functions and fields will not
  change"). `EllesmereUI.RegisterQuestTrackerRow(id, fn, width)` calls `fn(slot, questID, title)` for every quest title row each time its Custom Quest Tracker
  redraws, with a frame of ours at the right end of the title. `modules/Elle.lua` registers once under our addon's name (34 px reserved), puts a small text
  button on each slot (created once per slot, set from the questID on every call, never a secure frame), and clicks go to `QuestLog:PlayQuest`. The label is
  Stop while that quest is the one being read (`QuestLog:SpeakingQuestID`), Play otherwise, and follows the `speech_state` topic through
  `EllesmereUI.RefreshQuestTrackerRows()`. Written from that document only; none of EllesmereUI's code is used (its repository carries no licence file).
- **Where it works:** WoW Forever only, and only while EllesmereUI's Custom Quest Tracker is on. TOC: `OptionalDeps: EllesmereUIQuestTracker` so we load after it;
  if it is still not there, the module tries again at the next `PLAYER_ENTERING_WORLD`. There is no unregister: a disabled module hides its buttons and its callback
  does nothing. `/qb elle` says whether the hook is available and whether we registered.
- **Alternative that needs no code from us:** EllesmereUI has its own bridge to the Spoken addon (pre-recorded voices) that puts a Play button on the same rows.
  If both are installed there will be two buttons; the hook allots each its own width.
- **Unverified (the client has to say):** that the button shows and takes clicks inside Ellesmere's rows here, how it looks next to Ellesmere's own row icons, and
  that a click does not also fall through to the row.

### The quest giver (v0.16.0; 4BI-38 step 1)

- **Why:** the voiceover will pick a voice by who gave the quest (creature type and gender, a per-NPC override, a quick-pick in the
  reader), and the reader shows "From <name>". The NPC is only there while its dialog is up, so the `giver` module records it when
  you accept a quest: the accept dialog (`QUEST_DETAIL`) remembers who is offering which quest, `QUEST_ACCEPTED` commits it (retail
  gives `(index, questID)`, older clients only the index, which is looked up in the log). Kept per quest in the saved variables:
  name, gender (the game's 1 / 2 / 3), creature type, NPC number (from the unit's GUID, `Creature-0-server-instance-zone-NPC-spawn`),
  zone. Capped at 500 quests, oldest dropped.
- **Not recorded:** a quest started from an item (nobody to talk to); the NPC's race (the game gives none); the turn-in NPC (it is
  only known at hand-in, when the quest has left the log). A quest shared by a party member is a player: name kept, no NPC number.
- **UNVERIFIED (the client has to say):** that `UnitName("npc")`, `UnitSex`, `UnitCreatureType` and `UnitGUID` answer for the quest
  giver on this client and what they return; `/qb giver` prints the last thing seen, so one accepted quest settles it.

### The experience bar (v0.15.0)

- **Direction** (Cesar, 2026-10-17: "I want to fold the experience info into the menu on top right", then, offered a bar, text in
  the strip, or a header in the Menu drawer: "let's see how the bar looks, go for it"): the `xp` module draws a thin bar under
  the strip (3 px by default, whole pixels, 360 px wide, right-aligned with the strip): XP in gold on a faint track, the rested
  part as a lighter blue extension (the one cool hue, because it means something different). No numbers on it; hover for level,
  XP / max (percent), to go, rested. It hangs on the strip's frame (`strip:GetFrame`), or in the screen corner if the strip is off.
- **The number** (v0.15.1; Cesar, 2026-10-17, after the first look: "we need the number so its easier to mouse over"): "Lv 8  44%" above
  the bar, right-aligned, 15 px; the frame is the bar and the number together, so the hover area is about 23 px tall instead of 3
  (`/qb xp text on|off`, `textsize <px>`). The percent is floored (never 100% before the level is done).
- **The Menu drawer and the rested percent** (v0.15.2; Cesar, 2026-10-17, from a screenshot: "the menu overlaps with the bar, also we need the
  rested xp in [ ] as a percent if avail"): the drawer used to open at the strip's bottom edge, over the xp row. The xp module reports the
  room it takes (`RowExtent`, announced on the bus topic `xp_layout` when it changes) and the drawer opens below it
  (`AnchorPanel`). The number reads "Lv 8  44%  [14%]": the rested XP as a percent of the level, only when there is some.
- **Blizzard's bottom bar** (`StatusTrackingBarManager`) is faded out by alpha while ours is up (`/qb xp blizzard off` leaves it);
  at the maximum level or with XP gain off our bar hides and Blizzard's comes back, since it also carries reputation and honor,
  which this module does not take over. The overlay's own fading of the same frame in map modes (`bars all`) is unaffected: the
  alpha this module records as "original" is never 0.
- **Not built yet, offered:** "Lv 8" in the strip text; the watched reputation (or honor) in the bar after the maximum level;
  numbers in the Menu drawer. The reputation functions on this client are unchecked.
- **Unverified (the client has to say):** how it looks; `UnitXP`, `UnitXPMax`, `GetXPExhaustion` and the XP events here; that
  hanging under the strip works with the Menu drawer opening over the same place.

### The strip and drawers

- **The corner minimap is retired** and its slot reused. In its place, a one-line text strip (zone,
  coordinates, mail) that also opens Blizzard's full map on click.
- **The server clock** (v0.23.1, *written*; Cesar, 2026-11-09: "add the server clock into our menu"; read as the top-right strip, where the Menu handle lives, and
  not the Menu drawer panel): the realm time from `GetGameTime()` after the coordinates, refreshed once a second, in 12 or 24 hours as the game's own clock
  setting says (the `timeMgrUseMilitaryTime` CVar; 24 hours when unset), in a fixed-width slot so its neighbours do not jitter. The tooltip also gives the local time.
  `/qb strip clock on|off` and a toggle in the settings panel. A dash when the game gives no time or a secret value. *Unverified:* that `GetGameTime()` returns the
  realm time on this client as it does in Blizzard's own clock code, and how it looks in the strip.
- **The Addons button is Blizzard's addon compartment**, re-anchored to the strip so retiring the
  minimap cluster does not take it along. Whether the compartment exists in Forever is *unverified*
  (inferred from the TOC). Old-style round minimap buttons from libraries are **not** covered.
- **The Menu drawer re-anchors Blizzard's own `MicroMenu` and `BagsBar`** into one quiet panel instead of
  recreating them, so alert pulses and bag slots keep working. It moves `MicroMenu`, not its Edit Mode
  container: Blizzard's code lets the micro menu live elsewhere, so there is no container position to
  fight; hooks re-assert our parent and anchor if Blizzard re-parents it. Opens on click, closes on an
  outside click or combat start. The look (font, faint background) was liked; adding and removing bags,
  drag and drop onto bag slots, and the Edit Mode interaction are *unverified*.

## What has been seen working

| area | state |
|---|---|
| Minimap mode: real ground, square, soft edge | seen (2026-10-10) |
| Pins in Minimap mode after the widget was made square | not re-reported |
| Map mode: masked, no flash, centred | seen (2026-10-10) |
| Minimap indoors (real ground kept) | fix written (v0.7.3), not re-reported |
| Camera sideways shift | seen (2026-10-12) |
| Camera zoom-out, crash restore | written |
| Small corner minimap | written (v0.7.5) |
| Action bars hidden in map modes | written, not re-reported |
| Strip, Menu drawer look | seen; bags and Edit Mode behaviour not reported |
| Quest reader, narration | seen (earlier versions) |
| Quest-log duties, reroutes | written |
| Everything in combat | never exercised |

## Open

- **Quest markers on the minimap** are written and not yet played: see The quest areas on the enlarged minimap.
- **Which extra pin kinds** a future custom map shows (flight points, vignettes, points of interest).
- **A new name.** The addon keeps the name `QuestBook` until its first merged release, then is renamed
  (repo name, install folder, whether `/qb` stays as an alias, whether `QuestBookDB` is kept so settings
  carry over).
- **Release cadence**, see [CONTRIBUTING.md](../CONTRIBUTING.md#pipeline-dev-main-releases).

## Things learned the hard way

- A saved setting beats a changed default (Core only fills missing keys). Version your migrations.
- The stub-based smoke tests cannot see a real frame's behaviour. Two builds of "fixes" were wrong until
  a screenshot arrived. Ask for a screenshot and `/qb overlay diag` early.
- A wrong claim in a note or PR gets copied into the next decision. When a claim turns out wrong, say
  so where it was made.
- Read Blizzard's UI source (`github.com/Gethe/wow-ui-source`, branch `forever`) before guessing; it
  settled the mask-registration bug and the quest-log entry points.
- **The action bar plan** (v0.24.0, *written, untested in the client*; Cesar, 2026-11-10: "Can you assign abilities to action bar buttons from the
  configuration?"; 4BI-41). Which ability sits in which button is kept by the game per character, not in any settings file, so the
  `loadout` module carries a plan in our saved settings and applies it out of combat: `/qb bars dump | check | apply | undo`. The plan is
  written by the offline configurator (`dev/elle-config`). Spells are matched by name to the highest rank known. Key bindings and macro
  creation are the next step; the dump already records both.
- **Layout and plan by git pull** (v0.25.0, *written, untested in the client*; Cesar, 2026-11-10: "we need a better way for better
  cadence"; 4BI-41). The first client test of the offline layout cost a logout and two file transfers per change. Now the EllesmereUI
  layout (`data/Layout.lua`) and the button plan (`data/Plan.lua`) ship in the addon folder, generated by `dev/elle-config`, and are
  applied in game: `/qb layout check | apply | undo` writes the layout's values into EllesmereUI's saved settings and reloads the UI;
  `/qb bars apply` reads the plan from the addon folder. A change is then a pull, a reload and one command.
- **The markers module is retired** (v0.26.0; Cesar, 2026-11-11: "we should retire the quest's markers me made. The original intent
  was to avoid rendering the 'blue' zones of the blizzard quest helper in the 'big' minimap. I think that restriction no longer applies
  and we are missing out on functionality"). The client's own quest areas are back on the minimap. Because the old module had
  switched them off through the "Quest POIs" tracking filter and remembered it in saved settings, the overlay switches the filter
  back on once and removes the leftovers. Everything above about `markers` is history.
- **Minimap tracking in the Menu drawer** (v0.27.0, *written, untested in the client*; Cesar, 2026-11-11: "I think we need a section
  on our top right menu for the minimap tracking options"). The game's tracking button lives on the minimap cluster, which the overlay
  hides. The drawer now lists every entry of the game's tracking menu under the micro menu and bags; a click switches it.
  `/qb drawers tracking on|off`.
- **RestedXP Guides, melded** (v0.28.0, *written, untested in the client*; Cesar, 2026-11-11: "Lets take a good look at rested xp addon
  and see if we can meld it to our setup"; 4BI-42). RestedXP stays its own addon. We hand it a theme through the list it reads before
  it starts (`RXPGuides_Themes`, `modules/Guide.lua`), and its settings through `/qb layout apply` (`data/Guide.lua`, generated from
  `dev/elle-config/plans/guide-rxp.js`): the guide window in the upper left, the helper windows under it, quest and gossip automation
  off so the quest text is still heard. `/qb layout` now writes to more than one addon's settings; RestedXP's are an AceDB table, and
  its windows are asked to move after the write because it saves their live places when the UI unloads.

- **The map loop** (v0.28.0, *written, untested in the client*; Cesar, 2026-11-11: "let's explore the idea of rendering on a loop
  (like before) with the first step being a render on top of our HUD, blending with the rest of the UI, and a second more detailed
  being removing our HUD and replacing it with the map"). Rest: the small map inside the HUD. First press: the large local map, a
  circle on the small map's spot, drawn over the HUD, which stays. Second press: the overland map in the same place, and the HUD
  fades (Cesar: "nothing" stays). Third: back. The HUD is EllesmereUI's now, which has no way for another addon to hide it, so its
  frames are found by the names it gives them (`EABBar_`, `ECME_CDMBar_`, `EllesmereUIUnitFrames_`, `EllesmereUIPlayerAuraBars_`
  and three single frames) and only their alpha is changed. Settings: `/qb overlay anchor | sizes | layer | hud`. The reader keeps
  its old place (the offsets).
- **The camera in the map loop** (v0.28.2, *written, untested in the client*; Cesar after the first client test of the loop,
  2026-11-11: "We still zoom to the right when stepping into map mode. lets change that by keeping the char centered but zoom
  progressivly out ... with the overland being the farthest out the camera will allow"). The maps no longer shift the camera
  sideways (`mapShift` off; the quest reader keeps its shift). The local map pulls the camera back a step (`zoomLocal`), the
  overland map as far as it goes (`zoomZone`), and closing restores the player's own zoom. `/qb camera map shift on|off`,
  `/qb camera map zoom <local> <zone>`. Same test: the overland step faded 46 frames but the cooldown icons stayed, so the game's
  own cooldown viewers are faded too; and the Menu drawer's background is nearly opaque so the tracking list reads over the quest
  tracker.
- **Map camera: fixed distances (v0.30.1, Cesar 2026-11-12).** "Character zoom. It needs to be a specific value. I found wierd
  behaviour and I think it has something to do with other camera adjustments form the map itself or other addons like dialogUI."
  The maps now go to absolute camera distances (`mapZoomLocal` 15, `mapZoomZone` 50 = as far as it goes) instead of steps from
  wherever the camera was, and the camera is checked after it stops and corrected (a few times at most; the wheel stays the
  player's). Nothing is corrected while a dialogue is open; it resumes when the dialogue closes. `mapZoomRest` (0 = as before) is
  the distance to return to: `/qb camera map rest <n>|here|off`. Not verified in the client.
- **Hover on the large maps (v0.30.1, Cesar 2026-11-12).** "The bigger minimap and both overland maps should allow tooltips on quest
  objectives and questing areas." Setting `hover` (default on, `/qb overlay hover on|off`): the large local map, the overland
  canvas and its pins answer the pointer resting on them and let every click through (`SetMouseMotionEnabled(true)`,
  `SetMouseClickEnabled(false)`); the small map stays fully click-through. With hover on and the HUD hidden for the overland
  map, the map moves to strata HIGH, because the faded HUD frames still catch the pointer. Cost: while a large map is open,
  the pointer over it does not reach the world (no mouseover of units through the map). Not verified in the client.
- **v0.28.4, RestedXP settings go into the profile in use (4BI-42).** First client test, 2026-11-11: after
  `/qb layout apply`, the check said "RestedXP already in place" while RestedXP still reported the theme "RXP Blue" and its
  window had not moved. So the values written by name into `RXPSettings.profiles` were not in the table RestedXP reads. The
  cause is not confirmed. The write now goes straight into `RXP.settings.profile` when it can be reached (the name stays as
  the fallback), and `/qb guide` prints RestedXP's profile name, whether the table saved under that name is the one in use,
  and the saved place of its window. Not verified in the client.
- **v0.28.5, RestedXP's windows are placed by hand (4BI-42).** Client, 2026-11-11 evening: with v0.28.4 the theme took
  ("QuestBook is the active theme", "the saved table is the one in use"), and Cesar dragged the guide window lower because
  the shipped place sat under the buffs. The shipped guide no longer holds window positions, so `/qb layout apply` leaves
  RestedXP's windows where he puts them. Why the first write (v0.28.0) did not show is still not confirmed.
- **v0.29.0, where the guide is, and asking about it (4BI-42).** Cesar, 2026-11-12: "A way to discuss the guide with you
  through the relay ... get from the guide the step I am on so we can discuss it". `/qb guide step [n]` prints RestedXP's
  active steps (with what is done) and the next n (default 3); `/qb guide ask <question>` sends the question to the relay's
  current chat with that place under it, cut to fit one message. Read from RestedXP's memory at the moment of asking; nothing
  of the guide is stored. Field names come from its source; not verified in the client.
  Same day: with a relay addon that has `WoWAI.RegisterContext` (wow-relay PR no. 24) the place is attached automatically
  under any message sent to the relay (`/ask ...`) when it has changed, so no special command is needed; `/qb guide ask`
  stays for an older relay addon and to force the place into a message.
- **v0.30.0, the guide read aloud, with a control (4BI-42).** Cesar, 2026-11-12: "have the instructions ... read to me while
  questing", "Let's use ElevenLabs for the guide too", "a 'reader control' that can pause/play, skip and disable the reader".
  Every 1.5 s the guide module looks at RestedXP's active steps; one not read yet this session goes to the relay's voice
  helper as a queued reading in the voice slot `guide` (wow-relay PR no. 25: queue, skip, pause, resume), so it waits for a
  quest being read instead of cutting it. A small dark bar (Pause / Skip / Voice on) drives it, as do
  `/qb guide read on|off`, `pause`, `play`, `skip`, `bar on|off|reset`. Pause replays the line from its start (the rig's
  player cannot continue in the middle). The quest text itself is still read by the quest reader's Play. Not verified in
  the client or on the rig.
  Same day: the bar also shows what the voice costs, "41.2k / 100.0k credits · 212 avg": ElevenLabs credits used of the
  account's total and the average of a paid reading this month, from the relay addon's `WoWAI.VoiceUsage` (wow-relay PR
  no. 25). The numbers arrive with whatever the game next reads from the bridge, so they can be minutes behind.
- **v0.30.3, the ready quests set against the rest of the guide (4BI-42).** First client use, 2026-11-12: `/qb guide step`
  and `/qb guide ask` work (step 132 of the 24-27 chapter read correctly). At a level gate with 12 quests ready, the answer
  could not tell whether turning them in was extra experience or experience the guide counts on later. The guide's place
  now carries the experience line and two lists: ready quests the guide turns in at a later step, and ready quests not in
  the rest of the loaded chapter. Not verified in the client.
- **v0.30.4, the reader reads the instructions and the quest (4BI-42).** First client run of the reader, 2026-11-12: "we are
  reading only the part of the instruction of the quest objectives, not the instructions and not the quest text". Cause:
  the guide's plain instruction lines are text-only elements, which RestedXP marks complete from the start, and the reader
  left out everything complete. They are read now; only a real task that is done or skipped is left out. And with the
  reader on, an accepted quest's own text is queued in the giver's voice (`/qb guide quests on|off`, default on); with an
  older relay addon it is only prefetched, as before. Not verified in the client.
- **v0.32.0, sync: the character and the guide written down for planning away from the game (4BI-42).** Cesar,
  2026-11-20: "Can I export the steps and give it to you so we can better plan offline?", "add my bags to the dump so you
  can recommend items to destroy or sell". Two saved tables, apart on purpose. `QuestBookState` is the character (guide
  place, level, experience, money, hearth, quest log with objectives and what is ready, finished quests, bags with vendor
  prices, gear with durability, the bank as last seen); it is rewritten at every unload and holds no guide text, so it can
  travel by itself after each session. `QuestBookGuide` holds each RestedXP chapter that has been loaded, every step with
  every plain value its elements have (copied whole, because the field names are only known from the source); it is paid
  content, exported once per chapter and per imported file, sent by hand, never committed. The imported file is named by
  the two numbers of its header (how many guides, the file's id), which RestedXP keeps in `db.profile.guideLength` and
  `guideId`: other numbers mean a new version. `/qb sync`, `now`, `guide`, `auto on|off`. Not verified in the client.
- **v0.32.1, sync after its first real export (4BI-42).** Cesar's file of 2026-11-20 (Thara, level 35, "35-37 Desolace",
  94 steps, 40 quests, 36 bag items) confirmed the export in the client and showed three defects. Every guide element
  carried `element`, a reference to itself, which doubled the file: left out, with `frame`. No item had a vendor price or
  a kind, and gear had no names: this client has no global `GetItemInfo`, so `C_Item.GetItemInfo` is asked first. The
  imported file's header numbers were not where RestedXP's source suggested (an empty table came out): a chapter is now
  told apart by its own `version` and `guideId`, which is also what decides a re-export. Not verified in the client.
- **v0.33.0, prep: Nibble questions the game (4BI-46).** Cesar, 2026-11-20: "a way for you to 'question' the game for the
  information needed for offline prep of a game session"; "a 'prep state' ... where errors are harmless and we move to 'play
  state' when I am sitting at the rig"; "an away counter will help me keep it alive". Questions arrive through the relay
  addon (`WoWAI.RegisterInbound`, kind `qbask`; wow-relay 4BI-45) and are answered with `WoWAI.SendData("answer", ...)`, in
  parts when long. A fixed question (`q state | bags | quests | skills | recipes [profession [unlearned [from to]]] | bars [macros] | guide a b | items ids | completed ids`) is answered in
  either state. Free Lua (`lua` on the first line) is answered only in prep state, which only `/qb prep on` typed at the
  client switches on (memory only; `/qb prep off` reloads the UI, because such code taints what it touched). Free Lua runs
  in pcall inside a fence: its own environment, the game's reading functions by name (Get / Is / Has / Can / Unit / Num /
  Does / Find / Ready / Are, minus known exceptions), read-only views of the game's and the addons' tables with their
  functions hidden (reading functions of C_ namespaces excepted), copies of string / table / math. The fence is a rule of
  thumb, not a proof, and an endless loop hangs the client. The away counter shows how long the character has been flagged
  away and sends no input. `/qb prep run <lua>` tries the fence from the chat box. Not verified in the client.
- **v0.33.1, prep: answers wait for the relay (4BI-46).** First client test, 2026-11-20: the questions reached the game
  (four of them, delivered at login) and were answered, but every answer was lost: "an answer could not be sent (the bridge
  is not connected)", because at login the relay addon has not heard from the bridge yet. Answers now wait in an outbox,
  are tried again every second, the relay is asked to reconnect (at most every 45 s), and a record is given up after ten
  minutes with a line in the chat. The prep bar and `/qb prep` say how many are waiting. Not verified in the client.
- **v0.33.2, prep asks for its questions (4BI-46).** Client test, 2026-11-20: the round trip works (questions in, answers
  back in Discord), but the relay's signal for a waiting push did not fire, so questions were only picked up at a reload,
  and a reload ends prep: free Lua could never arrive in prep state. While prep is on, QuestBook now asks the relay for
  waiting questions itself (`WoWAI.CheckPush`) every 25 s. Each ask uses one of the relay addon's 200 reply slots per UI
  session, about an hour and a half of prep per reload. Not asked in play state. Not verified in the client.
- **v0.34.0, sync: the state is taken in the world, never at logout (4BI-47).** Found from seven state files posted on
  2026-11-20: a state written at a real logout was hollow (money 0, experience 0, no bags, no gear, no finished quests;
  7.0 KB) and replaced the whole one (21.3 KB) written by a reload in the world. At a real logout the client no longer
  answers these reads and each guarded call quietly gives nil or zero. Now the state is read while in the world and kept
  in memory, refreshed when bags, quests, money, experience, gear or the zone change (at most every 5 s) and once a
  minute; at unload the snapshot in memory is written and the game is not read again; a hollow read (no bags, or no
  experience ceiling) never replaces a whole state, in memory or in the file. Each state says how it was taken (`how`)
  and when it was written (`written`). The realm falls back to `GetNormalizedRealmName` (it was blank). And nothing is read
  or answered in the first 6 s after the UI loads: a read in the first second held 26 of 40 quests, twice; the prep module
  holds questions until then. Not verified in the client.
- **v0.35.0, prep: any chapter of the guide, without opening it (4BI-46).** Cesar, 2026-11-20, preparing the import of
  RestedXP's updated guide from work: "the idea of giving you access to the game was to avoid exactly this type of
  scenarios. I dont want to have to navigate in the game while am at work". The questions saw only the chapter in
  RestedXP's window, and free Lua cannot open another: the fence hides every function of an addon. Two fixed questions,
  answered by the addon itself. `q chapters [all | <from> <to> | <text>]` lists the chapters' heads (name, group,
  `version:guideId`, next chapter, step count when read) and the imported file's two numbers; by default the group of
  the chapter in the window, in level order. `q chapter [<from> <to>] <name>` gives 25 steps of any chapter. A chapter
  RestedXP has not read this session is read by RestedXP's own `FetchGuide`, the call its window makes when a chapter is
  selected; it is not loaded into the window, so the place in the current chapter stays. That read happens only in prep
  state. For a chapter that is not the one in the window the answer claims nothing about done or active
  (`evaluated: false`): RestedXP has not checked it against the character. QuestBook unpacks nothing itself. From
  RestedXP's public source (`main`, 2026-11-20; the pinned addon is v4.11.35). Not verified in the client.
- **v0.35.0, prep: large whole numbers in an answer (4BI-46).** Client, 2026-11-20: a free question listing chapter ids
  came back as "error encode: integer overflow attempting to store 2426870665". The answer writer used `%d`, which this
  client refuses past 2,147,483,647, and RestedXP's guide ids are that large. Such numbers are now written with `%.0f`.
  The offline harness runs a newer Lua whose `%d` takes them, so the test checks the digits, not the client's refusal.
  Not verified in the client.
- **v0.40.0, sync and prep: profession skills (4BI-48).** Cesar, 2026-11-23: "do you have info on Thara's professions? can we
  map a plan for leveling each one while working on the guide?" The state had none. `QuestBookState.skills` is now a list of
  `{ name, id, rank, max, kind }` (`kind` = "primary" or "secondary"), and the fixed question `q skills` answers the same list
  (`known = false` when the client has none of the skill functions). Three ways to ask the game, in this order: `C_SkillInfo`
  (one table per line; the relay addon already reads Forever this way), the classic `GetNumSkillLines` / `GetSkillLineInfo`
  (professions under the "Professions" and "Secondary Skills" headers), the retail `GetProfessions`. A profession is known by
  its vanilla skill id, else by its header. The state is marked for a new read on `SKILL_LINES_CHANGED` and `CHAT_MSG_SKILL`;
  a read that lists no skills keeps the last list (a collapsed header hides its lines in the classic API). The recipes known
  are not read: that needs the profession window open, and the module never opens a window. Not verified in the client: which
  of the three answers there, and whether "Riding" and similar lines under "Secondary Skills" should be listed (they are).
- **v0.41.0, sync and prep: the recipes of a profession (4BI-49).** Cesar, 2026-11-23: "can you also access the recipes I have,
  that way we can make more specific plans"; of two ways he chose the capture at the profession window. (v0.40.0's skills were
  seen in the client that day: Leatherworking 161 of 225, Skinning 230 of 300, Cooking 149 of 225, First Aid 222 of 225,
  Fishing 156 of 225.) The game lists a profession's recipes only while its window is open, and QuestBook never opens a window
  and never crafts. When Cesar opens one (`TRADE_SKILL_SHOW`, and `TRADE_SKILL_LIST_UPDATE` when the list fills), 0.6 s later
  the list is saved as `QuestBookState.recipes[<profession>]` = `{ name, id, at, skill, max, how, partial, count, list }`, each
  recipe `{ name, id, diff, can, mats }` (`diff` orange / yellow / green / grey; `can` = how many from the bags now; `mats` =
  item id and count). It stays until that window is opened again; a read with no recipes never replaces it; it travels with
  every state like the bank does. Two ways to ask: `C_TradeSkillUI` (Forever's window is the modern `Blizzard_Professions`, read
  in the Forever UI source; a linked, guild or NPC window is skipped; without `GetAllRecipeIDs` the filtered list is taken and
  marked partial), else the classic `GetTradeSkill*` globals (a collapsed header marks the list partial; never expanded). The
  fixed question `q recipes` answers a summary and the crafting professions never captured; `q recipes <profession>` answers
  that list (without materials past 100 recipes, to stay under the answer's 20,000 characters). The classic "craft" window
  (enchanting) is not read. Not verified in the client: which way answers, the modern field names, the event names.
- **v0.42.0, sync and prep: the action buttons, macros and key bindings (4BI-50).** Cesar, 2026-11-24: "one thing that worries
  me is losing any of my 'on the fly' assignments of abilities to buttons", then "automate the dump or backup using the qb state
  save at the end of a session and maybe also add a command to read it live". The game keeps the buttons on its servers; the
  only copy was the one `/qb bars dump` made when typed. Now `QuestBookState.bars` = `{ at, buttons, macros, binds }`:
  `buttons` a list of `{ slot, kind, id, name, sub }` for the slots in use (1 to 180), `macros` with their text, `binds` by
  binding name. The reading is the loadout module's (`ReadBars`, split out of `Dump`, which still writes its own copy in the
  same shape as before); sync only calls it. The state is marked for a new read on `ACTIONBAR_SLOT_CHANGED`, `UPDATE_MACROS`
  and `UPDATE_BINDINGS`; a read with no button in use keeps the last copy (the 4BI-47 rule). The fixed question `q bars`
  answers the buttons and bindings with the macros' names; `q bars macros` answers the macros' text (apart, so neither is
  cut). Read only: nothing places, moves or clears a button, and a backup is a record, not a restore (`/qb bars apply` from a
  generated plan is the only way back, never confirmed in the client: 4BI-41). Not measured: how much `bars` adds to the
  state file. Not verified in the client.
- **v0.42.1, data only: Thara's cooldown display as an EllesmereUI layout (4BI-51).** Cesar, 2026-11-24: "let's work on the
  cooldowns and procs display rework. What I have now is adding 0 value". His cooldown manager showed 27 icons at level 37:
  spells with no button, spells with no cooldown, old ranks next to new ones. `data/Layout.lua` now holds: a "press now" row
  whose contents follow the form (Elune's Light and Nature's Grasp always; Enrage and Bash in bear), a second row that shows a
  spell only while it is on cooldown (Feral Charge, Dash, Shadowmeld, Growl), a new bar with the options of a cat fight (Ravage
  in stealth; Rake, Claw; Ferocious Bite and Rip while the game calls them usable), Elune's Light, Rake and Rip first on the
  buffs bar, and every other entry of Blizzard's cooldown list parked on EllesmereUI's hidden bar. It is written by
  `dev/elle-config/emit-cooldowns.js` from `plans/thara-cooldowns.js`, as whole values (a bar's list, one spell's rule), and a
  guard refuses any path that is not cooldown manager data: Cesar asked "how can we make sure that we will not change
  anything?" about his action buttons, which the game keeps and no settings file holds. No addon code changed. EllesmereUI's
  settings were read in its source (3f3d015, version 9.9.3; no licence, nothing copied): spell lists and per-spell rules under
  `spellAssignments.profiles.<profile>.specProfiles.<spec>`, bars and custom spells' rules under the module's profile. The
  spell ids are the ranks Thara had on 2026-11-24, from the game's own cooldown list. Not verified in the client: all of it;
  that EllesmereUI keeps lists written this way through the reload; custom spells (Ravage, Claw, Ferocious Bite), which its own
  dialog says may not work fully; that the game reports a finisher as unusable at 0 combo points; that the installed version
  (the settings say 9.8) has these rules.
  The same release empties the button plan (4BI-50; Cesar, 2026-11-24: "yes empty it"): `data/Plan.lua` comes from
  `plans/none.js`, so `/qb bars apply` places nothing. The level 24 plan would have overwritten the buttons of level 37.
- **v0.43.0, sync and prep: the recipes not learned yet (4BI-52).** Cesar, 2026-11-25: "I need to prepare for higher level LW
  recipies, I think I maxed up the trainer in darnasuss". (v0.41.0's capture was seen in the client: it answers through
  `C_TradeSkillUI`.) The walk of `GetAllRecipeIDs` also passes over recipes not learned; they are now kept apart from the known
  ones, as `recipes[<profession>].unlearned` = a list of `{ name, id, skill, grey, source, sourceType }`, lowest skill first (800
  at most; what is left out is counted in `unlearnedCut`). `source` is `GetRecipeSourceText` without colour codes, on one line,
  cut at 120 characters. `skill` (the skill the recipe needs) has no documented field in the modern recipe info, so it is the
  first of a few likely field names that holds a number, else a number in brackets in the source text; `unlearnedSkillFrom`
  says which. `grey` is `maxTrivialLevel`, the skill at which the recipe stops giving points. One sample (`unlearnedSample`:
  the field names of an unlearned recipe's info and its raw source text) is kept so the first capture in the game shows what
  the client really gives. `q recipes <profession> unlearned [<from> <to>]` answers them: at most 90 in one answer, the range
  on the skill (on `grey` when no skill is known, on the position when neither), `missing` naming what the game did not give.
  The summary and the plain list count them. The classic globals have no unlearned recipes: the field is left out. Still
  never opens a window, crafts or trains. Not verified in the client: that Forever's list holds unlearned recipes at all, and
  every field. A number in brackets in a source text may be something other than the skill; `unlearnedSkillFrom` marks it.
- **v0.44.0, sync: the "bank" was the keyring (4BI-54).** Cesar, 2026-11-27, asking where his Heavy Hides were: "do I have
  some in the bank?" Every state since 2026-11-22 showed a bank of one 32-slot container holding one Workshop Key. The code
  read container -1 and bags 5 and up: the classic client's numbers. Forever's are the modern ones (`Enum.BagIndex` in the
  Forever UI source, build 70450): `Keyring = -1`, `ReagentBag = 5`, and the bank is tabs, `CharacterBankTab_1..9 = 6..14`
  and `AccountBankTab_1..9 = 15..23`, listed by `C_Bank.FetchPurchasedBankTabData`. So the real bank was never read, and
  Nibble reported three times that it held only a key. Now the containers come from the client: with `CharacterBankTab_1` in
  the enum, the purchased character tabs are `bank` and the account tabs `accountBank` (`how = "tabs"`, each tab with its
  name); with `Bank` in the enum (the modern client before tabs), `Bank` and `BankBag_1..7` are `bank` and `Reagentbank` is
  `reagentBank` (`how = "enum"`); with no enum, -1 and 5 .. 4 + `GetNumBankSlots()` as before (`how = "classic"`). The
  keyring (`Enum.BagIndex.Keyring`, else -2) is read with the bags into `keyring` and is never the bank. The bank is read
  only between `BANKFRAME_OPENED` and `BANKFRAME_CLOSED` (and again on `PLAYERBANKSLOTS_CHANGED`, `BANK_TABS_CHANGED`,
  `BAG_UPDATE` while open, debounced): after it closes the client answers with empty containers, which would look like an
  emptied bank. It stays "as last seen" with `at`; a bank never opened has no field, and `q bags` then says so. A `bank`
  stored before v0.44.0 (no `how`) that holds only container -1, on a client whose keyring is -1, is dropped instead of
  carried on. Not verified in the client: that the tab containers answer through `C_Container` while the bank is open, and
  the event names. Not fixed here: the state is one table per account, so another character's login still carries Thara's
  bank and recipes along (seen 2026-11-25; no ticket yet).
- **v0.45.0, sync: every chapter of the guide in one command (4BI-42).** Cesar, 2026-12-02: getting the guide's steps
  through the game was convoluted, because the export covered only the chapter he stood in. `/qb sync guide all` goes
  through every guide RestedXP holds (`RXP.guides`), has RestedXP open each with its own `FetchGuide` (what its "load all
  guides" option does), takes the steps as this character would see them (`ProcessGuideTable`, without making the guide
  current) and stores the chapter; two guides per tick so the game does not freeze. Nothing is decrypted by QuestBook.
  Element fields planning does not use (world coordinates, pin and arrow settings, duplicates) are no longer stored, which
  makes a chapter about a third of its size. `/qb sync guide clear` removes the export from the settings file once it has
  been sent. Not verified in the client: that those two RestedXP calls work from outside, the time it takes, the file size.
