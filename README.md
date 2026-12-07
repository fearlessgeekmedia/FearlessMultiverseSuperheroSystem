# Fearless Superhero Multiverse System

A point-buy ruleset for a retro, menu-driven superhero RPG where you build your own hero, balance a civilian life, and fight villains tactically.

**Status:** Draft v0.2

## License and credit

This ruleset is open for anyone to use, share and adapt, including commercially, as long as you give credit to Fearless Geek Media. It is released under the [Creative Commons Attribution 4.0 International license (CC BY 4.0)](LICENSE.md).

Suggested credit line:

> Based on the Fearless Superhero Multiverse System by Fearless Geek Media, licensed under CC BY 4.0.

## The Multiversal Mastermind

In tabletop play, the game master is called the Multiversal Mastermind.

- The Mastermind decides how long a campaign runs.
- The Mastermind decides whether players author their own villains and scenarios, or only heroes.
- The Mastermind sets scenario-specific difficulties, Pay rewards and prices where this ruleset does not prescribe fixed values.
- In the computer game, the game takes the Mastermind's role and the player builds only the hero.

## Hero creation

Every new hero starts with **100 build points** to spend on stats and powers, plus bonus points from flaws. Cosmetic choices do not cost points.

### Stats

All four stats start at **3 for free**. Raising a stat above 3 costs **3 build points per level**. No stat may exceed 10 during character creation.

| Stat | Covers | Range |
| --- | --- | --- |
| Might | Strength, toughness, melee damage | 3-10 |
| Speed | Reflexes, turn order, dodging | 3-10 |
| Brains | Tech, investigation, energy pool | 3-10 |
| Nerve | Willpower, charm, energy pool | 3-10 |

Build-point cost is calculated from the number of levels purchased above the free starting value. For example, raising Might from 3 to 6 costs 9 points.

### Derived values

Calculate these values after assigning stats:

- **Health:** Might x 5 + 10
- **Energy:** Nerve x 3 + Brains x 2
- **Initiative:** Speed + 1d6

Health and Energy cannot exceed their calculated maximums. Temporary effects may change current values but do not change these maximums unless an effect explicitly says otherwise.

### Look and voice

Choose a mask, outfit color and a set of dialogue lines (bold, calm, wisecracking). These choices affect presentation and conversation text, not game statistics, and cost no points.

## Powers

Choose up to **4 different powers**. Each power has a rank from 1 to 5. Each rank costs **8 build points**, so a rank-3 power costs 24 points in total. A power starts at rank 1; its full rank cost is paid during character creation.

Using a power costs Energy equal to its rank unless its description says otherwise. A hero cannot use a power if they do not have enough Energy.

| Power | Governing stat | Effect |
| --- | --- | --- |
| Blast | Brains | Ranged energy attack. On a hit, deals rank x 4 + Brains damage. |
| Brawn | Might | Enhanced melee attack. On a hit, deals rank x 4 + Might damage. |
| Barrier | Nerve | Reduces the next hit's damage by rank x 3. It lasts until the start of your next turn or until it absorbs one hit, whichever comes first. |
| Surge | Speed | Choose one: gain +rank to your next defense roll, or take one additional action immediately. The additional action cannot be another Surge action. |
| Flight | Speed | Move freely around the battlefield and ignore ground-based hazards and attacks that explicitly require a grounded target. Flight does not make the hero immune to ranged attacks. |
| Mind Link | Nerve | Read surface emotions or influence a conversation. Add the power's rank to a qualifying conversation roll. It does not automatically control another character. |
| Shapeshift | Brains | Change appearance to imitate a person or assume another form. Add the power's rank to checks to disguise yourself or pass as the imitated form. It does not automatically copy memories or abilities. |
| Gadgets | Brains | Use specialized single-use devices purchased with Pay. The rank sets the maximum gadget tier available; the Mastermind defines gadget effects and prices before play. |

A power's governing stat is added to its damage only when the power deals damage. For non-damaging powers, use the effect described above. A power's rank never adds to a hit roll unless its description explicitly says so.

Each power also has a look the player picks, such as flame, ice or lightning, which changes the animation but not the numbers.

## Flaws

Take up to **2 flaws**. Each flaw grants **10 additional build points** during character creation. A flaw must have a meaningful effect in play; it cannot be selected solely for the points.

| Flaw | When it bites |
| --- | --- |
| Hot Temper | When Health is at or below half its maximum, the Calm emotional state is unavailable. |
| Secret Identity | A civilian mistake can expose the hero's identity and raise villain interest. The Mastermind establishes the consequences when exposure occurs. |
| Rival | A recurring villain targets the hero's civilian life and may create additional complications. |
| Fragile | Maximum Health is reduced to 75% of its normal value (round down). The hero gains +1 Speed, which cannot raise Speed above 10 during character creation. |
| Weakness | Choose one damage type with the Mastermind. Damage of that type is doubled after other damage reductions are applied. |
| Day Job | The hero must complete required work obligations on workdays. Missing one costs Pay as determined by the Mastermind and may create further consequences. |

A flaw's consequences should occur often enough to matter, but should not remove the player's ability to participate in the game. The Mastermind should agree with the player on any details the table leaves open before the campaign begins.

## Daily life loop

Each in-game day has a number of action slots set by the game or the Mastermind. An action slot represents a meaningful civilian activity or other time-consuming choice.

- **Obligations:** Clock in at the day job, buy food, pay rent, or visit a contact. Completing an obligation may earn Pay or provide another stated benefit. The Mastermind or game defines the reward and any cost.
- **Crises:** A villain attack or disaster appears on the map. Responding to a crisis ends the day's remaining civilian action slots.
- **Fame:** Earned by winning fights and rescuing civilians. Spend 10 Fame to raise one stat or one power by one level, subject to the maximum ranks in this ruleset.
- **Pay:** Earned from obligations and other stated rewards. Spend it on gadgets, rent and healing. The game or Mastermind sets prices and rewards.
- **Neglect:** Skipped obligations may cost Pay or trigger consequences tied to a flaw, such as Day Job or Rival. A skipped obligation does not automatically trigger every flaw.

Fame and Pay are separate resources. Fame cannot be spent as Pay, and Pay cannot be spent as Fame.

## Stage structure

The computer game is built from stages instead of a fixed count of days. A stage is one story arc, such as a villain plot, and the campaign is about 20 stages (tentative).

1. **Setup:** The hero receives 4 action slots for obligations and conversations while the crisis builds.
2. **Escalation:** The villain's plan advances when the hero skips an action slot or fails a roll that directly opposes the plan. The game should communicate the consequence of advancement.
3. **Showdown:** A turn-based fight against the villain.
4. **Aftermath:** Collect Fame and Pay, spend them, and see how flaws and choices changed the story.

The four Setup slots are the computer game's default for a stage; they are not a claim that every stage lasts exactly one in-game day. The game may explicitly represent several days within a stage if its story requires them.

In tabletop play, the Multiversal Mastermind decides how many stages a campaign has, how many action slots are available, and how much in-game time passes during each stage.

## Combat

Fights are turn-based. At the start of combat, each combatant rolls Initiative. Highest result acts first; ties are resolved by another Initiative roll or by an agreed fixed order.

On a turn, choose one action:

| Action | Result |
| --- | --- |
| Attack | Make a basic melee attack. On a hit, deal Might damage. |
| Use Power | Use one power and pay its Energy cost. Blast and Brawn resolve as attacks; other powers resolve using their descriptions. |
| Defend | Reduce the next hit's damage by half (round down) and recover 2 Energy. The defense benefit ends after it reduces one hit or at the start of your next turn. |
| Talk | Open a short conversation with the opponent (see Conversations). |
| Retreat | Make an opposed Speed check against the opponent. On a success, leave the encounter; on a failure, the action is lost. The Mastermind determines whether retreat is possible in the current situation. |

### Resolving attacks

For an attack, the attacker rolls **1d6 + Speed**. The target rolls **1d6 + Speed** as the defense roll. If the attack total is equal to or greater than the defense total, the attack hits. Otherwise, it misses.

On a hit, apply the damage specified by the attack or power. Damage cannot reduce Health below 0.

- **Barrier:** If active, subtract Barrier rank x 3 from the damage of the next hit. Damage cannot be reduced below 0.
- **Defend:** If the target is Defending, halve the damage after applying Barrier (round down).
- **Weakness:** If the target has a matching Weakness, double the remaining damage after reductions.
- Apply these steps in the order shown: Barrier, Defend, Weakness.

A hero at 0 Health is defeated and cannot take further actions in that encounter. In the computer game, defeat costs the hero one recovery day before they can resume normal activities. In tabletop play, the Mastermind determines an appropriate recovery interval and any consequences. Defeat does not automatically mean death.

## Conversations

Every conversation is a menu. Pick an emotional state and a goal, and the game selects the matching line from the hero's dialogue set.

- **Emotional states:** Calm, Angry, Friendly, Intimidating, Pleading.
- **Goals:** Learn something, Persuade, Calm the other side, Stall for time, Get a favor.
- **Resolution:** Roll **1d6 + Nerve** against the other character's difficulty. The Mastermind or game sets the difficulty based on the situation. Mind Link adds its rank to a qualifying conversation roll, provided the hero pays its Energy cost.
- **Flaw hooks:** Hot Temper makes Calm unavailable while Health is at or below half its maximum. Secret Identity may impose a penalty when talking to reporters or others who could expose the hero.

Success moves the story toward the chosen goal. Failure branches the story, such as a villain escaping or a contact turning hostile. The consequence should fit the goal and the situation; failure does not always have to mean the worst possible outcome.

## Rules precedence and open design items

When rules appear to conflict, use this order:

1. A specific power or flaw rule takes precedence over a general rule.
2. The Combat and Conversations procedures take precedence over descriptive examples.
3. The Multiversal Mastermind makes a ruling for details not covered here, aiming for consistency.

The following values are intentionally left to the game or Mastermind and should be established before they matter in play:

- Pay rewards, prices, rent, healing costs and the exact consequences of missed obligations.
- The number of action slots on a normal in-game day outside the computer game's four-slot Setup.
- Gadget effects, gadget prices and the gadget tier list.
- Scenario difficulties, damage types and the consequences of identity exposure.
- The exact Fame rewards for fights and rescues.

The computer game campaign length remains approximately 20 stages and is tentative. How many in-game days occur within a stage is determined by the story and game design.

## Design decisions

- Dice are rolled randomly in play, not replaced by fixed averages.
- The character-creation build budget is 100 points before flaw bonuses.
- Stats start at 3 for free; increases cost 3 points per level.
- Powers cost 8 build points per rank, with a maximum of 4 different powers.
- The computer game lets the player create only the hero.
- Campaign length is left to the Mastermind in tabletop play.
- The computer game campaign is about 20 stages (tentative).
