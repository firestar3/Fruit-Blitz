# Fruit Blitz field manual

**Win by knocking out every opposing fruit.** Standard teams have two active fighters and three reserves. The optional [7v7 draft modifier](#7v7-draft-modifier) starts three fighters with four in reserve. Both teams move and attack at the same time.

[Start a match](#start-a-match) · [Online 1v1](#online-1v1) · [Draft vs CPU](#draft-vs-cpu) · [CPU vs CPU](#cpu-vs-cpu) · [Controls](#controls) · [Timing and aim](#timing-and-aim) · [Elements](#elements) · [Status effects](#status-effects) · [Mutations](#mutations) · [Ultimates](#ultimates) · [Fighter guide](#fighter-guide)

## Battlefields

Open **Settings → Battlefields** to choose which maps can appear. Your device remembers the selection. All five start enabled. Leave one selected to play it every time. The game draws each enabled map with equal probability. A brief announcement shows the chosen map when teams are picked and again at battle start. Tap the battlefield banner during the draft or the map name during battle to see the rules.

Draft players see the draw before the first pick. In other modes, check the field while selecting your lineup. In a single match, changing the pool during a draft or battle affects the next draw. A restart keeps the same battlefield. A rematch draws again and can repeat a map. [Competitive Draft](#competitive-draft) locks the pool for the series.

In **Online 1v1**, the host opens **Battlefield pool** before creating a room or a manual invite. The initial choices come from the host's settings. Changes here apply only to that room, including rematches. Both players see the same field regardless of who picks first.

| Battlefield | How it plays |
| --- | --- |
| Orchard | The original open court. No terrain effects. |
| Coconut Cove | Two low rocks stop projectiles and beams. Each breaks on its second hit. A blocked shot still spends its turn. Walk across the rocks or use waves, dashes or area attacks. Two dots show the remaining hits. |
| Frozen Grove | Finish a walk or Dodge on an ice patch to glide up to 75 more units in the same direction. The dashed extension shows the landing point. Stay still to avoid sliding. A dash or teleport interrupts the walk, and a rooted fighter cannot slide. |
| Volcanic Garden | Two marked vents erupt at 2.8 seconds each turn for 24 base damage. Move your center out of the ring or Guard to avoid it. The vents shift to new positions next turn. |
| Crystal Cavern | Each projectile gets one extra wall bounce within its usual range. Aim at the wall to see the reflected path. Beams and dashes keep their usual rules. |

## Start a match

1. [Play Fruit Blitz](https://firestar3.github.io/Fruit-Blitz/) in a browser with WebGL enabled. For offline play, open **Fruit Blitz.html** or the repository’s **index.html**.
2. The game opens in [Draft vs CPU](#draft-vs-cpu). Choose the difficulty. Leave the modifier off for five fruits or enable **7v7 · 3 starters** for seven. Press **Start draft**. In **Vs CPU** and **Local 1v1**, each side can use the full roster. Try **Quick pick** for a random five or **Copy P1** to mirror a local opponent.
3. Check your lineup and any equipped [Ultimate](#ultimates). The first two slots start in standard play and the first three start in 7v7. Select **Start battle**. Tap the ground to mark a route. Pick an action first if you want to stay put.
4. Aim at a point on the ground. Drag to preview, then release to confirm. A tap on a fruit aims at its feet. Drag or hold Shift to aim past it. Repeat for each remaining fighter, including reinforcements and mini grapes. Select any order to revise it, then press **Battle!** to play the turn. With one fighter left, you only need one order.

The CPU plans its turn before you give orders. Only **Easy** shows routes as red dashed lines. Changing difficulty while planning gives the CPU a new plan and keeps your orders.

In local play, Player 1 presses **Lock in** and passes the device to Player 2. Their orders stay hidden until the turn plays out.

**Try this opening.** Start Apple and Pineapple. Aim Apple’s Heat Wave between the two rivals and use Solar Charge with Pineapple. Next turn, look for a straight line through both opponents. If none opens up, keep the beam in reserve and use a different move.

## Online 1v1

Open [Fruit Blitz](https://firestar3.github.io/Fruit-Blitz/) and choose **Online 1v1**. Four-digit codes are guessable. Only share them with someone you trust. A direct connection may reveal your network address to the other player.

1. Select **Create room**. Send the four digits or the room link to your friend privately.
2. Your friend enters the code under **Join a friend** and presses **Join room**. Opening the link fills in the code.
3. Keep both tabs open. The room expires after five minutes if nobody joins. The shared draft starts when you connect.

PeerJS Cloud helps the browsers find each other. The match runs over direct WebRTC. If the room service is unavailable, choose **Use manual pairing** on both devices to exchange an invite and reply instead. For local Wi-Fi only, turn off **Internet play** on both devices before creating manual codes. Some networks block direct connections.

Follow the shared [draft rules](#draft-vs-cpu). The inviter controls Blue and the other player controls Red. Choose your lineup and press **Lock lineup**. Each turn, plan your moves and select **Lock in**. Your orders stay private until both players lock. Skipping a replay only affects your screen. At the end, both players can agree to draft again without reconnecting.

## Competitive Draft

Turn on **Competitive** in Draft vs CPU or have the host enable it in Online 1v1 before creating a room or manual invite. Play 5v5 or enable 7v7. The first player to win **two rounds** wins the series. A draw awards no points and sends both players to a fresh round.

1. **See the battlefield.** Every enabled map appears once before any repeat. With two maps, the third round returns to the first map. With one map, every round uses it.
2. **Ban one fruit each.** A coin flip decides the first pick. The second picker bans first. Both bans are public and remove those fruits from both teams’ options for this round only.
3. **Draft new teams.** The [usual pick order](#draft-vs-cpu) applies. Equip one available Ultimate on your first or second pick, or skip it. You can still pick a fruit marked **Base only** for its regular moves.
4. **Choose when to use your Ultimate.** Once either player activates one, both players lose access to it for all later rounds. Equipping it alone keeps it available. Twin Suns counts when Pineapple places its sun. Last Stand counts when Coconut’s shell breaks.
5. **Check the score.** Tap the round score for map results, current bans and spent Ultimates. Choose **Next round** to start the next draft. Online, both players must agree. **New series** clears the score and all restrictions.

## Draft vs CPU

Select **Draft vs CPU** to share one pool of 20 fruits. These are the standard rules. A coin flip decides who opens. The other side takes two picks, then sides alternate until both have five. If A opens, the order is **A B B A B A B A B A**.

Select a fruit to inspect it, then press **Lock** to claim it. Neither team can pick it again.

**Ultimates are optional.** In Draft vs CPU and Online 1v1, each side can equip one on **its own first or second pick**. A crown marks an eligible fruit. To take that fruit without its Ultimate, select **Save for pick 2** on your first pick or **Skip Ultimate** on your second before locking it.

If you finish your second pick without a crown, you play the entire match without an Ultimate. You can still draft any remaining fruit for its regular moves. Moving a later pick into your starting pair does not unlock its Ultimate.

Tap any locked Ultimate to see what it does. For example, if the CPU reveals Dragon Form, consider a piercing attack that threatens both linked fighters.

In a standard draft, after pick ten, tap two lineup slots to swap them. Slots 1 and 2 start. Slots 3 through 5 enter in order. The CPU badges show its final order. Reordering cannot change a crown. Use **Redraft** for a fresh opening roll or **Start battle** to play.

| CPU level | Draft and battle behavior |
|---|---|
| Easy | Picks legal fruits at random and shows its intended routes in battle. |
| Normal | Weighs partners, counters and lineup positions learned from previous matches. |
| Hard | Looks up to three picks ahead, including consecutive picks. Coordinates attacks in battle. |
| Extra Hard | Searches likely drafts through pick ten. In battle it simulates coordinated moves against four possible enemy responses before committing. |

## CPU vs CPU

1. Select **CPU vs CPU**. Set Blue and Red independently to **Easy**, **Medium**, **Hard** or **Extra Hard**. Medium uses the same tactics as Normal in solo play.
2. Pick five fruits for Blue, then five for Red. Both teams have access to all twenty fruits. Use **Quick pick** for a random team or **Copy Blue** for an identical lineup. You can still edit each pick. The first two fruits on each team start.
3. Select **Watch battle**. Both teams play automatically. Use **Pause** and **Resume**, change playback speed or **Skip** the current turn. Difficulty changes in **Settings** apply next turn.
4. After the match, change teams or choose **Rematch** to keep both lineups.

## Controls

Select Grape, Coconut or Strawberry in the draft or **Field manual**, then choose **Preview** to see their Ultimate forms. Drag to rotate. Select Purple, Green or Red to compare split Grape moves. The gold ring marks the selected Grape or the real Strawberry. A preview never spends or equips an Ultimate.

| Action | Mouse or touch | Keyboard |
|---|---|---|
| Choose a skill | Select one of the four skill buttons | 1–4 |
| Last Stand | Equip on Coconut before battle. Triggers on the first lethal hit. | Automatic |
| Three’s a Crowd | Select a reserve and tap its entry point | F |
| Active Ultimate | Select Clone Swarm and mark five spots, select Divide and Conquer to split, select Twin Suns and place a sun, or select Dragon Form and confirm | F |
| Fire Twin Suns | Next turn choose slot 4, then Synchronized Fire (one aim) or Staggered Fire (two aims) | 4, then 1 or 2, arrows, Enter |
| Set a route or aim | Click or tap the turf | Arrows, then Enter. Hold Shift for smaller steps |
| Dodge | Choose Dodge, then a destination | D, arrows, Enter |
| Guard | Choose Guard | G |
| Switch | Choose Switch, then a reserve | S, then the reserve’s number |
| Commit | Choose Battle! or Lock in | Enter on the review screen |
| Edit or cancel | Select a fighter, queued order, Back, or Stay here | Esc steps back or closes a panel |

Tap a team portrait to inspect current HP, passive, moves and cooldowns. Open **Field manual** for all 20 profiles. The **Battle log** lists events with their times. **Settings** controls CPU difficulty, playback speed, motion and sound. Use **Change team** for a new lineup or **Rematch** after a result to play the same teams again.

## Timing and aim

One turn covers **3 seconds** of action. The court measures 1,000 by 600 units. The simulation checks movement and contacts 30 times each second. Playback speed and Skip change how you watch the turn, with no change to the result.

- **Movement** starts immediately. The dashed ring marks your maximum stride. A point beyond it sets a route as far in that direction as you can go. Speed is the distance per second on a full stride. Short routes cover less distance in the same time.
- **Cast time** runs from the start of the turn. A fruit can fire while moving. The aim guide starts at its expected release point. A dash or teleport ends the rest of the walk.
- **Projectiles** fly along the chosen line. The first enemy in the way takes the hit unless the shot pierces. Each fragment of a three-shot fan can hit independently. Friendly shots pass through teammates.
- **Dashes** move the fighter toward the marker and usually stop on contact. Lemon’s Flash Step travels through enemies. A teleport skips the intervening space and hits at the landing point.
- **Waves** sweep a cone and can hit each enemy once. **Blasts** explode at a fixed point when the cast finishes. An opponent can move out of the circle. **Beams** strike the entire line at release.
- **Knockback** and pulls move a target over 0.2 seconds. Guard and Coconut’s Anchored passive prevent them. The edge of the court limits displacement.
- **Cooldowns** count full turns after an action. A one-turn cooldown after turn 1 makes a move available again on turn 3. Timers advance on the bench. A miss still starts the cooldown.

### Shared actions

- **Guard** · Block debuffs and reduce incoming damage by 75% this turn. Guard also blocks knockback and forced switches. Pear’s Shield Break removes Guard before damage. Wait one turn before guarding again.
- **Dodge** · Move 55% farther. Evade all hits from 0.3 to 1.57 seconds. Wait one turn before dodging again. Lemon can dodge every turn.
- **Switch** · Bring a reserve into this position immediately. Switching uses that fighter’s action. The incoming fruit can be hit at its new position.

### Knockouts and reserves

A fighter at 0 HP loses any action it has yet to cast. Shots already in flight continue, so the last two fighters can knock each other out for a draw. The first healthy reserve fills each open spot at the end of the turn. With no reserves left, the survivors keep fighting.

Coconut’s Ring Out forces a surviving opponent to switch only if a reserve remains after knockout replacements. A linked pair takes damage but stays on the field. A voluntary or forced switch keeps the outgoing fighter’s HP, cooldowns, stored sunlight and pressure.

## Elements

Each fruit has one family. Teams can include several members of a family and one copy of each fruit per side. Blue and Red copies have separate HP, cooldowns, status effects and transformations. Compare the **move’s element** with the defender’s family. Each element deals 1.25× damage against two families and 0.75× against two others. The other three matchups are neutral.

| Family | Fruits | Strong against | Resisted by | Team strategy |
|---|---|---|---|---|
| Orchard | Apple, Pear, Peach | Vine, Tropical | Shell, Citrus | Control close fights with contact bonuses and partner support. |
| Vine | Grape, Watermelon, Passionfruit | Tropical, Berry | Citrus, Orchard | Seed targets, soak up damage and strike from range. |
| Tropical | Pineapple, Mango | Berry, Wild | Orchard, Vine | Set up a strong second turn with charge or burn. |
| Berry | Blueberry, Strawberry, Cherry | Wild, Shell | Vine, Tropical | Control space with team healing or delayed blasts. |
| Wild | Dragonfruit, Kiwi, Starfruit | Shell, Citrus | Tropical, Berry | Exploit marks, timing and unusual attack angles. |
| Shell | Avocado, Coconut, Durian | Citrus, Orchard | Berry, Wild | Take hits and displace enemy fighters. |
| Citrus | Lemon, Orange, Lime | Orchard, Vine | Wild, Shell | Outrun rivals, open new firing angles and boost movement. |

For example, against a full-health Watermelon without protection, Apple’s Orchard attack Blaze Rush deals **59 HP**. Seed Shot uses Vine, so it deals **37 HP** against that same target.

The symbol shape identifies a move’s category. Its color identifies its element. Power is the starting value for a hit. Bonuses and armor change power before elemental multipliers and status effects. Each final hit rounds to the nearest whole HP.

## Status effects

| Effect | What changes |
|---|---|
| Power | Deal 50% more damage for the next two turns. |
| Seeded | Your next unguarded direct hit taken gains 10 power. The attacker heals 5 HP. Seeds expire at the end of the following turn. |
| Briar Ward | Cut the next direct hit this turn by 50% and seed the attacker. |
| Counter Stance | Durian prevents 60% of incoming damage. The ring shows how far the return wave reaches. |
| Barrier | Take 35% less damage through the next turn. Blossom Swap grants 50% for the current turn. Twin Suns grants 50% through the next turn. Only the strongest active barrier applies. |
| Weak | Deal 30% less damage from impact through the next turn. |
| Slow | Lose 35% of walk speed, walk range and dodge range next turn. |
| Root Quake | Stay inside the vines for three full turns. Speed and movement range drop by 50%. Dodge, Guard, shields and switching are locked. |
| Haste | Gain 35% walk speed, walk range and dodge range for the next two turns. Lime’s Tailwind also clears Slow and resets Dodge for all active allies. |
| Momentum | Orange adds 13 power to a skill by walking at least 140 units before it fires. Dashing and teleporting do not count. |
| Mark | The next hit by Kiwi or a teammate gains 8 power and consumes the mark. A fresh Kiwi hit marks the target again. Unused marks expire after the next turn. |
| Burn | Lose 8 HP at 2.8 seconds in the current turn and the next. Guarding or sitting on the bench prevents that turn’s damage. Mango’s Soot Veil clears Burn and Mark. |
| Rotten Core | Apple activates it below 60 HP and loses it above 60 HP. At exactly 60 HP the current state stays the same. Movement speed and physical damage rise by 25%. Move range stays the same. Blaze Rush heals 30 HP on contact instead of 12. |
| Charged | Pineapple can aim Solar Beam in slot 4 until the stored charge is spent. |
| Twin Suns | Use slot 4 this turn. Fire two 94-power piercing beams together or aim each separately. |
| Sun broken | An enemy destroyed the sun. Only Pineapple’s 94-power beam can fire this turn. |
| Pressure | Watermelon stores actual HP lost, up to 80. Rage Burst spends the total at release. |
| Linked | Dragonfruit’s partner deals 25% more damage and takes 25% less while Dragon Form is active. |

Repeated copies of the same effect refresh its duration. Different effects multiply. For example, Guard and Barrier together let through 25% × 65% of the original hit. Healing stops at maximum HP.

## 7v7 draft modifier

Switch on **7v7** before starting **Draft vs CPU**, or have the host enable it before creating an **Online 1v1** room or manual invite. Both online players need the same game version. The default is five per side. Free team selection, Local 1v1 and CPU vs CPU stay at five.

A coin flip gives A the opener. The 14 picks go **A B B A B A B A B A B A B A**. Each fruit can be picked once across the two teams. Each side has one optional crown, available on its own **first two picks only**. If you pass twice, even a later Ultimate fruit plays in its normal form. A crown stays on its holder when you rearrange your lineup.

Slots 1 and 3 take the flanks. Slot 2 starts further forward in the center. Slots 4–7 enter in order. Each active fighter takes one order. You can switch several teammates in a turn if they take different reserves. Knockouts refill first, followed by forced switches.

| Ability | How it works with three starters |
|---|---|
| Team support | Blueberry’s heals, Avocado’s Leaf Shield, Lime’s Tailwind and Mango’s Soot Veil affect every active ally, including Pear’s guest and each mini grape. Decoys and benched fruits receive none. Peach heals all teammates within 340 units and itself once. |
| Single-ally support | Pick one teammate for Sweet Embrace or Blossom Swap. Briar Ward can protect yourself or a teammate. The effect follows that slot if the target switches. If Grape splits that turn, Purple receives the assist. |
| Shots and areas | Ordinary shots still stop at the first enemy. Piercing attacks and Twin Suns can cross every foe in a line. Waves, blasts, mines and fields check every eligible target. Coconut’s 16 needles travel individually. |
| Dragon Form | Choose one of the other starters to share the 25% bonuses and linked knockout. The third fighter survives the link breaking. No ally can switch or be forced out while the link holds. |
| Three’s a Crowd | One extra reserve makes four active fighters for three turns. That fruit cannot be used for another substitution on the same turn. |
| Divide and Conquer | Three mini grapes share one regular slot. With both teammates alive, plan five independent actions. Only the last sibling’s knockout opens a reserve slot. |
| Clone Swarm | Four decoys copy Strawberry’s one route and aim. They never consume an order or a reserve. |

## Mutations

Each team may equip **one Mutation per game** alongside its Ultimate. Look for Apple’s violet diamond or Orange’s red drop. Choose [Black Diamond Apple](#black-diamond-apple) or [Blood Orange](#blood-orange) below your lineup, or leave both off. Tapping the selected card clears it. Choosing the other card replaces it. In a shared draft, choose after the last pick. Your opponent learns your choice only when the fruit transforms.

The first-two-pick limit applies only to Ultimates. In Competitive Draft, you can choose a Mutation again in each new round. Copying another player’s lineup leaves your Mutation slot empty.

**Settings → Mutations** turns both options on or off. This device remembers your preference. Changes during a battle apply next time you select teams. Online, the host sets the rule for the room before connecting. Turning Mutations off keeps regular Apple with Rotten Core, regular Orange with Momentum and every Ultimate.

## Ultimates

Each team has **one Ultimate slot per match**. A gold crown marks eligible fruits. In Draft vs CPU and Online 1v1, equip an Ultimate on your first or second pick or leave the slot empty for the match.

In other modes, the first eligible fruit gets the crown automatically. Tap the selected Ultimate below your lineup to unequip it, or choose another to move the crown. If you unequip it, the slot stays empty as you edit the team. Clear or Quick pick starts a new lineup with automatic selection. Your Mutation slot is independent of this choice.

The crown stays with the chosen fruit, even on the bench. A knockout never passes it to another fighter. Outside shared drafts, both teams can choose the same Ultimate. Copying a lineup copies the choice, which you can then change. In CPU vs CPU you choose both sides. In solo play the CPU chooses its own.

### Three’s a Crowd

Equip Pear, press **F**, choose a living reserve and tap its entry point. This uses Pear’s action once per match. Pear can walk while calling. **Only Pear is immune during activation.** Attacks, traps, Burn, Poison and Ring Out cannot hurt Pear or interrupt the call. The reserve enters after combat with its current HP and cooldowns. Pear’s immunity ends as the reserve arrives.

Give every active fighter a separate order for the **next three full turns**. Pear and the reinforcement stay on the field during the call. Other regular teammates can still switch. Ring Out can send the reinforcement back early or force Pear out and end the call.

At expiry or when Pear falls, the reinforcement returns to its place on the bench with any damage taken. If the reinforcement falls, its temporary slot closes and the knockout is permanent. Normal replacements still apply. When regular positions outnumber the other survivors, the guest fills a vacant position.

Try bringing in Passionfruit to seed a line of opponents before a teammate’s wave. A wounded team can bring in Blueberry to heal all regular fighters.

### Clone Swarm

Equip Strawberry and press **F**. Mark five spots at least 75 units apart. Use **Undo** to move the last marker. The real Strawberry teleports to one random spot. The other four copies have **1 HP** but display the same stats as Strawberry. All five are **invincible during placement**. The swarm then lasts **three full turns**.

Only the owner sees the gold **REAL** badge while planning. Give Strawberry **one movement order**. Copies move the same distance in the same direction from their own spots, stopping at the boundary. Aim **one attack**. Every surviving copy uses the same move toward the same target point from its own position, subject to normal range limits. Copied moves deal no damage and apply no effects. Copies intercept projectiles and disappear harmlessly when destroyed. After placement, the real Strawberry takes **normal damage**, even with all four copies active. Switching out, falling or losing all four copies ends the swarm. Once per match.

### Divide and Conquer

Equip Grape and press **F** or choose **Divide and Conquer**. The split uses Grape’s action and happens in place before attacks. All three mini grapes are **invincible for the split turn**. They ignore attacks, knockback, Burn and Poison damage. The protection ends before their first independent orders. Give each its own movement and attack orders starting next turn.

Each mini grape starts with **20 to 40 HP**. The game uses `20 + round(20 × current HP ÷ 109)` immediately before splitting. At full health each gets 40 HP. At 55 HP each gets 30 HP. At 1 HP each gets 20 HP. Healing can restore each to 40 HP. The battle prompt shows the exact starting HP before you commit.

Each has a 20-unit hit radius, 198 speed and 230 movement range. Their four attacks use 60% of Grape’s base power, rounded to the nearest whole number. They trade Long Shot for different abilities.

| Grape | Specialty |
|---|---|
| Purple | Violet Cut, Dusk Dart and Deadeye pierce every enemy along the line and deal 15% extra damage against Guard or Barrier. |
| Green | Shots poison for 10 base damage late this turn and next. Repeated hits refresh Poison. Guard blocks a tick. Soot Veil removes it. |
| Red | Pop Warp replaces Night Haze. Teleport up to 490 units and hit foes within 115 for 23 power. When Red falls, Red Pop hits enemies within 145 for 50 base power. |

**Strength in Numbers** adds 10% damage per lost sibling as soon as a mini grape falls. With two survivors, each deals 10% more damage. The last survivor deals 20% more damage in total and moves 20% faster (237.6 speed). Its maximum movement range stays at 230. Damage bonuses also affect Poison and Red Pop.

The three share **one roster slot**. They cannot switch or be forced out by Ring Out. Other regular teammates can switch normally. Losing one or two grapes leaves the bench untouched. The last one to fall brings in the next available reserve. Spread them out to avoid losing several to one blast.

### Last Stand

Coconut normally fires **16 white needles** in a full circle on knockout. Each has **15 power**. These Shell projectiles pass through allies and stop at the first enemy hit. Several can hit up close. Dodge or move between them to escape. If the turn ends while needles are in flight, they finish traveling before healing and substitutions.

With **Last Stand** equipped, the first lethal hit, including Burn, shatters the shell. Coconut survives at **30 HP**, continues its order and fires the needles immediately at **25 power each**. The volley triggers automatically, once per match. A follow-up hit can knock Coconut out on the same turn without firing another volley.

For the rest of the match, movement speed and range increase by **75%**. Walking range rises from 158 to 277. Physical damage increases by **50%**, so Shell Bash goes from 46 to 69 power. The dash itself keeps its usual length. Snowball and Ring Out keep their usual power.

Coconut loses Anchored and can be pushed or pulled. Healing is blocked, including from teammates. Ice Armor still gives its barrier. Switching never restores the shell.

### Twin Suns

Choose **Twin Suns** or press **F** while Solar Charge is available. Mark a spot on the field. Pineapple can walk while charging. At 0.83 seconds it places the sun and spends its Ultimate. Solar Shell reduces incoming damage by **50%** from placement through the end of the next turn, even after firing. Regular Solar Charge still grants 35%.

On the next turn choose **slot 4**. Each beam pierces for 1,150 units and has 94 power. Both can hit the same fighter for 188 total power before modifiers.

| Mode | Aim during planning | Pineapple fires | Sun fires | Beam radius |
| --- | --- | ---: | ---: | ---: |
| **1 · Synchronized Fire** | Mark one point for both beams to cross. | 0.6s | 0.6s | 85 |
| **2 · Staggered Fire** | Mark a point for Pineapple, then a point for the sun. Use Undo aim to revise the first point. | 0.6s | 1.8s | 66 |

The wider synchronized beams can catch an enemy moving sideways. For Staggered Fire, try aiming the second beam where an opponent will land after Dodge ends at 1.57 seconds. Both aim points are locked before the turn starts.

An enemy crossing the sun’s ring before it fires destroys the sun, even between staggered shots. Pineapple keeps its own beam. Knocking out Pineapple also cancels any pending shot. Allies can pass through the sun safely.

Firing starts the regular two-turn cooldown. If you wait past the firing turn or switch out, the extra sun fades and Pineapple keeps a normal 94-power Solar Beam in reserve. The Ultimate stays spent. You can always use regular Solar Charge instead of placing a sun to save the Ultimate for later.

**Placement tip** · Put the sun off to one side and aim where an enemy is running. The two beam paths let you cover different escape routes. A sun placed directly on an opponent breaks immediately.

### Dragon Form

Select Dragonfruit with a living partner on the field. Press **F** or choose **Dragon Form**, then select **Transform**. Dragonfruit spends its whole turn transforming in place. Confirming clears its route. Its partner can move and act normally except for switching. The bonuses apply before attacks, including on this turn. You can transform once per match.

Cancel any planned switches first. In 7v7, choose one active teammate when you transform. To undo a queued transformation, select Dragonfruit and choose **Cancel form** before you commit.

| Fighter | Damage dealt | Damage taken | Hit radius |
|---|---:|---:|---|
| Dragonfruit in Dragon Form | 2× | 0.5× | 52 units, up from 32 |
| Active partner | 1.25× | 0.75× | 32 units |

Both fighters stay on the field from activation until one of them falls. Nobody on their team can switch or be forced out by Ring Out while linked. The opposing team can still switch. The partner’s protection stacks with shields and Guard.

**Shared knockout.** If either fighter falls while linked, both are knocked out immediately, even through Guard, Dodge or shields. Reserves enter at the end of the turn and do not inherit the link.

## Fighter guide

| Fighter | Role | Type | HP | Speed | Move range | Dodge range |
|---|---|---|---:|---:|---:|---:|
| [Apple](#apple) | Brawler | Orchard | 120 | 175 | 185 | 287 |
| [Pineapple](#pineapple) | Blaster | Tropical | 110 | 282 | 248 | 384 |
| [Blueberry](#blueberry) | Medic | Berry | 98 | 150 | 171 | 265 |
| [Avocado](#avocado) | Warden | Shell | 132 | 112 | 145 | 225 |
| [Dragonfruit](#dragonfruit) | Diver | Wild | 106 | 208 | 205 | 318 |
| [Grape](#grape) | Sniper | Vine | 109 | 132 | 153 | 237 |
| [Watermelon](#watermelon) | Juggernaut | Vine | 138 | 98 | 130 | 202 |
| [Strawberry](#strawberry) | Grenadier | Berry | 112 | 168 | 190 | 295 |
| [Coconut](#coconut) | Disruptor | Shell | 135 | 121 | 158 | 245 |
| [Lemon](#lemon) | Speedster | Citrus | 96 | 390 | 305 | 473 |
| [Orange](#orange) | Skirmisher | Citrus | 97 | 335 | 276 | 428 |
| [Lime](#lime) | Pacesetter | Citrus | 99 | 308 | 262 | 406 |
| [Pear](#pear) | Bruiser | Orchard | 121 | 236 | 218 | 338 |
| [Mango](#mango) | Firestarter | Tropical | 109 | 162 | 179 | 277 |
| [Kiwi](#kiwi) | Trapper | Wild | 101 | 194 | 198 | 307 |
| [Cherry](#cherry) | Demolitionist | Berry | 108 | 195 | 210 | 326 |
| [Peach](#peach) | Enchanter | Orchard | 105 | 175 | 190 | 295 |
| [Starfruit](#starfruit) | Trickster | Wild | 92 | 230 | 245 | 380 |
| [Durian](#durian) | Sentinel | Shell | 145 | 135 | 150 | 233 |
| [Passionfruit](#passionfruit) | Cultivator | Vine | 102 | 210 | 215 | 333 |

Cast times use seconds from the start of the turn. Cooldowns use full turns. Range, radius and speed use court units. Power for a volley is per projectile. A dash or shot can connect if its path comes within the listed radius plus the target’s body radius (32 units normally, 52 in Dragon Form).

### Apple

**Brawler** · Orchard · 120 HP · 175 speed · 185 move range

**Rotten Core** · Below 50% HP, gain 25% movement speed and 25% physical damage. Blaze Rush heals 30 HP. Healing above 50% ends the effect. It can trigger again.

| Slot | Move | Element | Category | Power | Cast | Range | Cooldown |
|---|---|---|---|---:|---:|---:|---:|
| 1 | Blaze Rush | Orchard | Physical | 47 | 0.47s | 775 | 1 |
| 2 | Seed Shot | Vine | Ranged | 37 | 0.6s | 1050 | 0 |
| 3 | Heat Wave | Orchard | Special | 34 | 0.8s | 755 | 2 |
| 4 | Power Up | Orchard | Defense | N/A | 0.57s | N/A | 3 |

- **Blaze Rush** · Rush up to 775 units and punch the first foe. Heal 12 HP on contact, or 30 with Rotten Core. (1020 units/s, 42-unit hit radius)
- **Seed Shot** · Shoot a seed straight ahead. +12 power against a foe at half HP or less. (860 units/s, 29-unit hit radius)
- **Heat Wave** · Send fire 755 units in a forward cone. Hits each foe it crosses once. (550 units/s, 47° cone)
- **Power Up** · Heal 18 HP and deal 50% more damage for the next 2 turns.

**Court tip** · Watch for dark red cracks, yellow eyes and a trail of fire. At 30 HP, a boosted Blaze Rush takes Apple to exactly 60 HP and keeps Rotten Core active. Healing even 1 more HP turns it off.

#### Black Diamond Apple

Equip Apple’s violet diamond during lineup selection. Normal Rotten Core works until Apple **starts a turn on the field below 60 HP**. At 60 HP or more the Mutation waits. Once triggered, Apple keeps its current HP and turns into Black Diamond Apple for **three active turns**, including this one.

| Stat | Regular Apple | Rotten Core | Black Diamond |
| --- | ---: | ---: | ---: |
| Speed | 175 | 218.75 | 350 |
| Walking range | 185 | 185 | 278 |
| Blaze Rush power | 47 | 59 | 94 |
| Blaze Rush healing on contact | 12 HP | 30 HP | 45 HP |

Blaze Rush is ready immediately when Apple transforms. The bonuses replace the usual Rotten Core bonuses. Seed Shot, Heat Wave and Power Up keep their normal effects. Healing above 60 HP cannot turn the Mutation off.

**Apple shatters at the end of its third active turn**, even at full health or behind Guard. Its last move resolves first. A linked Dragonfruit falls too. Apple can Dodge and Guard, but cannot choose Switch. If Ring Out or the end of Three’s a Crowd returns Apple to the bench, its remaining turns pause until it returns.

[Back to fighter guide](#fighter-guide)

### Pineapple

**Blaster** · Tropical · 110 HP · 282 speed · 248 move range

**Solar Shell** · Reduce incoming damage through next turn by 35% with Solar Charge or 50% with Twin Suns. See [Twin Suns](#twin-suns) for the optional two-beam Ultimate.

| Slot | Move | Element | Category | Power | Cast | Range | Cooldown |
|---|---|---|---|---:|---:|---:|---:|
| 1 | Bolt Kick | Citrus | Physical | 42 | 0.43s | 760 | 1 |
| 2 | Spike Shot | Tropical | Ranged | 34 | 0.57s | 1100 | 0 |
| 3 | Static Fork | Berry | Special | 20 × 3 | 0.67s | 710 | 2 |
| 4 | Solar Charge | Tropical | Special | N/A | 0.83s | N/A | 0 |
| 4 charged | Solar Beam | Tropical | Special | 94 | 0.6s | 1150 | 2 |

- **Bolt Kick** · Kick the first foe in your path up to 760 units away. Push them back 95 units. (1100 units/s, 36-unit hit radius)
- **Spike Shot** · Launch a piercing spike that can strike multiple foes. +12 power against Slow or Weak targets. (930 units/s, 26-unit hit radius)
- **Static Fork** · Fire 3 spikes in a fan. Each hit slows movement by 35% next turn. Slow does not stack. (845 units/s, 23-unit hit radius)
- **Solar Charge** · Gain a 35% barrier through next turn. Store a 94-power piercing beam until fired.
- **Solar Beam** · Spend the charge to fire a 1,150-unit beam through every foe in its path. (66-unit hit radius)

**Court tip** · Charge when the other team is spread out. On a later turn, walk sideways to line up two opponents before you fire.

[Back to fighter guide](#fighter-guide)

### Blueberry

**Medic** · Berry · 98 HP · 150 speed · 171 move range

**Extra Scoop** · Both healing moves restore 10 extra HP to each other active ally.

| Slot | Move | Element | Category | Power | Cast | Range | Cooldown |
|---|---|---|---|---:|---:|---:|---:|
| 1 | Ice Shard | Berry | Ranged | 33 | 0.43s | 1040 | 0 |
| 2 | Frost Warp | Berry | Movement | 37 | 0.67s | 610 | 2 |
| 3 | Ice Veil | Berry | Defense | N/A | 0.33s | N/A | 4 |
| 4 | Cool Mist | Vine | Defense | N/A | 0.63s | N/A | 3 |

- **Ice Shard** · Fire a narrow icicle up to 1,040 units. It stops on the first foe. (940 units/s, 27-unit hit radius)
- **Frost Warp** · Warp up to 610 units. Foes in the landing circle deal 30% less damage through next turn.
- **Ice Veil** · Heal 8 HP and restore 18 to each other active ally. All take 35% less damage through next turn.
- **Cool Mist** · Heal 17 HP and restore 27 to each other active ally. Clear Slow and Weak on all active allies.

**Court tip** · Cast Ice Veil before a heavy hit. Save Cool Mist for a turn when your partner needs healing or a debuff cleared.

[Back to fighter guide](#fighter-guide)

### Avocado

**Warden** · Shell · 132 HP · 112 speed · 145 move range

**Thick Skin** · Subtract 5 power from each incoming hit before type bonuses.

| Slot | Move | Element | Category | Power | Cast | Range | Cooldown |
|---|---|---|---|---:|---:|---:|---:|
| 1 | Pit Slam | Shell | Physical | 39 | 0.7s | 660 | 0 |
| 2 | Vine Hook | Vine | Physical | 36 | 0.63s | 875 | 1 |
| 3 | Root Quake | Shell | Defense | 42 | 0.77s | 355 | 3 |
| 4 | Leaf Shield | Shell | Defense | N/A | 0.27s | N/A | 3 |

- **Pit Slam** · Body-check the first foe and shove them back 155 units. (815 units/s, 43-unit hit radius)
- **Vine Hook** · Pull the first foe up to 230 units toward you and heal for half the damage, rounded up. (900 units/s, 35-unit hit radius)
- **Root Quake** · Strike a circle with a 200-unit radius for 42 power. Enemies hit are trapped inside the vines for the next three full turns. Guard blocks the trap on impact. Dodge avoids the hit. The circle affects only enemies caught in the initial blast.
- **Leaf Shield** · All active allies take 35% less damage through next turn.

**While trapped** · Walk speed and movement range drop by 50%. Dashes slow down. Dashes and teleports have half range and stop at the edge of the vines. Knockback and pulls cannot push you out. You can still attack beyond the circle.

You cannot Dodge, Guard, switch, use Counter Stance or trade places with Blossom Swap. Ring Out cannot force a switch. Clone Swarm, Divide and Conquer and Three’s a Crowd must wait until you are free.

Existing barriers fall when you are caught. New shields and wards, including those from allies, cannot protect you. Healing, attack buffs and charging still work. Cleansing and Tailwind cannot release you early. The trap lasts even if Avocado leaves the field.

**Court tip** · Use Vine Hook to bring a target close, then place Root Quake across its path. Your partner can aim a charged attack into the ring while Dodge and Guard are locked.

[Back to fighter guide](#fighter-guide)

### Dragonfruit

**Diver** · Wild · 106 HP · 208 speed · 205 move range

**Dragon Link** · Your partner deals 25% more damage and takes 25% less in Dragon Form. Team switches lock until a linked knockout. If either fighter falls, both are knocked out. See [Dragon Form](#dragon-form) for the optional transformation and its linked knockout rules.

| Slot | Move | Element | Category | Power | Cast | Range | Cooldown |
|---|---|---|---|---:|---:|---:|---:|
| 1 | Night Slash | Wild | Physical | 36 | 0.47s | 710 | 0 |
| 2 | Soul Flame | Tropical | Ranged | 38 | 0.7s | 950 | 2 |
| 3 | Eclipse | Wild | Defense | 25 | 0.67s | 750 | 2 |
| 4 | Rift Dive | Wild | Movement | 48 | 0.73s | 740 | 2 |

- **Night Slash** · Rush up to 710 units and slash the first foe you reach. (1010 units/s, 36-unit hit radius)
- **Soul Flame** · Launch a dark flame. Heal for half the damage dealt, rounded up. (745 units/s, 35-unit hit radius)
- **Eclipse** · Enemies caught in this arc deal 30% less damage through next turn. (625 units/s, 48° cone)
- **Rift Dive** · Warp up to 740 units and strike nearby foes. +12 power against targets at half HP or less.

**Court tip** · Choose a healthy partner before you transform. They can Guard or Dodge on that turn. Use Eclipse on the next turn to weaken enemies targeting them.

[Back to fighter guide](#fighter-guide)

### Grape

**Sniper** · Vine · 109 HP · 132 speed · 153 move range

**Long Shot** · Projectiles gain 5 power per 120 units traveled, up to 35 extra. See [Divide and Conquer](#divide-and-conquer) for the mini grapes and substitution rules.

| Slot | Move | Element | Category | Power | Cast | Range | Cooldown |
|---|---|---|---|---:|---:|---:|---:|
| 1 | Violet Cut | Vine | Ranged | 35 | 0.53s | 1100 | 0 |
| 2 | Dusk Dart | Vine | Ranged | 33 | 0.6s | 1075 | 1 |
| 3 | Night Haze | Berry | Defense | 38 | 0.5s | 490 | 2 |
| 4 | Deadeye | Vine | Special | 56 | 1s | 1150 | 3 |

- **Violet Cut** · Shoot a narrow dart up to 1,100 units. A longer flight increases its power. (1090 units/s, 22-unit hit radius)
- **Dusk Dart** · Cut the first foe’s damage by 30% through next turn. (960 units/s, 25-unit hit radius)
- **Night Haze** · Detonate frost in a 150-unit circle. Push foes 145 units away from its center.
- **Deadeye** · Wind up for 1 second. An 18-unit-radius bolt pierces all foes in its path. (1390 units/s, 18-unit hit radius)

**Court tip** · Long Shot reaches full power after a projectile travels 840 units. Push a pursuer away with Night Haze, then line up Deadeye.

[Back to fighter guide](#fighter-guide)

### Watermelon

**Juggernaut** · Vine · 138 HP · 98 speed · 130 move range

**Pressure** · Store lost HP as pressure, up to 80. Rage Burst spends it for bonus power.

| Slot | Move | Element | Category | Power | Cast | Range | Cooldown |
|---|---|---|---|---:|---:|---:|---:|
| 1 | Rind Roll | Vine | Physical | 43 | 0.73s | 680 | 0 |
| 2 | Seed Cannon | Vine | Ranged | 51 | 0.83s | 1050 | 1 |
| 3 | Rage Burst | Vine | Special | 29 | 0.8s | 740 | 1 |
| 4 | Fresh Slice | Shell | Defense | N/A | 0.7s | N/A | 3 |

- **Rind Roll** · Roll up to 680 units. +12 power while at half HP or less. (790 units/s, 46-unit hit radius)
- **Seed Cannon** · Launch a heavy seed up to 1,050 units. Aim ahead of moving foes. (700 units/s, 46-unit hit radius)
- **Rage Burst** · Release a wide wave. Spend all pressure on cast for +1 power per 2 stored HP, up to +40. (580 units/s, 66° cone)
- **Fresh Slice** · Heal 35 HP and clear Slow and Weak. Stored pressure stays intact.

**Court tip** · Watch your Pressure after taking a hit. Fresh Slice buys time without spending it. Aim Rage Burst carefully because a miss still spends it.

[Back to fighter guide](#fighter-guide)

### Strawberry

**Grenadier** · Berry · 112 HP · 168 speed · 190 move range

**Bullseye** · Ground blasts gain 15 power against foes within 60 units of the center. See [Clone Swarm](#clone-swarm) for decoy rules.

| Slot | Move | Element | Category | Power | Cast | Range | Cooldown |
|---|---|---|---|---:|---:|---:|---:|
| 1 | Berry Bomb | Berry | Ranged | 34 | 0.97s | 685 | 0 |
| 2 | Shrapnel | Orchard | Ranged | 24 × 3 | 0.57s | 805 | 2 |
| 3 | Sugar Mine | Berry | Special | 38 | 1.6s | 790 | 2 |
| 4 | Backdraft | Berry | Defense | 32 | 0.4s | 470 | 1 |

- **Berry Bomb** · Explode at the marker in a 105-unit circle. The center deals 15 extra power.
- **Shrapnel** · Fire 3 fragments in a fan. Each fragment can hit the same foe at close range. (805 units/s, 22-unit hit radius)
- **Sugar Mine** · After 1.6 seconds, hit a 165-unit circle. Slow movement by 35% next turn.
- **Backdraft** · Blast a wide arc in front of you and push foes back 180 units. (700 units/s, 86° cone)

**Court tip** · Aim Berry Bomb just beyond an incoming fighter. If two opponents group together, Sugar Mine can slow both for your next attack.

[Back to fighter guide](#fighter-guide)

### Coconut

**Disruptor** · Shell · 135 HP · 121 speed · 158 move range

**Anchored** · Immune to pushes and pulls. On knockout, fire 16 white needles at 15 power each. Last Stand replaces this volley with 25-power needles when the shell breaks. See [Last Stand](#last-stand) for the automatic shell break.

| Slot | Move | Element | Category | Power | Cast | Range | Cooldown |
|---|---|---|---|---:|---:|---:|---:|
| 1 | Shell Bash | Shell | Physical | 46 | 0.57s | 715 | 0 |
| 2 | Snowball | Shell | Ranged | 49 | 0.7s | 1020 | 1 |
| 3 | Ring Out | Wild | Special | 44 | 0.63s | 915 | 3 |
| 4 | Ice Armor | Shell | Defense | N/A | 0.4s | N/A | 3 |

- **Shell Bash** · Roll up to 715 units. Push the first foe 110 units away. (985 units/s, 45-unit hit radius)
- **Snowball** · Fire a snowball that reduces movement by 35% next turn. (840 units/s, 41-unit hit radius)
- **Ring Out** · Force a surviving foe to switch with their first reserve after this turn. Guard and Dragon Link block the switch. (905 units/s, 40-unit hit radius)
- **Ice Armor** · Heal 28 HP and take 35% less damage through next turn.

**Court tip** · Ring Out can interrupt a charged Pineapple’s plans for the next turn. The charge stays ready on the bench.

[Back to fighter guide](#fighter-guide)

### Lemon

**Speedster** · Citrus · 96 HP · 390 speed · 305 move range

**Slipstream** · Dodge has no cooldown. Chain dodges on consecutive turns.

| Slot | Move | Element | Category | Power | Cast | Range | Cooldown |
|---|---|---|---|---:|---:|---:|---:|
| 1 | Spark Shot | Citrus | Ranged | 37 | 0.4s | 945 | 0 |
| 2 | Zing Warp | Citrus | Movement | 37 | 0.37s | 610 | 1 |
| 3 | Flash Step | Citrus | Movement | 38 | 0.33s | 810 | 1 |
| 4 | Crossfire | Tropical | Special | 21 × 3 | 0.47s | 770 | 2 |

- **Spark Shot** · Fire a fast spark. +12 power against Slow or Weak foes. (1040 units/s, 24-unit hit radius)
- **Zing Warp** · Blink up to 610 units and shock foes in a 118-unit landing circle.
- **Flash Step** · Dash through foes up to 810 units. Hits each foe in the lane once. (1160 units/s, 38-unit hit radius)
- **Crossfire** · Fan out 3 burning sparks. Each spark can hit the same foe at close range. (930 units/s, 21-unit hit radius)

**Court tip** · Flash Step can end behind a rival. Use that angle to line up Crossfire at close range or dodge back to safety.

[Back to fighter guide](#fighter-guide)

### Orange

**Skirmisher** · Citrus · 97 HP · 335 speed · 276 move range

**Momentum** · Walk at least 140 units before casting to add 13 power to that attack.

| Slot | Move | Element | Category | Power | Cast | Range | Cooldown |
|---|---|---|---|---:|---:|---:|---:|
| 1 | Zip Cut | Citrus | Physical | 33 | 0.5s | 720 | 0 |
| 2 | Peel Disc | Citrus | Ranged | 31 | 0.6s | 990 | 1 |
| 3 | Cinder Kick | Orchard | Special | 44 | 0.77s | 615 | 2 |
| 4 | Sun Drop | Citrus | Movement | 31 | 0.6s | 555 | 2 |

- **Zip Cut** · Sprint to the marker. Cut the first foe in your path and push them 65 units. (1180 units/s, 34-unit hit radius)
- **Peel Disc** · Throw a spinning disc through all rivals in its path. A long run before release boosts each hit. (1090 units/s, 28-unit hit radius)
- **Cinder Kick** · Kick the first foe back 180 units. Aim across the court to knock them into a partner’s attack. (1020 units/s, 42-unit hit radius)
- **Sun Drop** · Warp to the marker and strike a 115-unit circle. Only walking builds Momentum.

**Court tip** · Choose a route close to the edge of your move ring. Walk sideways to line up Peel Disc and build Momentum before it leaves your hand.

#### Blood Orange

Orange’s red drop marks its **Mutation**. It shares the slot with Black Diamond Apple. Select **Blood Orange** below your lineup to equip it. A crimson button with a checkmark confirms the choice. Select it again to keep regular Orange. In a shared draft, this option appears after both teams finish picking. The Mutation stays secret until it happens. It works alongside any Ultimate, and using it in Competitive Draft leaves the option available in later rounds.

Orange transforms permanently at the start of its **sixth active turn**. Bench time pauses the count. An immediate switch counts for the incoming fruit. A fruit that arrives at the end of a turn starts counting on the next turn.

Blood Orange keeps its current HP and walking ability. It takes **2× incoming damage** and loses Momentum, all four regular moves, Dodge, Guard and Switch.

**Bloodlust** drains **30 HP** at the end of each turn Blood Orange spends on the field, starting with its first turn in the new form. The drain happens after healing, even if Blood Moon misses or Transfusion has no target. Shields and damage multipliers cannot change it. Bloodlust can knock out Blood Orange and take a linked Dragonfruit with it.

Both Citrus moves have no HP cost or cooldown.

| Move | Effect | Cast |
|---|---|---|
| **Blood Moon** | Aim anywhere on the court. Hit every enemy within **350 units** of that point for **60 power**. Each direct knockout restores **20 HP** to Blood Orange before Bloodlust. A knockout before release cancels the attack. | 2s |
| **Transfusion** | Heal one active teammate for up to **90 HP**. | 0.4s |

Blood Moon can heal up to Blood Orange’s maximum HP. Each split Grape counts separately. Strawberry’s decoys, a Coconut saved by Last Stand and a fighter lost through Dragon Form’s link give no healing. At 15 HP, a double knockout heals Blood Orange to 55 HP, leaving 25 HP after Bloodlust.

Transfusion cannot target Blood Orange itself or Coconut in Last Stand. If your target switches, the incoming fighter receives the heal.

[Back to fighter guide](#fighter-guide)

### Lime

**Pacesetter** · Citrus · 99 HP · 308 speed · 262 move range

**Fresh Legs** · Tailwind clears Slow and resets Dodge for all active allies.

| Slot | Move | Element | Category | Power | Cast | Range | Cooldown |
|---|---|---|---|---:|---:|---:|---:|
| 1 | Sour Jet | Citrus | Ranged | 29 | 0.43s | 925 | 0 |
| 2 | Cold Snap | Berry | Movement | 33 | 0.57s | 585 | 2 |
| 3 | Tailwind | Citrus | Defense | N/A | 0.3s | N/A | 3 |
| 4 | Lime Lift | Citrus | Defense | 30 | 0.47s | 565 | 1 |

- **Sour Jet** · Weaken the first foe. They deal 30% less damage through next turn. (995 units/s, 30-unit hit radius)
- **Cold Snap** · Blink to the marker. Foes near the landing move 35% less next turn.
- **Tailwind** · Heal all active allies for 10 HP. All gain 35% walk speed, stride and dodge range for the next 2 turns.
- **Lime Lift** · Sweep a broad arc and push foes back 115 units to give your partner room. (740 units/s, 78° cone)

**Court tip** · Use Tailwind while your partner dodges. They can dodge again next turn, this time with extra range. Try it with Orange to make reaching Momentum easier.

[Back to fighter guide](#fighter-guide)

### Pear

**Bruiser** · Orchard · 121 HP · 236 speed · 218 move range

**Impact Shield** · After each dash hit, take 35% less damage through next turn. See [Three’s a Crowd](#threes-a-crowd) for reserve rules.

| Slot | Move | Element | Category | Power | Cast | Range | Cooldown |
|---|---|---|---|---:|---:|---:|---:|
| 1 | Pulp Charge | Orchard | Physical | 36 | 0.63s | 710 | 0 |
| 2 | Shield Break | Wild | Physical | 41 | 0.43s | 655 | 2 |
| 3 | Seed Spray | Orchard | Ranged | 20 × 3 | 0.53s | 620 | 1 |
| 4 | Core Slam | Orchard | Special | 39 | 0.87s | 410 | 2 |

- **Pulp Charge** · Rush into the first foe and knock them back 190 units. (980 units/s, 48-unit hit radius)
- **Shield Break** · Strip Guard and Barrier before your hit. Follow up with a teammate’s attack. (1110 units/s, 45-unit hit radius)
- **Seed Spray** · Fire 3 seeds in a wide fan. All 3 can hit at close range. (850 units/s, 25-unit hit radius)
- **Core Slam** · Slam a 155-unit circle. Gain 12 power against Slow or Weak foes.

**Court tip** · Time Shield Break to land before a teammate’s heavy hit. After the dash, Impact Shield protects you at close range.

[Back to fighter guide](#fighter-guide)

### Mango

**Firestarter** · Tropical · 109 HP · 162 speed · 179 move range

**Scorch** · Attacks burn active foes for 8 HP near the end of this turn and next. Guard prevents Burn.

| Slot | Move | Element | Category | Power | Cast | Range | Cooldown |
|---|---|---|---|---:|---:|---:|---:|
| 1 | Mango Flare | Tropical | Ranged | 29 | 0.53s | 985 | 0 |
| 2 | Fire Pool | Tropical | Special | 32 | 1.1s | 715 | 2 |
| 3 | Cinder Tide | Tropical | Special | 26 | 0.73s | 685 | 2 |
| 4 | Soot Veil | Shell | Defense | N/A | 0.4s | N/A | 3 |

- **Mango Flare** · Throw a fireball at the first foe in the lane and apply Burn. (890 units/s, 32-unit hit radius)
- **Fire Pool** · Ignite a 135-unit circle. Hitting a burning foe refreshes Burn.
- **Cinder Tide** · Send a burning wave through all foes in its path. Burn does not stack. (630 units/s, 63° cone)
- **Soot Veil** · All active allies heal 12 HP and lose Burn and Mark. Take 35% less damage through next turn.

**Court tip** · Place Fire Pool where two enemies will meet. Burn can finish a survivor late in the turn, but a switch can spare them the second tick.

[Back to fighter guide](#fighter-guide)

### Kiwi

**Trapper** · Wild · 101 HP · 194 speed · 198 move range

**Spotter** · Mark foes through next turn. The next hit spends the mark for 8 extra power.

| Slot | Move | Element | Category | Power | Cast | Range | Cooldown |
|---|---|---|---|---:|---:|---:|---:|
| 1 | Pin Shot | Wild | Ranged | 30 | 0.3s | 955 | 0 |
| 2 | Snare | Wild | Defense | 25 | 0.57s | 670 | 2 |
| 3 | Vine Lash | Vine | Special | 26 | 0.63s | 610 | 1 |
| 4 | Thorn Hop | Wild | Movement | 29 | 0.53s | 575 | 2 |

- **Pin Shot** · Fire a fast pin to mark a foe before your partner’s hit. (1280 units/s, 22-unit hit radius)
- **Snare** · Mark foes inside a 146-unit circle and cut their movement by 35% next turn.
- **Vine Lash** · Mark foes in the cone and pull them 110 units toward the launch point. (715 units/s, 62° cone)
- **Thorn Hop** · Teleport into a group. Mark nearby foes and reduce their damage by 30% through next turn.

**Court tip** · Pin Shot casts quickly. Pair it with a slower shot so your partner can spend the mark immediately. Snare also sets up bonus damage from Lemon’s Spark Shot.

[Back to fighter guide](#fighter-guide)

### Cherry

**Demolitionist** · Berry · 108 HP · 195 speed · 210 move range

**Chain Reaction** · An explosion sets off your other bombs within its radius at 20% extra power. The bonus does not stack.

| Slot | Move | Element | Category | Power | Cast | Range | Cooldown |
|---|---|---|---|---:|---:|---:|---:|
| 1 | Cherry Bomb | Berry | Ranged | 34 | 0.47s | 1200 | 0 |
| 2 | Sticky Surprise | Berry | Special | 53 | 0.4s | 1010 | 2 |
| 3 | Minefield | Berry | Special | 30 | 0.63s | 1150 | 2 |
| 4 | Detonate | Berry | Special | N/A | 0.03s | N/A | 0 |

- **Cherry Bomb** · Bounce once off a wall. Explode on contact, at the second wall or at maximum range. Blast radius 120. (815 units/s, 19-unit hit radius)
- **Sticky Surprise** · Stick to the first foe. Explode 1 second into next turn within 135 units. Switching drops the bomb. (860 units/s, 24-unit hit radius)
- **Minefield** · Place three mines. Each triggers within 65 units and blasts a 112-unit circle. Lasts three turns including placement.
- **Detonate** · Immediately fire all your mines and sticky bombs. Nearby explosives chain at +20% power.

**Court tip** · Space mines 80 to 110 units apart. Fire Cherry Bomb into the first mine to start a chain, or use Detonate before the opponent moves.

[Back to fighter guide](#fighter-guide)

### Peach

**Enchanter** · Orchard · 105 HP · 175 speed · 190 move range

**Sweet Aroma** · At turn end, heal each other active ally within 340 units for 10 HP. If at least one is in range, Peach also heals 6 HP once.

| Slot | Move | Element | Category | Power | Cast | Range | Cooldown |
|---|---|---|---|---:|---:|---:|---:|
| 1 | Petal Shot | Orchard | Ranged | 13 × 5 | 0.47s | 925 | 0 |
| 2 | Sweet Embrace | Orchard | Defense | N/A | 0.23s | N/A | 3 |
| 3 | Attraction | Orchard | Special | 30 | 0.73s | 785 | 1 |
| 4 | Blossom Swap | Orchard | Movement | N/A | 0.2s | N/A | 2 |

- **Petal Shot** · Fire five petals in a fan. Each can hit once. (835 units/s, 18-unit hit radius)
- **Sweet Embrace** · Choose an active ally. They deal 50% more and take 35% less damage through next turn.
- **Attraction** · Pull enemies in a 190-unit circle up to 150 units toward its center.
- **Blossom Swap** · Swap places with an active ally before most attacks. Both stop walking, keep their aims and gain a 50% barrier for the rest of this turn.

**Court tip** · End the turn within 340 units of your partner so Sweet Aroma heals you both. Use Blossom Swap to shield an ally from a predicted shot.

[Back to fighter guide](#fighter-guide)

### Starfruit

**Trickster** · Wild · 92 HP · 230 speed · 245 move range

**Reflection** · Shooting Star gains 15% damage per wall bounce, up to 45%.

| Slot | Move | Element | Category | Power | Cast | Range | Cooldown |
|---|---|---|---|---:|---:|---:|---:|
| 1 | Shooting Star | Wild | Ranged | 33 | 0.37s | 2450 | 0 |
| 2 | Starfall | Wild | Special | 19 | 0.6s | 1150 | 2 |
| 3 | Light Speed | Citrus | Movement | 35 | 0.3s | 980 | 1 |
| 4 | Mirror Gate | Wild | Special | N/A | 0.17s | 1150 | 2 |

- **Shooting Star** · Ricochet up to three times. Aim at a wall to bank the shot. (1120 units/s, 20-unit hit radius)
- **Starfall** · Mark five spots. Stars strike in order every 0.3 seconds. Each can hit the same foe.
- **Light Speed** · Dash through enemies for 980 units. Bounce off up to two walls. Hit each enemy once. (1290 units/s, 36-unit hit radius)
- **Mirror Gate** · Place two portals through next turn. Projectiles from either team cross once, keeping their direction and remaining range.

**Court tip** · Bank Shooting Star off a side wall for extra power. Put a gate in front of an enemy shooter to redirect their next volley.

[Back to fighter guide](#fighter-guide)

### Durian

**Sentinel** · Shell · 145 HP · 135 speed · 150 move range

**Thorn Armor** · Return 20% of physical damage taken to the attacker. Reflections cannot trigger another reflection.

| Slot | Move | Element | Category | Power | Cast | Range | Cooldown |
|---|---|---|---|---:|---:|---:|---:|
| 1 | Spike Roller | Shell | Movement | 40 | 0.4s | 655 | 0 |
| 2 | Thorn Barrage | Shell | Ranged | 14 × 5 | 0.43s | 910 | 2 |
| 3 | Counter Stance | Shell | Defense | N/A | 0.03s | N/A | 3 |
| 4 | Rotten Ground | Shell | Special | 12 | 0.3s | 1150 | 2 |

- **Spike Roller** · Roll through foes and knock each one 115 units away from your starting point. (910 units/s, 43-unit hit radius)
- **Thorn Barrage** · Shoot five spikes in a narrow fan. Close the gap to land several hits. (905 units/s, 16-unit hit radius)
- **Counter Stance** · Reduce damage by 60% this turn. At turn end, return the damage prevented (up to 75) to each foe within 290 units.
- **Rotten Ground** · Poison a 165-unit circle for three turns including this one. Foes inside take a hit once each turn and walk 30% slower.

**Court tip** · Roll through clustered enemies. If a heavy hit is coming, move toward the attacker during Counter Stance so they finish inside the return wave.

[Back to fighter guide](#fighter-guide)

### Passionfruit

**Cultivator** · Vine · 102 HP · 210 speed · 215 move range

**Cross-Pollination** · An attack plants a visible seed on each unseeded enemy it hits. The next direct hit from Passionfruit or a teammate consumes that seed, adds 10 power before multipliers and heals the hitter for 5 HP. A hit that consumes a seed cannot plant another on that enemy.

A seed expires at the end of the following turn. Guard blocks planting and triggering while it holds. Burn, poison, field damage, reflections and knockout effects leave seeds and wards intact. Healing is capped at maximum HP. A shattered Coconut cannot heal.

| Slot | Move | Element | Category | Power | Cast | Range | Cooldown |
|---|---|---|---|---:|---:|---:|---:|
| 1 | Thornline | Vine | Ranged | 32 | 0.2s | 1100 | 0 |
| 2 | Petal Step | Berry | Movement | 32 | 0.33s | 540 | 2 |
| 3 | Twin Bloom | Vine | Special | 22 × 2 | 0.5s and 1.3s | Court | 2 |
| 4 | Briar Ward | Vine | Defense | 14 heal | 0.13s | Any active ally or self | 2 |

- **Thornline** · A piercing thorn travels at 1,220 units per second with a 30-unit hit radius. Each foe on the line can be seeded or trigger a bloom.
- **Petal Step** · Teleport and strike in a 126-unit radius at the destination. Consume any seed on landing to reset the cooldown immediately.
- **Twin Bloom** · Mark two points at least 125 units apart. Both explosions have a 110-unit radius. Catch an unseeded foe in both bursts for 22 + 22 + 10 = 54 power before modifiers. You can also cover a dodge route with the second burst.
- **Briar Ward** · Select yourself or one active teammate. Immediately heal 14 HP and cut the next direct hit this turn by 50%. That hit also plants or refreshes a seed on the attacker. The ward expires at turn end even if untouched.

**Court tip** · Fire Thornline before Pineapple’s Solar Beam or plant seeds the turn before a charged shot. A mini grape that triggers a bloom can recover 5 HP. A transformed Dragonfruit doubles the bonus to 20 power before type and defense modifiers. Each seed pays out once, so stagger your attacks.

[Back to fighter guide](#fighter-guide)
