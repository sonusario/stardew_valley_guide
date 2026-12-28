# Stardew Co-op Planner

**Live:** https://sonusario.github.io/stardew_valley_guide/

An installable web app (PWA) for planning a Stardew Valley 1.6 farm with one to four players, from the first parsnip to 100% Perfection. Fan-made; not affiliated with ConcernedApe.

## How it works

It's one page: a flowchart drawn on a timeline (a flowchart and a Gantt chart in one).

- **Lanes** are Town, Farm, Mines, People, Collections and Island. **Columns** are the seasons of years 1 and 2, then Year 3 on and Endgame. Each box spans the stretch of game time you would usually work on it, and the arrows show what has to come first.
- **Tap a box** to see it in the strip below and act on it: *Mark done*, *Bought it* or *Short on gold*, one button per player for per-player goals, or the answer to a question (Bundles or Joja? Farm map? Marry, Krobus or single? How many candles?). Bold boxes are ready; hatched boxes are being saved up for; an orange notch means it is usually done by now.
- **The plan reacts to changes in the game:**
  - **Players 1–4:** shows or hides the cabin and wallet boxes, adds a progress dot per player on per-player boxes, and moves the lane leads (the dots beside each lane name).
  - **Season ‹ ›:** moves the green "now" line. Boxes behind it get flagged, and in winter the Pantry warns that missing crops wait for spring.
  - **Gold dropped:** after an unplanned purchase, every purchase that is due turns to *Saving*. The rest of the plan carries on, and you tap *Have the gold now* when you do.
  - **Choosing a route** hides the other route's boxes. The badge at the bottom left shows where the story is: Settling in, Choosing a route, Restoring, Town restored, Island open, Perfection hunt, Perfection.
- Drag to pan; pinch or Ctrl+scroll to zoom; *Now* jumps back to the current season. Undo is in the header. Progress is saved in the browser.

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
