Everything Primary Skill Evolution changes, with the numbers. The [README](https://github.com/GreenAlen22/rorr-PrimarySkillEvolution) is the short version; this page is for when you want to know exactly how a thing works. Click a section to open it.

## The Action key

The mod adds one key, **Action**. It is R by default; rebind it in Game settings > Mods tab.

What it does depends on who you play:

| Who | Action |
|---|---|
| Gunners | Starts a reload. Pressed again inside the window, makes it a Perfect Reload |
| Huntress (Strafe) | Marks the enemy nearest the cursor |
| Artificer | Sets a ring of burning chakrams around her |
| Melee | In the air: a lunge toward the cursor. On the ground: a blow that throws enemies up |

<details>
<summary><strong>Gunners</strong>: magazines, active reload, mouse aim</summary>

Commando, Bandit, Enforcer, Pilot, ROBOMANDO and Engineer can't shoot forever anymore. Every primary has a magazine, and the rounds left are shown above the primary skill icon, like `9/16`.

### Reloading

An empty magazine starts reloading by itself. Press Action to reload early, while there are still rounds left.

A bar shows up over your head, and a white marker runs across it. The colored part in the middle is the window: it takes your survivor's color and covers the middle fifth of the bar. Press Action again while the marker is inside it.

- **Hit.** The reload ends right away, the magazine is full, and you get **Perfect Reload** for 7 seconds: +25% attack speed, +10% movement speed, and 4% of the damage your primary deals comes back as health.
- **Miss.** The window turns dark red, the reload plays out to the end, and only half of the missing rounds come back.

Hit or miss, the window is gone for the next 7 seconds. Reloads during that time have no window at all, so Perfect Reloads can't be chained, and mashing the key doesn't help.

Attack speed makes reloads shorter, and the window shrinks along with the bar. It never gets shorter than about an eighth of a second, so even a very fast build has something to aim for.

![Active reload](https://raw.githubusercontent.com/GreenAlen22/rorr-PrimarySkillEvolution/main/reload.gif)

| Survivor | Primary | Magazine | Reload | Aim cone |
|---|---|:--:|:--:|:--:|
| Commando | Double Tap | 16 | 1.2 s | ±35° |
| Bandit | Blast | 6 | 1.3 s | ±25° |
| Enforcer | Riot Shotgun | 5 | 1.8 s | ±20° |
| Pilot | Clusterfire | 9 | 1.4 s | ±35° |
| Pilot | Rapid Fire | 30 | 1.6 s | ±30° |
| ROBOMANDO | SINGLE FIRE | 10 | 1.2 s | ±30° |
| Engineer | Tri-nade | 4 volleys | 1.5 s | — |
| Engineer | Mortar Barrage | 16 shells | 1.6 s | — |
| Sniper | Snipe | vanilla | vanilla | ±20° |
| Enforcer | Shrapnel Grenade | vanilla | vanilla | ±40° |

Reload times are at base attack speed. Pilot's two primaries keep separate magazines. Engineer's grenades and mortar shells count for Perfect Reload's healing.

### Mouse aim

Turn on the game's **Use Mouse Aim?** option, and primary shots fly toward the cursor instead of straight ahead.

Each gun has a cone, the last column of the table. Aim past its edge and the shot stays on the edge: a shotgun behind a shield can't fire straight up. Spread works as before.

The vanilla aiming reticle turns with the shot, so the dashed line shows where the bullet will really go. Enforcer's Shrapnel Grenade keeps its arc and just flies the way you aim. Sniper's Snipe aims too, but keeps the vanilla reload.

With keyboard aim or a gamepad nothing changes.

![Mouse aim](https://raw.githubusercontent.com/GreenAlen22/rorr-PrimarySkillEvolution/main/aim.png)

</details>

<details>
<summary><strong>Special primaries</strong>: Huntress, Loader, CHEF, Artificer</summary>

### Huntress: Strafe

Arrows fly toward the cursor, up to 25° above or below the horizontal.

Press Action to **mark** the enemy closest to the cursor. It has to be within about 4 m of the cursor. The mark is four corner brackets in your player color. Press Action with nobody near the cursor and the mark comes off. It also goes away when the target dies.

While there is a mark, an arrow flies where you shot it until it gets within about 10 m of the mark, then curves into it. On the way it passes through every other enemy.

Mark or no mark, every third hit on the same target is a critical strike and ricochets into the nearest enemy within 5 m. The count starts over if you don't hit that target for 2 seconds. Strafe arrows also go through walls up to five blocks thick.

![Strafe mark](https://raw.githubusercontent.com/GreenAlen22/rorr-PrimarySkillEvolution/main/strafe.gif)

### Huntress: Pierce, and Loader: Bullet Punch

Both attacks charge before they fire. Now the charge has a window between 70% and 85%, and a sound plays when the charge enters it. Huntress gets a bar over her head; on Loader the window is drawn right on his own charge bar.

Release inside the window and the shot goes out fully charged. Pierce's arrow comes out twice as big, hitbox included. You also get **Steady Hand**: +30% attack speed for 7 seconds, so the next charge fills faster. While it lasts, there is no window.

### CHEF: DICE

Now you can catch your cleaver. When a cleaver is coming back, a ring appears around CHEF for the last moment before it reaches him. Press the primary while the ring is there. A press a split second after the cleaver vanished still counts.

- A normal catch makes the next throw **Sharpened**: +50% damage, and the cleavers fly 25% faster and about one and a half times as far. It waits up to 10 seconds for that throw. After a catch, the ring doesn't show up for 3 seconds.
- Catch MINCE, when all nine cleavers come back together, and CHEF throws it again right away without spending his empower. MINCE has no pause between catches.

![CHEF catch](https://raw.githubusercontent.com/GreenAlen22/rorr-PrimarySkillEvolution/main/chef.gif)

### Artificer: Flame Chakrams

The chakram flies to the cursor instead of a random point: no closer than 1 m, no farther than about 10 m, and up to 30° above or below the horizontal. The rest is vanilla. It hangs there and burns, comes back cutting on the way, and goes through walls.

Action sets four burning chakrams spinning in a ring around Artificer for 4 seconds. The cooldown is 12 seconds.

</details>

<details>
<summary><strong>Melee</strong>: stamina, finisher, series, lunge, launcher</summary>

All of this works for these attacks:

| Survivor | Primary | Strikes in a full stamina bar |
|---|---|:--:|
| Acrid | Festering Wounds | 10 |
| Acrid | Corrosive Wounds | 10 |
| HAN-D | HURT | 5 |
| Miner | Crush | 10 |
| Miner | Throwing Axe | 10 |
| Mercenary | Laser Sword | 14 |
| Loader | Knuckleboom | 12 |
| Drifter | Blunt Force | 9 |
| Bandit | Whip | 6 |
| Sniper | Improvise | 5 |
| CHEF | SLICE | 8 |

Two meters appear in the top right corner, next to the timer: stamina with a lightning emblem, and rage in your survivor's color.

### Stamina

Every strike spends some stamina. A full bar is about four seconds of nonstop swinging; the last column of the table shows how many strikes that is for each attack. Stop for 2 seconds and it starts to refill. From empty to full takes 1.5 seconds.

Swing it down to zero and you get **Breathless**: −30% attack speed and −30% damage, until the bar is back to a third.

You can also get it back without stopping. Once stamina drops below a third, a bar runs over your head for 1.2 seconds with a window in the middle. Press Action or Interact while the marker is inside it:

- stamina fills up to 150%. The extra shows in gold and is spent first;
- you get **Second Wind**: +20 armor for 7 seconds.

Hit or miss, the window is gone for 7 seconds. While that bar is running, Action goes to the window, not to the lunge.

### Finisher and Rage

Strikes that hit an enemy fill the rage meter. After 30 such strikes it goes off by itself:

- an explosion around you, about 4 m to each side, deals 500% damage, knocks enemies up and stuns them for 1.5 seconds;
- your survivor's signature goes off, see the table below;
- you get **Rage** for 8 seconds: every attack deals 35% more damage and heals you for 10% of the damage dealt.

During Rage the meter drains, and strikes don't fill it. Nothing else empties it, not even dying.

| Survivor | Signature |
|---|---|
| Bandit | 2 stacks of Standoff for 15 seconds, +25% damage each |
| HAN-D | 2 drones, the kind he gets for kills |
| Miner | 10 pickaxes rain down around him, 200% damage each |
| Sniper | Marks the 6 nearest enemies within 20 m for 8 seconds. His hits on them are always critical |
| Acrid | Starts an Epidemic on the nearest enemy within 20 m |
| Mercenary | Time stops. The screen gets cut 8 times: every enemy in view takes 150% per cut and can't move. Then the screen shatters for a final 500% and a 3-second stun. Mercenary can't be hurt while it plays |
| Loader | Throws everything within 8 m sky-high, 1000% damage |
| CHEF | While Rage lasts, every kill drops a snack, a temporary food item |
| Drifter | 4 temporary items |

Every survivor's finisher also has its own look.

### Series

A style rank on the right side of the screen: a letter and a word under it. It is just for show and changes no stats.

| Rank | Word | Points needed |
|:--:|---|:--:|
| D | Drizzle | 4 |
| C | Shower | 10 |
| B | Rainstorm | 20 |
| A | Thunderstorm | 35 |
| S | Monsoon | 55 |
| SS | Typhoon | 80 |
| SSS | Deluge | 110 |

How points come in:

- Every hit on an enemy scores, whatever skill it came from. A strike or any other skill gives 1, a lunge or a launcher 2, a finisher 3.
- That gets multiplied by how hard the hit was, as a share of the enemy's health. Chip damage on a boss is worth half; taking a fifth of a Lemurian's health, one and a half times; a one-shot, three times. Because it counts the share, it weighs the same on any difficulty and with any build. A critical strike is worth 1.5 times more on top.
- A kill gives 3 points, plus 2 more for each kill before it in a streak, up to +10. Kills count as a streak if they are no more than 2 seconds apart.
- The same kind of hit more than 8 times in a row is worth 60% until you mix in something else.

And how they go:

- 2 seconds without points and the rank starts to fall, one step every 1.5 seconds.
- Getting hit drops a rank. A hit for 20% of your max health or more drops two.

### Lunge

Action in the air dashes you about 5 m toward the cursor, in any direction, up included. It hits everything on the way, and nothing can hurt you for a second after it starts.

You get one per jump, and not in the middle of a strike. The cooldown is 1.5 seconds, shown as a thin bar under your feet in your survivor's color.

### Launcher

Action on the ground: a blow around you for 100% damage that throws nearby enemies up and stuns them for 2 seconds. Only enemies that walk and fall get thrown; the rest are just stunned.

It has its own cooldown of 12 seconds, so the lunge stays ready. It shows as an orange bar under the lunge's.

![Melee HUD](https://raw.githubusercontent.com/GreenAlen22/rorr-PrimarySkillEvolution/main/melee.png)

</details>

<details>
<summary><strong>Multiplayer</strong></summary>

The mod works online. Everyone in the lobby needs it installed.

Your magazine, windows, stamina and series rank are yours alone, and other players don't see your bars. What the bars lead to is shared: buffs, Strafe arrows, chakrams, finisher effects and signatures look the same for everyone.

Multiplayer hasn't been tested much yet. If something breaks, write to Discord: greenalen22.

</details>
