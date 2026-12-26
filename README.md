# The Heist

**A test add-on for [Aura Points](https://github.com/ToastbutBuried/aura-points), not a finished release.** You and your friends rob a guarded estate with your bare hands and carry the loot out in your arms. It is its own mod with its own jar (`betaidea`) and changes nothing in Aura Points itself.

![A guard in the villa, and the Golden Toast in the vault](images/heist.jpg)

> **0.2.0 is an untested release.** The six new classes went out without a final test. Expect bugs, and keep a backup of your world.

## Install
- Minecraft **1.21.1**, **NeoForge**, and **Aura Points 6.0.1** or newer
- Download the jar from [Releases](https://github.com/ToastbutBuried/aura-points-heist/releases) and put it into `mods`, on the server and for everyone who wants to play
- Friends without this jar can still join the server, they just can't go on a heist or pick a class
- It does not update itself

To remove it: run `/heist stop`, stop the server, delete the jar.

## A run
1. `/heist` opens the board. Pick a job: **Easy**, **Greedy** or **Stupid**. Friends join by clicking in chat.
2. You arrive at your cart outside the estate, in its own dimension. Blocks don't break, nobody dies, nobody loses items, and weapons do nothing.
3. Sneak past the guards or take them down, and find things worth stealing. Vases break, the chicken clucks, the big bell needs two people.
4. Noise raises the alarm, and so does every aura you cast. First they search, then the gates close, then the Owner comes home.
5. The vault holds the **Golden Toast**. One of the guards has the key.
6. Bring it all to the cart and ring its bell to leave.

Rooms, loot and patrols are different every night, and each night has a twist. You earn cash (never aura points) for trophies and three extra techniques.

## Bare hands
These work everywhere, with an empty main hand:

| Input | Move |
|---|---|
| Left click x3 | jab, cross, heavy kick |
| Sprint + left click | flying kick |
| Falling + left click | axe kick |
| Hold right click (both hands empty) | guard; raise it just before a hit to parry |
| Left click on a staggered target | finisher |
| Sneak behind a mob that hasn't noticed you + left click | silent takedown |
| **H** | pick up a mob, a friend or loot, and put it down again |
| Left click while carrying | throw (hold it for loot) |

## Classes (new in 0.2.0, untested)
Pick one with `/class`, or none. A class is how you fight, next to your aura. Each has 3 levels, opened by doing things with it; levels bring new moves, never more damage. Classes rest during a heist and in the arena, duels, waves and rifts.

| Class | Needs | What it does |
|---|---|---|
| Bulwark | a shield | stores hits blocked just in time and bashes them back, leaps in front of friends, throws the shield |
| Freerunner | nothing | slides, vaults, rolls off falls, runs along walls |
| Monster Hunter | axe, sword or bow | studies an enemy, then breaks its weak spots |
| Field Cook | food and a campfire | cooks dishes and throws them to friends |
| Loot Goblin | an empty hand | picks pockets |
| Duelist | a sword | parries just in time and strikes back; parried arrows stop and drop |

## Commands
| Command | What it does |
|---|---|
| `/heist` | the board |
| `/class` | pick a class, see its moves and your progress |
| `/heist cart` | stuck? Back to the cart |
| `/heist leave` | go home |
| `/heist stop` | ends the run (operators) |

Settings are in `config/betaidea.json`; `/heist reload` loads them again (operators).

## Not tested yet
- All six classes together, and Bulwark and Duelist as a whole
- Together with Punchy or Not Enough Animations, which also change your arms in first person
- With shaders
- With more than 2 players

License: GPL-3.0-or-later
