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
"EmojiGame" is an RPG adventure-styled platformer. It's main inspirations come from games like Super Marios Bros/Paper Mario and Animal Crossing. The full concept, which originally included a customizable/upgradable "home base" with NPCs, quests, puzzles, and a thoughtful storyline, will be heavily narrowed down for the Make School Summer Academy. The "beta" or first version will include a few side-scrolling levels and explorable areas. The core gameplay of these levels will be to dodge/defeat enemies (and eventually bosses) in order to collect rewards. Later iterations and improvements to the game will make use of these rewards to complete quests, unlock new levels, and/or earn coin/gold (which in turn can be exchanged for collectable items for the home base or temporary/permanent power-ups or skins). 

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
  * The main character and enemies will have their own classes. This is required because each will have their own unique behaviors. For instance, one level includes banana-throwing monkeys. A Monkey class is implemented in order to create unpredictable and advanced throwing mechanics (randomized angular/linear forces/impulses).
* SKS
  * Anything that will be implemented/iterated frequently or that is unique and requires it's own sks file. So far, I have a MonkeyTree, Banana, MainCharacter, Jungle, and GameScene sks files. It's quite easy to create such files, and they allow my code structure and level design to be quickly and easily changed just by dragging a few nodes around.

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 7/25 - 7/31

* Be 100% done with the Jungle level by this time. Next, move onto a new level/area. All mechanics/movement will have been carved out (jumping/rolling/dying/etc) by this time so this will mainly require creative thinking to create a compelling and challenging level. A way to achieve this will be to utilize the built in physics/mechanics of SpriteKit to allow me to create interesting interactions (experimenting with gravity/velocity/opacity/contacts & collisions) 

1-2 days for brainstorming and setting up the basic scene // 
2-3 days for implementing the rest of the code brainstormed in the first 1-2 days // 
2 days for user feedback/testing/cleaning things up // 
_minimum work time: 5 days, maximum work time: 7 days_

#### Week 8/1 - 8/7

* 1 week per level. Work on the new level idea.
1-2 days for brainstorming and setting up the basic scene // 
2-3 days for implementing the rest of the code brainstormed in the first 1-2 days // 
2 days for user feedback/testing/ and try to break the game looking for bugs // 
_minimum work time: 5 days, maximum work time: 7 days_

#### Week 8/8 - 8/12
* If there's time, get some polish in (animations, fades, transitions, etc). // 
2 days for polish and cleaning up // 
2 days for gathering everything together: screenshots, description, etc. // 

[Back to top ^](#)