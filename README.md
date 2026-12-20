# QuestLedger Pro Lite

Interactive browser playground for **QuestLedger Pro**, a zero-dependency pure-C# quest, multi-stage objective, branching outcome, and journal/tracker engine for Unity 2021.3 LTS, 2022.3 LTS, and Unity 6.

This site runs a JavaScript port of the QuestLedger engine with byte-identical JSON export parity with the C# runtime.

## Try it
Open `index.html` (or the GitHub Pages site once enabled) and:
- Accept quests, simulate kills, pickups, flags, and timer ticks
- Make branching choices (Spare vs Defeat) and see follow-up quests unlock
- Pin quests to the HUD tracker and claim rewards once
- Run the prerequisite graph validator, including a circular-dependency demo
- Export/restore deterministic JSON snapshots and export RFC 4180 CSV

## Get the Unity package
[QuestLedger Pro on Gumroad — $6.99](https://wuyoung.gumroad.com/l/questledger-pro)

## Honest Technical Scope
QuestLedger Pro includes the pure-C# runtime engine, the 5-tab Editor Studio, and an OnGUI demo. UI prefabs, 3D waypoints/compass arrows, dialogue UI, and disk/cloud save I/O are brought by your project.
