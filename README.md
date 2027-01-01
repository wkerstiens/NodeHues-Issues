# NodeHues: issues and feedback

Public issue tracker for **NodeHues**, a World of Warcraft addon (Retail and WoW Forever)
that gives every herb, ore and fishing pool its own color.

This repository holds no source code. It exists so bug reports and suggestions
have one place to live.

## Install

Get the addon from [CurseForge](https://www.curseforge.com/projects/1925622), or unzip it into
`World of Warcraft/_retail_/Interface/AddOns/` (`_forever_` for WoW Forever) so the folder is `AddOns/NodeHues`.
Then restart the game.

## Using it

- Walk up to an herb or ore and it gets a glowing ring in its color, with its name above it.
- Nodes you get close to or gather are remembered and shown on the minimap and the world map.
- `/nh` (or `/nodehues`, or the addon list button next to the minimap) opens the color key and options.
- Shift-right-click a pin on the world map to remove it.

Things worth knowing:

- The maps start empty and fill in as you play. If you have GatherMate2 and GatherMate2_Data installed, their known spawn points also show on the minimap as small colored shapes.
- The live tracking dots on the minimap can't be recolored. The game no longer tells addons what they are.
- Pins can't show in dungeons and raids, where the game gives addons no position.
- Rich, Lush, Seam and similar versions of a node use the color of the basic one.
- Node names are recognized in English only.

## Posting an issue

1. [Search the existing issues](../../issues) first; yours may already be there.
2. [Open a new issue](../../issues/new/choose) and pick *Bug report* or *Suggestion*.
3. Include, as far as you can:
   - what you expected and what happened instead
   - the addon version (the AddOns list on the character-select screen)
   - Retail or WoW Forever, the zone, and the exact name of the node
   - any other map, minimap or nameplate addons you use
   - any Lua error text (an addon such as BugSack makes these easy to copy)
   - a screenshot, if it is a display problem
