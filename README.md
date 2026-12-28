# Stardew Co-op Planner

**Live:** https://sonusario.github.io/stardew_valley_guide/

An installable web app (PWA) for planning a Stardew Valley 1.6 farm with one to four players, from the first parsnip to 100% Perfection. Fan-made; not affiliated with ConcernedApe.

## What it does

- **Flowchart.** About 70 goals in six lanes (Town, Farm, Skills & mines, People, Collections, Ginger Island) across eight phases (first week through endgame). Arrows show what unlocks what. Each node is *ready*, *done*, *not yet* or *other route*; per-player goals show a dot for each player.
- **State machine.** The strip under the header shows where the farm is in the story: New farm → Settling in → Choosing a route → Restoring (bundles **or** Joja) → Town restored → Island open → Perfection hunt → Perfection. Each arrow names the event that moves you on. The state is worked out from what you have ticked, and choosing a route switches the other route's nodes off.
- **Next steps.** For the in-game date you enter: the season's bundle crops, festivals, decisions still open, and a short list of what each player could do next. Shared work is handed out by each player's roles (farming, mining, combat, fishing, foraging, socialising); per-player work goes to everyone who hasn't done it.
- **Decisions.** Farm map, shared or separate money, bundles or Joja, and each player's marriage / Krobus / single choice, with pros, cons and a suggestion for the group. Professions are chosen per player on the Players tab.
- **Grandpa & Perfection.** A 21-point Grandpa's evaluation calculator (candles at 4, 8 and 12 points) prefilled from the flowchart, and a Perfection calculator with the real category weights.
- Undo, export/import of the plan as a file (to share with the rest of the farm), offline support, About panel with update check.

Everything is in `index.html`; `sw.js` caches it for offline use.

## Corrections to the summary this was built from

The brief's overview was mostly right. These points were corrected or filled in (checked against the Stardew Valley wiki for 1.6):

1. **The route choice isn't made "early in Spring".** The Community Center opens from Spring 5 (walk into town from the bus stop before 1pm), but there is no deadline. You stay on the bundle route until somebody buys a Joja membership, and that closes the bundles for good.
2. **The Joja route also clears the Glittering Boulder** (panning). Full cost: 5,000g membership + 135,000g of projects = 140,000g, plus 500,000g if you want the Movie Theater.
3. **Joja costs Grandpa points.** Completing the Community Center (1) and its ceremony (2) are 3 of Grandpa's 21 points. Four candles need 12, so Joja players can still get them.
4. **Grandpa scores more than four things.** Earnings (up to 7 points), skill totals, museum, Master Angler, Full Shipment, marriage with house upgrades, friendships, pet, Community Center, Skull Key and Rusty Key. If you fall short, a Diamond on the shrine gets you judged again later.
5. **Ginger Island doesn't just open.** After the town is restored, Willy writes; repairing his boat takes 200 Hardwood, 5 Battery Packs and 5 Iridium Bars.
6. **Perfection details.** You ship every *crop and forage* item (the Items Shipped collection), not every item. "Maxing all friendships" means 8 hearts for bachelors and bachelorettes you aren't dating and 10 for everyone else. The list also needs all 12 Adventurer's Guild eradication goals, all 7 Stardrops, every skill at 10, and 130 Golden Walnuts (100 opens Qi's Walnut Room). Weights: shipping 15, friends 11, Gold Clock 10, monsters 10, Stardrops 10, cooking 10, crafting 10, fish 10, skills 5, walnuts 5, obelisks 4.
7. **Museum.** 60 donations give the Rusty Key to the Sewers.
8. **Skull Cavern** needs the Skull Key from floor 120 of the Mines, and the bus to the desert.
9. **1.6 added the Mastery Cave.** Once all five skills are at 10, extra XP earns mastery perks.
10. **Co-op limits.** 1.6 allows up to 8 players on PC (consoles 4). This planner stops at four, as asked. Skills, friendships, tools, houses and Stardrops are per player; bundles, museum, mine floors and walnuts are shared.
