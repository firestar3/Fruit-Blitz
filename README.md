# Fruit Blitz

[Play Fruit Blitz](https://firestar3.github.io/Fruit-Blitz/) · [Field manual](Field%20Manual.md) · [7v7 tier list](https://firestar3.github.io/Fruit-Blitz/7v7-Tier-list.html)

Draft a team and aim your moves on a shared battlefield. Both teams act at once. Standard matches use five fruits with two starters.

## Mutations

Each team can choose one secret Mutation below its lineup or skip it. Choose Apple’s violet diamond or Orange’s red drop. Tap the selected card again to clear it. A gold crown marks a separate Ultimate slot.

Turn off **Settings → Mutations** to play with regular Apple and Orange. All Ultimates remain available. The online host controls this rule for both players.

**[Black Diamond Apple](Field%20Manual.md#black-diamond-apple)** transforms when Apple starts an active turn below 60 HP. Speed and physical damage double, walking range rises by 50% and Blaze Rush refreshes and heals 45 HP on contact. Apple can’t switch out and shatters after its third active turn, even at full health. Regular Apple keeps its original Rotten Core.

**[Blood Orange](Field%20Manual.md#blood-orange)** transforms after five turns on the field.

Blood Orange takes **2× incoming damage** and loses **30 HP to Bloodlust** at the end of each active turn. Neither move costs HP. Blood Moon strikes a 350-unit radius for 60 power after two seconds and restores **20 HP per direct knockout** before Bloodlust. Transfusion heals one ally for up to 90 HP. [Read the transformation rules](Field%20Manual.md#blood-orange).

In Vs CPU, Local 1v1 and CPU vs CPU, the first eligible fruit gets the crown automatically. Tap the selected Ultimate to unequip it, or select another to move the crown. Each team chooses its Mutation separately from its Ultimate.

## Competitive Draft

Turn on **Competitive** in Draft vs CPU or the online host settings for a best-of-three series in 5v5 or 7v7. Every round has a fresh draft and one fruit ban per player. Maps rotate through the enabled pool. Each Ultimate activated by either side is locked for the rest of the series. Its fruit stays draftable. [Read the series rules](Field%20Manual.md#competitive-draft).

## Battlefields

Open **Settings → Battlefields** to choose from Orchard, Coconut Cove, Frozen Grove, Volcanic Garden and Crystal Cavern. Leave one enabled to play only that map. The draw appears before drafting and stays fixed for the match. Tap the map name for [terrain rules](Field%20Manual.md#battlefields).

Online hosts can change **Battlefield pool** before creating a room or manual invite. Both players should refresh the game before connecting.

## Avocado’s Root Quake

Root Quake hits for **42 power** with a **three-turn cooldown**. Guard or dodge the impact to avoid the trap. Caught enemies stay within the 200-unit radius for the next three turns at half speed and movement range. They can attack, but cannot dodge, guard, gain shields or switch out. [Read the full rules](Field%20Manual.md#avocado).

## Passionfruit balance update

[Passionfruit](Field%20Manual.md#passionfruit) is a Vine Cultivator with 102 HP, 210 speed and 215 movement range. **Cross-Pollination** lets you plant seeds that last through the next turn. The next direct hit from your team consumes a seed for 10 extra power and heals the hitter for 5 HP. The same values apply to Passionfruit and its teammates. Guard blocks planting and triggering.

- **Thornline** pierces a line of enemies for 32 power.
- **Petal Step** teleports, strikes for 32 power and resets its cooldown when it triggers a seed.
- **Twin Bloom** bursts at 0.5 and 1.3 seconds. Place the two centers at least 125 units apart. Each burst has 22 power and a 110-unit radius. An unseeded enemy caught in both can take 54 power before modifiers.
- **Briar Ward** heals you or one active teammate for 14 HP. It cuts the next direct hit this turn by 50% and seeds the attacker.

The [previous balance report](https://firestar3.github.io/Fruit-Blitz/Passionfruit-balance.html) covers 10,000 matched Hard vs Hard games per format before the change to 102 HP and 125-unit spacing. Expand the teammate tables to see how often each fruit triggered a seed. Download results [by starting position](Passionfruit-balance-results.csv) or [by teammate](Passionfruit-balance-teammates.csv).

The [original rework report](https://firestar3.github.io/Fruit-Blitz/Passionfruit-comparison.html) covers the previous release. Both online players should refresh before starting a match.

## 7v7 draft modifier

Enable **7v7 · 3 starters** before starting a CPU draft. For an online draft, the host enables it before creating a room or manual invite. Both players need this version. The modifier starts off and is available only in shared drafts.

The opening side picks once, the other picks twice, then the sides alternate until each has seven different fruits. You can equip an Ultimate only on your own first or second pick. Reorder after the draft to choose three starters and four reserves. Slot 2 plays forward in the center.

Blueberry and other team supports reach all active teammates. Select one ally for targeted assists or Dragon Form. Only the linked pair shares the knockout, but the entire team is locked against switching during the link. Pear can add a fourth fighter. Grape can split to create five separate orders. Strawberry’s copies still mirror one.

### 7v7 rankings before the Passionfruit rework

The [interactive tier list](https://firestar3.github.io/Fruit-Blitz/7v7-Tier-list.html) ranks all 26 forms across 100,000 Hard vs Hard games. Select **Starter** or **Bench** to compare lineup roles. The simulations used randomized legal drafts and lineup orders. Each side with an eligible fruit in its first two picks had a 50% chance of equipping one Ultimate. Draws count as half a win.

[Tier chart](7v7-Tier-list.png) · [Rankings CSV](https://firestar3.github.io/Fruit-Blitz/7v7-Tier-list.csv) · [Match log CSV, 25.8 MB](https://firestar3.github.io/Fruit-Blitz/7v7-100000-matches.csv)

## Play a friend

After a balance update, refresh the game on both devices before connecting. If you play from a downloaded copy, download the current `index.html` first.

1. Open **Online 1v1** and select **Create room**.
2. Send the four digits or room link to a friend privately. The room waits up to five minutes.
3. Your friend opens **Online 1v1**, enters the code and selects **Join room**. The link fills in the code for them.

In both online and CPU drafts, each player can equip one Ultimate on their own first or second pick. To take a crowned fruit in its regular form, choose **Save for pick 2** on pick one or **Skip Ultimate** on pick two. After two picks without a crown, you can still draft any available fruit, but you play the match without an Ultimate.

Set your starters and bench order before locking your lineup. Each turn, the two sets of orders stay private until both players lock in.

Room codes are easy to guess. Only play with people you trust. PeerJS Cloud introduces the browsers, which use a direct WebRTC connection for the match. The other player may see your IP address. If the room service is unavailable, choose **Use manual pairing** to exchange connection details yourself. Some networks block direct connections.

## Preview a form

Select Grape, Coconut or Strawberry and press **Preview** under its model. Drag to rotate. Compare Purple, Green and Red Grape, see Coconut's shell break and spike volley, or find the real Strawberry by its gold ring. Select **View moves** to open that form in the Field manual. You can preview a form without equipping it.

## Balance changes

- **Dragon Form** gives Dragonfruit’s linked partner 25% more damage dealt and 25% less damage taken, starting on the transformation turn.
- **Strawberry** takes normal damage while Clone Swarm is active. All five remain invincible on the placement turn.
- **Peach** heals each active teammate within 340 units for 10 HP at turn end. If any are in range, Peach heals 6 HP once. Blossom Swap gives both fruits a 50% barrier for the turn. Attraction has 30 power.
- **Avocado** fires Vine Hook at 900 units per second and pulls up to 230 units. Root Quake has a 200-unit radius and slows movement by 45% next turn.
- **Full-size Grape** gains 5 projectile power per 120 units traveled, up to 35 at 840 units. Split grapes keep their own passives.
- **Coconut** fires 16 white needles at 15 power each on knockout. Last Stand replaces that volley with one at 25 power per needle when the shell breaks. The revived Coconut has 30 HP and cannot fire another volley.

## Other modes

Try Draft vs CPU, regular Vs CPU, Local 1v1, or CPU vs CPU. Open the field manual in the game for all twenty fruits and their abilities.

The game is bundled in `index.html`, including library and font license notices. Download that file to play offline against the CPU or on one device.
