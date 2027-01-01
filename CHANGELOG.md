# Changelog

## 3.0.1

- **Build 301 at a glance**: pet frames with their own options (party and raid), raid pets for the first time, the spell's icon beside every click-casting binding, and Framework Unitframes is now the one Framework addon.

- New: **Pets...** (Party or Raid > Group Layout, the button on the Sorting box's title line). The party pets used to be one Show Pets tick, always the party's size and always beside the column. Now: **Same size as main** off gives the pets their own Width and Height; **Pet Side** puts them right or left of a column (below or above a row) - by default they stay where they always were; **Detached** gives them a frame of their own that you drag in Edit Mode (it starts beside the party); **Show Solo Pet** shows your pet while you are not in a group; **Show debuffs on pets** and **Show highlight debuffs on pets** (both on) take those off the pet frames only. The Show Pets tick on the Sorting box is the same setting and stays.

- New: **raid pets** (Raid > Group Layout > Pets... > Show Raid Pets, off by default). Up to 20 raid pets in a frame of their own, 5 per column, with every raid widget and indicator. Open Edit Mode and drag the Raid Pets box to place them; until then they sit beside the raid frames. They share the pet size and debuff ticks above.

- New: **click casting shows the spell's icon** (Healer tab > Click Casting). Every binding set to Spell shows the spell's icon at the left of its ID box, so you can see what is bound without reading numbers; a spell this character does not have shows a question mark.

- Change: **one Framework addon**. Framework Unitframes (build 3) now installs as `Framework` with `/fw`, in place of the 2.x addon and of the separate test copy. Your build 3 settings come with it: your profiles, party / raid layouts, indicators and click-casting bindings are the same after the switch.

## 3.0.0 (beta)

- Beta: build 3 of Framework. Back up your settings before trying a beta.
- New: party and raid frames, off until you switch them on (Unit Frames > Party / Raid), with Edit Mode boxes and a preview even when you are alone.
- New: Healer tab - party / raid indicators, cooldown lanes, Missing Buffs, Targeted Spells and Placed Buffs.
- New: click casting on every unit frame, with a spell picker for your class.
- New: Profile Situations - switch profile by group size (party, dungeon, raid sizes).
- New: Spotlight - up to 15 extra raid frames for chosen players.
- New: a new look for the options window, plus a Window Scale slider.
- New: Elite Icon on the target frame (off by default), Status Icon sets and three more Border / Glow styles.
- Fixed: Show duration text at < 75%, < 50% and < 25% now works.
- Fixed: the target's level colour matches the game's own.
- /reload is enough.

## 2.4.6

- New: **Ready & Pull** on the Misc tab (Tools box, off by default) - a small two-button widget for group leaders and raid assists. The Ready button starts a ready check and then shows a live count of who has answered on a draining bar; right-click it for a role check instead. The Pull button starts the game's own countdown, the one everyone in the group sees and hears, and right-click cancels it. The widget only appears while you are in a group and hold lead or assist, and it hides itself again the moment you lose it.
- New: the Pull button also follows a countdown somebody else starts, so it reads the same numbers the rest of the group is watching. A battleground gate timer or a Mythic+ key countdown no longer drives it.
- New: position Ready & Pull by dragging it in Edit Mode, and click it there to set how many seconds the pull counts down from. The Misc tab keeps only its Enabled tick.

## 2.4.5

- Changed: the Misc tab is laid out in two columns. Battle Res Tracker sits next to Raid Marks, Missing Raid Buffs next to the Raid Frame Manager, and General runs along the bottom. Boxes in the same row start and end together, the Battle Res box no longer has a wide empty strip in it, and the options window stays the same height when you open the tab.
- Changed: the Battle Res size slider moved out of the Misc tab into the Battle Res options popup you get by clicking it in Edit Mode. Your saved size is untouched and dragging the slider resizes the tracker while you watch.
- Changed: the tick inside a Misc tab box now reads Enabled instead of repeating the box title.
- Changed: Options UI Accent Color and its colour swatch moved into the Misc tab's General box, next to Window Scale and Options UI Font Size.
- Changed: the Framework UI Scale, Strata & Font box is one row now - Scale, Strata, Use Game Font and Show Minimap Button side by side - instead of a tall box with a dead strip under it.
- Fixed: option tooltips wrap instead of running across the whole screen in one line.
- Fixed: Health Loss and Health Bar colour gradients were stuck in combat and only moved again when the fight ended. They now follow your health the whole time. A dead unit still keeps the class colour in the class-colour threshold modes.
- Changed: the three threshold choices in Health Loss Color and Health Bar Color now say what they do - Colors 1-2-3, Full / Low: Class Color and Full / Low: Class Dark - instead of A, B and C. Your choice is unchanged.

## 2.4.4

- Fixed: Edit Mode options now open again when you click any Edit Mode element (Battle Res, Combat Timer, Raid Marks, Missing Raid Buffs and the unit frames) - clicking a box did nothing in 2.4.3.
- New: Preview features: All and None buttons on the popout's title row, left of the close button. All ticks every feature, None unticks every one, and the live preview follows at once.

## 2.4.3

Fixed: Missing Raid Buffs: clicking its box in Edit Mode now opens its options popup with the per-buff ticks, Show count, Direction and Icon Size. The Misc tab keeps just Enabled. Changes apply at once, and still wait for combat to end.

## 2.4.2

Fixed: Raid Marks: clicking its box in Edit Mode now opens its options popup, and the Mode dropdown lives there instead of in the Misc tab. The Misc tab keeps Enabled and Show when solo. Mode changes apply at once, and still wait for combat to end.

## 2.4.1

New: Raid Target Marks and World Markers tool on the Misc tab - place /tm target marks and world markers from secure buttons. Needs a full restart, not just /reload, to show up.

## 2.4.0

- Fixed: raid target mark icons on unit frames no longer error when the game protects the mark value in combat. Marks keep showing, and the Edit Mode preview is unchanged.

## 2.3.9

- New: Misc tab > Changelog: a button opens the full changelog, newest first, in a movable window. Drag its title bar to move it, and close it with Escape or the Close button.

## 2.3.8

- Fixed: Missing Raid Buffs now shows inside dungeons and raids while you are out of combat. It stays hidden in combat, during boss encounters, throughout a Mythic+ run and in battlegrounds.

## 2.3.7

- Changed: aura Sort now defaults to "Duration" (pure time left, soonest first). The two time entries were also renamed: "Duration" is the plain time sort, "Mine first" is the game's order that puts your own and priority auras in front and sorts by time inside each block. Frames you already have keep their current sort; pick "Duration" if your icons were not in time order.

## 2.3.6

- New: Missing Raid Buffs now works on Forever too. It tracks the four Vanilla group buffs there (Power Word: Fortitude, Mark of the Wild, Arcane Intellect, Battle Shout); the retail list is unchanged. Still off by default, same options.

## 2.3.5

- Changed: lower memory use. The options window builds its pages when you first open them, the old Lua aura icons are no longer built where Blizzard's own aura containers are used, profile backups are stored compressed, and the aura alias list is loaded only when a custom spell ID needs it (new companion folder Framework_Aliases; keep it next to Framework). Nothing in your settings changes.
- Fixed: after Reset All on the Bars tab the Auras icon options now refresh at once.

This update adds a companion folder (Framework_Aliases). Restart the game once after updating so it loads; /reload is not enough.

## 2.3.4

- New: Missing Raid Buffs (Misc tab, off by default). Shows an icon for each group buff someone is missing (Fortitude, Mark of the Wild, Skyfury, Arcane Intellect, Battle Shout, Blessing of the Bronze) when the group has a class that can give it. Options: per-buff ticks, direction, icon size, count, movable. Checked out of combat only.

## 2.3.3

- New: TargetTarget option "Disable while solo" (next to the Enabled tick). Ticked, the ToT frame is turned off while you are not in a group and comes back when you join one. Off by default.

## 2.3.2

- Fixed: Edit Mode live preview now really hides what you untick in Preview features, including the texts, the power bar and the class bar. An unticked power bar leaves its empty space on the frame. Your frames outside Edit Mode are unchanged.

## 2.3.1

- New: **Color by difficulty (hostile)** checkbox on the Level text page (off by default). When on, the level of a unit you can attack takes the game's difficulty colour against your own level (grey, green, yellow, orange, red), and it updates when you level up. Friendly players and NPCs, your own frame and pets, and enemies whose level is hidden or unknown (??) keep the Color dropdown's colour (Class Color or Custom Color). The Color dropdown itself is unchanged.
- Fixed: Level text showed ?? for some players (level 60) that the game reports through UnitLevel; it now falls back to UnitLevel.

## 2.3.0

- New: **Hide my own** on the debuffs' Midnight Aura Engine box (next to Non-player only): hides only the debuffs you cast. Debuffs from other players (an enemy Warlock's DoTs on your target) and from NPCs / bosses stay. Works on its own or together with Non-player only. Off by default.
- Fixed: the **Non-player only** tooltip said "Only auras not cast by you or your pet", but the option hides auras cast by any player or pet (yours and other players'); NPC / boss auras stay. The option itself works as before; only its tooltip changed.

## 2.2.9

- Change: the Combat Timer's position now has its own Edit Mode box, like the Battle Res Tracker: drag it where you want, or click it to pick what it is anchored to, the anchor point and the X / Y offsets. These controls are gone from the Misc tab's Combat Timer box, which keeps its look options (Enabled, Reset on Boss, Hide Out of Combat, Keep Time, Shadow, Prefix, Suffix, Color, Font, Outline, Size). Your saved Combat Timer position is kept.

## 2.2.8

- Fixed: the Totems widget could throw a protected-function error (ADDON_ACTION_BLOCKED) in combat when a totem icon appeared or went away. The right-click cancel button no longer sits inside the totem icon; it is laid over it from outside, so the icons can show and hide in combat again. Right-click to cancel a totem works as before.

## 2.2.7

- Fixed: Raid Frame Manager in "Show on Hover" mode now fades the way AutoHideUI does: only the manager itself gets an alpha, a ticker reads the mouse over the panel and its arrow, and nothing is hooked on its child frames or on Blizzard's collapse / expand functions, so clicking the arrow to open and collapse is plain Blizzard code. The panel body can no longer end up blank or stuck.
- Change: Misc tab: the Battle Res Tracker box is one row (Enabled, Size); its anchor, point and offset controls are gone because Edit Mode already has them. The Hide tooltip in combat tick no longer crowds the Window Scale slider, and the Combat Timer box is full height again.

## 2.2.6

- Fixed: Raid Frame Manager in "Show on Hover" mode now fades the way AutoHideUI does: only the manager itself gets an alpha, a ticker reads the mouse over the panel and its arrow, and nothing is hooked on its child frames or on Blizzard's collapse / expand functions, so clicking the arrow to open and collapse is plain Blizzard code.
- Change: Misc tab: the Battle Res Tracker box is one row (Enabled, Size); its anchor, point and offset controls are gone because Edit Mode already has them. The Hide tooltip in combat tick no longer crowds the Window Scale slider, and the Combat Timer box is full height again.
- New: Misc tab > General: "Hide tooltip in combat" hides the unit frame tooltip (and the Blizzard-engine aura icon tooltips) while you are in combat. It is the saved setting that had no checkbox until now.

## 2.2.5

- New: right-click a totem icon to cancel the totem (needs Show Tooltip on for the totem icons; a secure button over the icon does it, because DestroyTotem is protected; the totem slot is read out of combat only).
- Change: the window headers show the addon logo instead of the orange square.

## 2.2.4

- Options window: every page fills the window down to the bottom bar (no empty gap), and switching sections inside a tab no longer changes the window height.
- A bigger Options UI Font Size no longer cuts or crowds text: unit buttons size to their names, labels above sliders and dropdowns grow downwards, the widget list and dropdowns show their whole text, Battle Res Tracker labels sit inside their box, and Global Style labels can no longer hide behind their box.
- Spacing: a row under a slider no longer touches the slider's numbers, and the Profile per Spec box fits all four dropdowns.
- Polish and wording: the aura Sort entry "Blizzard default" now reads "Default", the exclusive filter boxes drop the " - Blizzard" ending, Profile Situations spec buttons show the spec icon only (name in the tooltip), the Aura Engine box lost its empty band, small gaps on Global Style.
- Your profiles and settings are unchanged.

## 2.2.3

- Change: new buff and debuff icons no longer fade in; they appear at once. This should also stop the icons on the player and target frames blinking when you change target or when combat ends.
- Fix: switching from one target to another refreshes the target frame once instead of repeating the full refresh half a second later.
- Fixed: the Unit Frames and Colors options pages could show an empty page.
- Interface: added 12.1.7 (120107) so the game no longer marks the addon out of date.

## 2.2.2

- **New options look ("Obsidian Slate")**: the options window is flat and dark with calm colours (no stone texture, no gold, no Blizzard button art) and one accent colour that follows your class (softened class colours). A header strip (FRAMEWORK, version, active profile, close), **one row of tabs** under it (Profiles, Unit Frames, Colors, Global Style, Misc; the window opens on Profiles the first time after a login or /reload) and a bottom bar (Reset Window, **Edit Mode**: the one Edit Mode button) with a **resize grip** in the corner that scales the window (60 % to 150 %, never past the screen; saved for the account). The window is a portrait rectangle of about 640 x 700. **/fw resetwindow** puts its size and place back; a damaged saved place opens it centred.
- **Window size**: the window opens at 100 % (the game's UI scale, as in 2.2.1) on every screen. A tall tab (the Size & Copy drawer) only shrinks it as far as the screen needs. The new **Window Scale** slider on the **Misc** tab (60 % to 150 %) and the resize grip change the same saved size and follow each other; both sliders apply when you let go. **Reset Window** and `/fw resetwindow` put it back to 100 %. **Options UI Font Size** moved from Global Style to the Misc tab, next to it (same setting, same range). Box and control borders are always exactly 1 screen pixel thick, at any window size.
- Alignment: one spacing system for the whole window (box padding, gaps, control heights), labels the same distance above dropdowns, sliders and edit boxes, sliders centred in their row, checkboxes centred on the control beside them, boxes of a page ending on the same right edge, an even header strip.
- All controls are restyled: checkboxes (accent fill), sliders (accent thumb and fill, value box, min / max), edit boxes, dropdowns (the list follows the window's size), buttons, colour swatches, list rows, popups and scroll bars. Option sections are boxes with their small title above the box.
- **Global Style > Options UI Accent Color**: Class Color (default), any of the 13 class colours, or Custom; it applies at once, no reload, and is saved for the account. A saved "Class Color" used to mean Blizzard gold and now means your class colour; a damaged saved value falls back to the class colour.
- **Unit Frames**: a row of the units (Player, Target, ToT, Focus, Pet, Boss), the unit bar, then a row of the unit's sections (Widgets, Bar Style, Fader, Visibility) with the chosen section under it.
- **Profiles**: the Profile row (profile, New, Copy, Rename, Delete, Import, Export) across the top, then two columns of boxes: Profile per Spec, Copy Profile From, Backups | Profile Situations, **Hide Blizzard Frames** (the boxes are right in the tab now, no popup; they show what is saved); the page fits without scrolling. The old Blizzard Frames button, its popup and its first-run help tip are gone. **Use Scaling** and **Dummy Anchors** moved to a General box on the **Misc** tab.
- Edit Mode: the panel (same height) and its Live preview checklist have the flat look, the grid options in a box. The grid's centre lines and the cast bar / power bar boxes use the accent colour instead of gold (an accent close to the blue unit boxes uses a soft rose for those boxes).
- Edit Mode with the options window open: the Edit Mode panel and its positioning popups use the options window's size while it is open (otherwise 100 % as before). When there is no room beside the window (an enlarged window on a narrow screen), the window moves to the nearer screen edge and shrinks just enough, also when you switch tabs meanwhile (only for Edit Mode: ending it brings back your window size), so the panel and the popups never cover it.
- A window place saved by 2.2.1 or older is reset once (the window has a new shape and an old place near a screen edge would hide its header); drag it where you want it again.
- The Battle Res bar uses the accent colour (it was gold) and follows an accent change at once. Tooltip highlight words use the accent colour; the minimap tooltip title and hints are no longer gold.

## 2.2.1

- Retail blacklist presets: Deserter (new ID), Mark of the Wild, resource auras Maelstrom Weapon / Void Metamorphosis / Collapsing Star.

## 2.2.0

Version bump. Rolls up 2.1.10:

- Forever: blacklist presets now list spells that exist on Forever. New Forever-only groups for buffs (class raid buffs, paladin blessings including the Greater ones, armors / shields, utility buffs including the battleground Preparation buff, food / drink / elixirs) and debuffs (Resurrection / Ghost, Forbearance / Weakened Soul, Recently Bandaged, Honorless Target, Dazed, Sated); one entry covers every rank of a spell. On your own, party and raid frames the game only lets the addon hide some debuffs, so the debuff presets mainly work on enemy target frames. Retail presets are unchanged.

## 2.1.9

- Fix: frames anchored to another addon's frame (Anchor To > Existing Frame, or Essential Cooldowns) now find it after login / reload without toggling the option. Some addons create their frame a few seconds after login; Framework now keeps looking for it for up to a minute after login or a loading screen (once a second, and when an addon loads or combat ends) and anchors as soon as the frame is there. The Battle Res tracker does the same. If that frame never appears, nothing changes: your frame stays at its normal screen position, as before.

## 2.1.8

- Debuff type border is back to 1 px (it follows the border size setting again); 2.1.3 had made it 2 px. The dispel-type corner symbol from 2.1.7 is unchanged.

## 2.1.7

- Debuff icons show the small dispel-type symbol in the top-right corner again, like the game's default debuff frames: every debuff that has a dispel type (Magic, Curse, Disease, Poison, Bleed) gets its symbol on top of the coloured type border, whether or not you can dispel it. Debuffs without a type get only the border. The options preview shows the same symbol.
- This replaces the 2.1.3 version, which put the symbol only on debuffs you can dispel and needed the split that hid debuffs (removed in 2.1.6). The debuffs stay in one list.

## 2.1.6

- Fix: with Show Type Border on, player and target debuff icons were missing (only the dispel overlay showed) since 2.1.3. Debuffs show again, with the 2 px type border (typeless debuffs in the "none" colour).
- Removed: the corner dispel icon that 2.1.3 added to debuffs you can dispel. It needed a split that hid the debuffs, and the game does not tell the addon per icon whether you can dispel it. Debuffs are no longer listed dispellable-first. The chosen dispel style works as before 2.1.3 (Border = coloured edges, symbol sets = symbol), and the Dispels widget still highlights debuffs you can dispel.

## 2.1.5

- Fix: the Duration Font anchor point, X / Y offset and alignment of buffs and debuffs now work. They were reset to Center / 0 / 0 on every update, in the real auras as well as in the preview.

## 2.1.4

- Aura previews: changing the stack or duration font options (anchor point, X / Y offset, font, outline, size, shadow, colour) now updates the open preview at once; before, it only showed after reselecting the widget.

## 2.1.3

Debuff type borders on aura icons (Show Type Border): every debuff now shows a 2 px border coloured by its type from the Debuff Type Color table, typeless debuffs included (in the table's "none" colour, as the options preview shows). Debuffs you can dispel additionally get the dispel look: with the Border style the dispel icon in the corner, with the other styles the chosen Blizzard border / icon or symbol set; debuffs you cannot dispel show the plain type border. The game decides "can dispel" itself, so this works in combat. Dispellable debuffs are listed first.

## 2.1.2

- Aura previews (options menu and Edit Mode): the duration text now counts down 10 to 1 with the swipe and restarts, like the real aura text; it was stuck at 10.

## 2.1.1

- Fix: secret names (enemies in Mythic+ and raids) are shortened again by the name widget's length limit and the name length tags (`[name:short]` ...). The byte cut from 2.0.10 did not work in the game: it showed the full name.
- In a mixed custom text like `[name:short] - [perhp:short]` only the name is shortened now; the rest of the text stays whole.
- New `/fw namecut width|gradient|clip` picks how the game shortens a secret name (default `width`). With no argument it shows the current way and a line about the target's name to paste in a bug report.

## 2.1.0

Version bump. Rolls up 2.0.7 to 2.0.10: secret names are cut for real by the name length tags and the name widget (also inside mixed texts), the options window title shows the version, and a failing text clip can no longer break a unit frame.

## 2.0.10

- Name length tags (`[name:short]` ...) and the name widget's length limit now cut a secret name for real, also inside a mixed text like `[name:short] - [level]`. The cut counts bytes (exact for Latin names; a name in another script keeps fewer characters). If the game refuses it, the old whole-text clip is used as the fallback.

## 2.0.9

- A problem while clipping a secret name can no longer break the unit frame: the text falls back to the plain width cut.

## 2.0.8

- Fix: Lua error spam (`SetTextClip`) on texts showing a secret name, introduced in 2.0.7. The clip window now uses the text's saved anchor instead of reading it back from the game.

## 2.0.7

- Name length tags (`[name:short]`, `[target:medium]`, `[name:abbrev:long]` ...) work again on secret names (12.1): the text is clipped by width to the tag's length instead of showing the whole name. A text mixing a length tag with other tags is clipped as one piece.
- The options window title shows the installed version.

## 2.0.6

- Four new status bar textures (**FW Gloss**, **FW Glass**, **FW Stripes**, **FW Soft**); new installs use FW Gloss by default, existing settings are kept.

## 2.0.5

- Naming cleanup: no other addon's name remains anywhere in the code, tests, docs or tools (renamed to FW).

## 2.0.4

- Aura previews (options menu and Edit Mode live preview): the stack and duration text are styled straight from the saved font options.

## 2.0.3

- Battle Res tracker in Edit Mode: its own box with the unit-frame anchoring options (anchor to a frame, anchor points, offsets, custom frame name), guarded against bad or missing anchor targets.
- Live preview feature checklist ("Preview features" in the Edit Mode panel), saved per account.

## 2.0.2

- Battle Res box: semi-transparent background and taller so it covers the text.

## 2.0.1

- Added top-level **Misc** tab (`/fw misc`) with **Combat Timer**, **Battle Res Tracker** (tight text-fitting box, transparent background with 1px border, white text with green/red charges, dungeon & raid instance display, and **Anchor Frame To** unitframe chooser), and **Raid Frame Manager (`CompactRaidFrameManager`) Visibility** (`Show`, `Show on Hover`, `Permanently Hide`).
- Added custom texture pickers (`LibSharedMedia-3.0`) in **Global Style -> Unit Button Style** (`/fw appearance`) for **Shield Absorb**, **Heal Absorb**, and **Max HP Reduction by Debuffs**.
- Added **Max Health Reduction by Debuffs** reverse-fill bar segment on unit health bars.
- Added **Profile Import / Export** (`!FW:<ver>:PROFILE:<name>!`) with Overwrite / Create New and **Per-Spec Profile Situations** (`Dungeon`, `Raid Normal/HC 25M`, `Raid Mythic`, `Raid 40 Man`) with individual on/off checkboxes in the **Profiles** tab.
- Fixed Totem duration text yellow blinking out of combat.


## 2.0.0 (2026-11-26)

- **New `Misc` Tab & Built-in Combat Timer (`/fw misc`):**
  - Added a standalone **Combat Timer** under the new top-level **Misc** tab (next to **Global Style**).
  - Added **Anchor Frame To** chooser so the Combat Timer can sit on screen or attach directly to any unit frame (**Player**, **Target**, **Focus**, **Pet**, **TargetTarget**, **Boss 1**) with anchor point and X/Y offset sliders.
  - Includes **Reset on Boss**, **Hide Out of Combat**, **Keep Time on Leave Combat**, custom **Prefix / Suffix** brackets, **Custom** or **Class Color**, and font/size/outline/shadow controls.
- **Profiles Tab — Import / Export & Per-Spec Dungeon/Raid Situations (`/fw profiles`):**
  - Added one-click **Profile Import & Export** with **Overwrite Current** and **Create New Profile** options.
  - Added **Per-Spec Profile Situations**: each specialization has its own tickable situation overrides for **Dungeon**, **Raid Normal/HC 25M**, **Raid Mythic**, and **Raid 40 Man**.
- **Totems & Aura Countdown Colors:**
  - Fixed Totems countdown text blinking yellow when leaving combat or updating active totems.
  - Buff, Debuff, and Totem countdown numbers smoothly shift from green to yellow (at 50% time remaining) and red (under 3 seconds) in both Retail and WoW Forever.
- **Blizzard-Style Options Window (`/fw`):**
  - Clean 5-tab layout (**Unit Frames**, **Colors**, **Profiles**, **Global Style**, **Misc**) + **Edit Mode** button.
  - 23 modular widgets organized under **BARS**, **AURAS**, **TEXTS**, and **ICONS & MISC** with live preview.