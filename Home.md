<img width="1584" height="672" alt="image" src="https://github.com/user-attachments/assets/022e8855-f5d8-4329-8ec6-06702ade7b59" />

## Contents

1. [About the mod](#about-the-mod)
2. [Crafting](#crafting)
   - [Small Tent](#small-tent)
   - [Hot air balloon](#hot-air-balloon)
3. [Using the crates](#using-the-crates)
   - [Small Tent crates](#small-tent-crates)
   - [Hot air balloon crate](#hot-air-balloon-crate)
4. [Refuelling and flying the balloon](#refuelling-and-flying-the-balloon)
   - [Refuelling](#refuelling)
   - [Taking off and flying](#taking-off-and-flying)
   - [Landing](#landing)
   - [Passengers and chests](#passengers-and-chests)
   - [When the fuel runs out](#when-the-fuel-runs-out)
5. [Commands](#commands)

## About the mod

Orbis Horizon is an adventure mod. It adds vehicles and camping gear that you craft, set up from a crate and pack away again. Two items exist today, the Small Tent and the hot air balloon. More flying vehicles and more camping gear are planned.

![A deployed Small Tent](https://media.forgecdn.net/attachments/2008/853/deployed_little_tent-png.png)

The Small Tent gives you a bed, a campfire, a stool and a lantern wherever you stop. It is the easier of the two to get, and it needs no recipe.

![A hot air balloon in flight](https://media.forgecdn.net/attachments/2008/862/flying_balloon_external-png.png)

The hot air balloon is a large structure you place with a crate. You fill its burner with fuel, climb into the basket, pull the chain and fly freely, up to 4 passengers included. A deployed balloon or tent is locked, so nobody can break it or build on it by accident.

The mod is still in development and some features have not been tested in game yet. If something behaves differently from what is written here, the game is right and this page needs updating.

## Crafting

Everything is crafted at the basic workbench, in the Tinkering tab. The two items are listed by difficulty, starting with the easiest.

Quantities are balance proposals and may change in a later version.

### Small Tent

The Small Tent needs a tier 1 workbench, so a freshly built one is enough. No recipe has to be learnt.

![Small Tent crate recipe](https://media.forgecdn.net/attachments/2008/824/little_tent_crate_craft-png.png)

| Ingredient | Quantity |
| --- | --- |
| Fibre | 40 |
| Light hide | 10 |
| Stick | 20 |
| Campfire | 1 |
| Crude bed | 1 |

Crafting takes 3 seconds and gives one Small Tent crate. The campfire and the bed are game items that you craft beforehand.

### Hot air balloon

The balloon is the hardest item to get. It needs three things in this order.

1. Buy the recipe from the merchant.
2. Upgrade the basic workbench to tier 3.
3. Craft the burner, then the chain, then the deployment crate, which uses the first two.

#### Step 1, buy the recipe

The Kweebec merchant in the Forgotten Temple sells the item "Recipe: hot air balloon". It costs 10 concentrated life essences. The merchant sells it once per restock, which happens every 3 days.

![The Kweebec merchant selling the balloon recipe](https://media.forgecdn.net/attachments/2008/823/kweebec_merchant_2-png.png)

Hold the recipe item and click once. It teaches the burner, chain and crate recipes at the same time and is used up. If you already know all three, nothing is consumed. Villages sell no such item, only the merchant of the Forgotten Temple does.

Until you have learnt it, the three crafts do not appear in the workbench.

#### Step 2, upgrade the workbench

The three recipes need a basic workbench of tier 3. They cannot be crafted at a lower tier, so upgrade the workbench with the materials the game asks for at each level.

#### Step 3, craft the three parts

Craft them in this order, because the crate needs the burner and the chain.

The burner holds the fuel and takes 3 seconds to craft.

![Burner recipe](https://media.forgecdn.net/attachments/2008/836/balloon_burner_craft-png.png)

| Ingredient | Quantity |
| --- | --- |
| Iron bar | 12 |
| Copper bar | 6 |
| Charcoal | 4 |

The take-off chain takes 1 second to craft.

![Chain recipe](https://media.forgecdn.net/attachments/2008/835/balloon_chain_craft-png.png)

| Ingredient | Quantity |
| --- | --- |
| Iron bar | 2 |

The deployment crate takes 3 seconds to craft.

![Crate recipe](https://media.forgecdn.net/attachments/2008/837/balloon_crate_craft-png.png)

| Ingredient | Quantity |
| --- | --- |
| Hot air balloon burner | 1 |
| Hot air balloon burner chain | 1 |
| Red wool block | 72 |
| White wool block | 50 |
| Hardwood planks | 48 |
| Iron bar | 12 |

## Using the crates

Both crates work the same way. You use the secondary click (usually right click) while holding the crate, and the structure appears in front of you.

### Small Tent crates

There are two crates, the full one and the empty one.

- Aim at the ground a few blocks in front of you and use the secondary click with the full "Small Tent" crate. The tent appears facing you, with its entrance and campfire on your side.
- The tent needs free room. If a tree, a rock or a wall is in the way, a message tells you there is not enough space and the crate is kept.
- Grass and flowers under the tent are simply replaced.
- Once the tent is up, the crate in your hand becomes "Small Tent (empty crate)" in the same inventory slot.
- To pack the tent, aim at it and use the secondary click with the empty crate. The tent disappears and the crate is full again.
- Only the player who set the tent up, or an operator, can pack it.
- Anything left in the campfire drops on the ground when you pack the tent.
- While it stands, the tent cannot be broken and no block can be placed on it. You can still sleep in the bed, sit on the stool and cook on the campfire.

### Hot air balloon crate

- Use the secondary click on the ground with the crate. The balloon appears facing you and the crate is used up.
- It needs a clear area of about 25 x 25 x 40 blocks, so pick an open field.
- The balloon is locked once placed. You cannot break its blocks, and you cannot place blocks on it or inside the basket. You can still open its chests and the burner, sit on the stools, climb the ladder and pull the chain.
- There is currently no way for a regular player to put a balloon back into a crate. An operator can remove one with the despawn command (see [Commands](#commands)) and receives the crate back.

## Refuelling and flying the balloon

### Refuelling

The burner is the pipe above the chain, inside the basket. Open it with the use key to see its slots.

![The burner interface](https://media.forgecdn.net/attachments/2008/838/balloon_burner_interface-png.png)

- The three input slots only accept fuel such as planks, logs, sticks, bark or charcoal. Anything else is refused.
- The output slots are for the charcoal the burner can produce while it burns. You can take it out but not put anything in.
- A flame and a light appear on the burner as soon as it has fuel, and go out when it is empty.
- Nothing burns while the balloon is on the ground.
- Each fuel item lasts a few seconds in flight (about 6 seconds for a plank or a piece of charcoal, 9 for a log, 4 for a stick, 3 for bark). A full stack of planks gives a few minutes of flight.
- Take-off is refused if the burner is empty.

### Taking off and flying

1. Put fuel in the burner.
2. Climb the ladder into the basket.
3. Stand in the middle of the basket and use the chain below the burner.
4. You take off and fly like in creative mode, moving forwards, up and down. Your speed is lower than in normal creative flight.

While you hold the jump key to climb, the flame grows bigger and you hear a flamethrower sound. It goes back to normal when you stop climbing.

A message shows the remaining flight time every 15 seconds, then at 30 and 10 seconds before the end.

At night, the four yellow crystals of the balloon and the burner flame give light in flight.

The balloon stops at the surface of water and other liquids, so it never sinks. Fire does not block it.

### Landing

- Double jump to stop. The balloon is set back down in blocks where you are, on the ground or in the air.
- Once set down, you can walk in the basket, open the chests and the burner, and pull the chain to leave again.
- If the balloon cannot be set down because something is in the way, you stay in flight and a message tells you so.
- If you leave the game during a flight, the balloon is set down where it is, with its contents.
- If the pilot dies, the pilot respawns normally and the balloon comes down by itself, with its passengers still seated.

When the balloon is set down in mid-air, it keeps burning fuel and comes down by itself when the fuel runs out.

### Passengers and chests

- Players standing in the basket when you take off are seated on the four stools and travel with you. They are set down next to their seat when the balloon lands.
- The limit is the pilot plus 4 passengers. With more people on board, take-off is refused.
- Items in the two chests and in the burner are kept during the flight and given back on landing, so there is no need to empty them first.
- Pets and other non-player creatures are not carried.

### When the fuel runs out

You get a message and the flame goes out. The balloon then descends on its own at about 5 blocks per second until it touches the ground, and is set down in blocks. Everybody on board stays seated during the descent. Add fuel to the burner and pull the chain to take off again.

## Commands

Every `/orbishorizon` command is reserved for operators. In single player, the owner of a creative world is an operator. In another world, type `/op self`. On a server, an existing operator uses `/op add <player>`.

Regular players do not need any command. They take off with the chain and land with a double jump.

The commands below are all under `/orbishorizon balloon`.

| Command | What it does |
| --- | --- |
| `takeoff` | Takes off with the balloon you are standing in, like the chain does. |
| `land` | Sets the balloon down where it is, in the direction you are facing. |
| `despawn` (or `remove`) | Removes the nearest balloon within 48 blocks, placed or flying. The contents of the burner and chests drop on the ground, the people on board are set on the ground and you receive a balloon crate. If your inventory is full, the crate drops at your feet. |

The following commands are for testing and fine tuning. You will rarely need them.

| Command | What it does |
| --- | --- |
| `debug` | Shows the positions, fuel level and state of your current flight (in English). |
| `light on`, `off`, `radius:N`, `radius:default` or `show` | Turns the lights of the balloon in flight on or off, or changes their range. Options can be combined with `+`. |
| `passengers mount` or `teleport` | Chooses how passengers are held on the balloon. Teleport is a fallback if mounting looks wrong. |
| `seatpose <options>` | Changes how seated passengers are shown during flight. Applies to the next take-off. |
| `seatheight <y>` | Sets the height of the passenger seats above the floor, in blocks. Applies to the next take-off. |
| `attach on` or `off` | Attaches the balloon display to the pilot or not. Applies to the next take-off. |
| `offset <x> <y> <z>` | Shifts the display of the flight model, in blocks. It is not saved. |
| `model <id>` | Chooses the 3D model used in flight. |
| `spawnmodel <id>` | Shows a still model about 15 blocks in front of you, for tests. |
