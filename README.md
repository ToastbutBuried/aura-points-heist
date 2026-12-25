# The Heist

**A test add-on for [Aura Points](https://github.com/ToastbutBuried/aura-points), not a finished release.** You and your friends rob a guarded estate with your bare hands and carry the loot out in your arms. It is its own mod with its own jar (`betaidea`) and changes nothing in Aura Points itself.

![A guard in the villa, and the Golden Toast in the vault](images/heist.jpg)

## Install
- Minecraft **1.21.1**, **NeoForge**, and **Aura Points 6.0.1** or newer
- Download the jar from [Releases](https://github.com/ToastbutBuried/aura-points-heist/releases) and put it into `mods`, on the server and for everyone who wants to play
- Friends without this jar can still join the server, they just can't go on a heist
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

## Commands
| Command | What it does |
|---|---|
| `/heist` | the board |
| `/heist cart` | stuck? Back to the cart |
| `/heist leave` | go home |
| `/heist stop` | ends the run (operators) |

Settings are in `config/betaidea.json`; `/heist reload` loads them again (operators).

## Not tested yet
- Together with Punchy or Not Enough Animations, which also change your arms in first person
- With shaders
- With more than 2 players

License: GPL-3.0-or-later
