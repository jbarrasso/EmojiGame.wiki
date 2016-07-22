## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)

---

### Game Design

#### Objective
"EmojiGame is an RPG adventure-styled platformer. It's main inspirations come from games like Super Marios Bros/Paper Mario and Animal Crossing. The full concept, which originally included a customizable/upgradable "home base" with NPCs, quests, puzzles, and a thoughtful storyline, will be heavily narrowed down for the Make School Summer Academy. The "beta" or first version will include a few side-scrolling levels and explorable areas. The core gameplay of these levels will be to dodge/defeat enemies (and eventually bosses) in order to collect rewards. Later iterations and improvements to the game will make use of these rewards to complete quests, unlock new levels, and/or earn coin/gold (which in turn can be exchanged for collectable items for the home base or temporary/permanent power-ups). 

#### Gameplay Mechanics
For the scope of the summer, "EmojiGame" will consists of several explorable areas wherein the main character solves puzzles and/or dodges/defeats enemies to complete levels. The full extent of player control will be executed by tapping/swiping the screen to roll the character left/right or to jump up. 

#### Level Design
In some cases, a level may require a player to advance by interacting with in-game objects like springs/ropes/catapults etc that may manipulate player movement or control to some extent (increase speed/reduce gravity etc). The main goal is to interesting levels that provoke thought and encourage thinking-outside-the-box in order to complete (think "That Level Again" or "Limbo"). All interactions/movements will be handled by the SpriteKit Physics Engine. 

[Back to top ^](#)

---

### Technical

#### Scenes
* Each new level or explorable area will require a new scene. The reasoning behind this is because each area will have unique features and mechanics.

#### Controls/Input
The main character interactions with things in the game by rolling into or near them. The user controls this easily by swiping/tapping on the screen. In some cases, a level might require the user to execute quick taps in succession or multiple taps simultaneously. The built-in functions touchesBegan, touchesMoved, and touchedEnded will handle all of these inputs.

#### Classes/SKS
* Classes
  * The main character and enemies will have their own classes. This is required because each will have their own unique movements. For instance, one level include banana-throwing monkeys. A Monkey class is implemented in order to create unpredictable and advanced throwing mechanics (how much impulse
* SKS
  * [list SKS files you will need to create]

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 7/25 - 7/31

* [goals for the week, should be finishing all core gameplay]

#### Week 8/1 - 8/7

* [goals for the week]

#### Week 8/8 - 8/12
* [goals for the week, should be finishing the polish -- demo day on Saturday!]

[Back to top ^](#)