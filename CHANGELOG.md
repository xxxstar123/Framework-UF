# Changelog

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
