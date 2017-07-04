Welcome to the DamGame wiki!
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
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### Game Design

#### Objective
The objective of the game is to make sure that the dam doesn't collapse. To ensure this, you must fix each crack that appears on the dam. If a crack is left unfixed for certain amount of time, water will start to pour out. Many unfixed cracks will lead to the dam collapsing. 

#### Gameplay Mechanics
As you fix more cracks your score will increase, also the longer the dam will stay standing. But at the end of each gam, you will gain rewards. With those rewards you will have the ability to upgrade tools and unlock new tools. And with new and improved tools you can help make the dam last longer, lasting longer will increase you rewards.

#### Level Design
A typical game will have a dam that takes up a majority of the screen, tools that appear at the bottom of the screen, and the rest will be aesthetics. Also if you leave a crack unfixed, there will be an animation showing water pouring out. 

[Back to top ^](#)

---

### Technical

#### Scenes
There will be two screen in this game, a mainMenu and a gameScene. The mainMenu will only have instructions and and a button, which will lead you to the gameScene. On the gameScene is the game itself, with all the core mechanics. After the MVP, there will be toolsMenu were players can upgrade and buy new tools.

#### Controls/Input
There will be only 2 controls, swiping to throw away and tapping to fix. If there is a tool that is not needed, you swipe down to throw that tool away. However if there is tool that is necessary, you must tap the crack you want to fix.

#### Classes/SKS
* Classes
  * The required classes that must be implemented are the gameScene, mainMenu, and a class that will create random cracks.
* SKS
  * For this game, there will need to be a gameScene, mainMenu Scene, and a an animationScene. 

[Back to top ^](#)

---

### MVP Milestones
The MVP will just be a dam fixing game without special animations and very basic assets. Also there will only be basic tools without the ability to upgrade them. But the players will have the ability to buy new tools.

#### Week 1
_planing your game_
* Figure out the overall layout of the scene, and making the controls very user friendly. Also start the basic code for the game.

#### Week 2
_finishing a playable build_
* Make cracks appear on the dam, with simple animation. And make touch control to fix the cracks.

#### Week 3
* Start to incorporate the different types of tools, with a tool scroller. Also making a control to throw tools away. 

#### Week 4
* Make an algorithm to calculate the players score and how much rewards the player will receive.

#### Week 5
_starting the polish_
* Work on putting in basic animations and more detailed assets. Make a waterfall effect without blocking the cracks. Also find bugs in the game.

#### Week 6
_submitting to the App Store_
* Continue to find bugs in the game. And start to work on publishing the app. 

[Back to top ^](#)