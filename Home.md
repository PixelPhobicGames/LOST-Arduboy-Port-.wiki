# Code Docs 

### Disclaimer: The Code uses Arduboy 2 and Playtune for Sound and Graphics, I do not own Arduboy 2 or Playtune and you must have them installed to work on the code

## The Files 
The main file of the project is LOST.ino, Take a look at software-architecture.png to see how all the files are included and work together.
## How Everything works 
The Code is all operating in a single switch statement. It looks like this:

* include library's
* Setup
* Monster Init 
* Main Program
* Draw Scene
* Get Inputs   

The Game Loop is stored in a function called **GameLoop()**. This contains _all_ of the Draw Calls for the background and the game behavior. Collision is handled by a function called **Create_CollisionBlock();**. This works by making a rectangle that doesn't allow the player to go through it. If I write something like **Create_CollisionBlock(50,100,100,200);** This will make a 50x100Collision Box. The Sprites on screen and game behavior are controlled by level.id, level.id is in switch statement. This looks like:

``switch (level.id){
     case 1:
           //This is the first Scene
          Monster_Engine_Draw(tree,50,50);
           break;
     case 2:
           //This is the second Scene
           Monster_Engine_Draw(tree,50,50);
           break;
``}

I did this to make it so the Arduboy is only ever drawing one scene at once. To transition through scenes you use **Left_sceneTransition, Right_sceneTransition , Up_sceneTransition, and Down_sceneTransition** and then statw the scene id your transitioning into in the argument Note: I did make a typo in the code. 