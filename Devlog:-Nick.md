This is Nick's devlog, where you can learn about all the cool stuff he's working on and throw some compliments, suggestions or critiques his way. 


***


FINAL - 12.18 week(?)
_At the end of the project, each group member must individually write a 300 word "project post-mortem"... (a) describe the project concept and its scope, (b) describe your contributions to the project, (c) 2 things that went right and why, (d) 2 things that went wrong / what could be improved, and why?_
Our group set out to recreate the overworld from The Legend of Zelda (NES) with a stretch goal of completing the first dungeon as well. Each of us took part in the various development stages, from modeling to animating to coding to assembling things together in Unity. 

At first a lot of what I focused on was greyboxing the overworld so we had an idea of where everything would go in the gameworld. After that we assigned a few enemies to each team member to complete entirely, from coding the basic movement to modeling/painting and animating. I took on gyarados, our name for the water dragon that shoots bullets at the player from inside the water. After that I modeled, painted and animated Link. At this point I helped set up the GameManager so it would spawn enemies only in the zone the player was currently in. I helped with debugging the enemy movements and trying to make all of our scripts work together in the same scene (since most of them were designed in separate test scenes). Towards the end of the project I helped get together the background music and sound effects for our game, implement some juice (sword explosion and enemy death explosion), painted some of the models other people had greyboxed and put together the boss scene at the end. 

One thing that went right was that we each were able to complete our tasks we had to do each week and nobody lagged behind significantly, so we were always on the same page about where we were headed. This most likely happened because we delegated tasks to each team member when we did meetings in class and understood what we would be able to accomplish each week. Another thing that went well was that we were able to recreate the look of the game in a 3D setting. We thought this might be troublesome because it was originally a 2D game, but we found a 3D anniversary edition of the game that was used as inspiration for the modeling, while trying to stay true to the original look and feel of the game. This helped us in recreating the game in a 3D space.

We ran into a number of problems throughout the process. The most prominent was workflow: a lot of what we completed each week was done in separate scenes. While this makes sense for trying to create a mechanic or behavior, we ran into many issues when putting these pieces together. Some things would move too fast, jump too high, run into other zones or not interact with other objects as they intended. This required a lot of refactoring of code and tuning variables so everything felt cohesive. I feel as though we still never perfected getting everything tuned to fit into our overworld, and if we had more time I would devote time to adjusting that. Another issue we had was source control and determining who would be working in the over world: since we only had one over world scene, multiple people would often need to be working on a certain task in the over world, and when this happened we ran into conflicts when trying to combine their work. This often resulted in people losing their work and having to spend time re-doing it or figuring out who's work had been saved and determining what had changed and whether that change was intended or not. This took up a lot of our time, and if we had a chance to re-do this project I would prioritize that we determine beforehand who is working in each scene or script and ensure that our workspaces didn't overlap so Github would let us combine our work, saving us potentially lost time.

***

Week 11 - Final Check-In
So far the project is going fairly well. I feel as though we have an ample amount of work to handle. One dev problem we had so far was that the scripts weren't communicating with each other since they were all created in individual scenes and when they were put together in the main scene they didn't work well together and needed to be tuned. I have done a lot of coding tasks so far. I set up the GameManager and tuned all of the movement scripts so they worked in similar ways and were more cohesive since before each object had very unique movement code for it. So far I have started modeling 3D Link. It is not completed yet, but will hopefully be by next week and will have frames for animation.


***


Week 8 - Apple
The 4 types of prototypes according to Apple are role, implementation, look-and-feel and integration. The second example is a look-and-feel prototype for a 3D space planning application. It's look-and-feel because its purpose was to "get feedback from users as quickly as possible as to whether the look and feel of the handle box interface was promising." The tenth example is also a look-and-feel prototype, just more than the other two examples because it's physical and more hands on.


***


Week 5 - Midterm Week 2
I expanded the concept to include a "combat" stage once you find the correct match. This stage isn't really combat, but will be set up like one where there is an enemy (dragon?) attacking you and you have to run away from it and survive as long as possible. This part won't be winnable, but the player will just try to survive as long as possible (cause love can't be won, right?). So it becomes a high score game. I'm having some trouble modeling since a dragon might be out of scope, but hope to complete it and have it be respectable. I made the scope bigger because before it was too small, and feel like I have enough to do/can complete by the deadline. I enjoy how metaphorical this game is, how the parts of it are pretty abstract but come together in an interesting way. I also really enjoyed crowd-sourcing data to get for each of the matches.


***


Week 4 - Midterm Week 1
My concept is to have a puzzle experience that represents trying to find love. In it the player will walk around and approach a number of cubes, each of these cubes representing a potential match. One of the cubes will be randomly assigned the correct match. If the player chooses a wrong cube, they will all be randomized again and the player will have to continue playing until they find the correct match. Right now I'm using color to represent how each match is unique, but will try finding a more complex distinction in the next few weeks. The game world is only the puzzle stage as of now. I might have some issues trying to think of what to model since everything right now is highly abstract (just cubes). I hope to make the concept more complex in the coming weeks. 


***


Week 2 - 10PRINT
Platform studies, "focuses on the lower computational levels, the platforms (hardware system, operating system, virtual machines) on which code runs". The role of the "10" in 10PRINT is that it represents the multiples at which lines are written in BASIC. This allows for programmers to easily add lines in-between lines if the need arises later on, and lines will be renumbered accordingly. The 1 represents the seed at which the random function will draw from upon running. RND(1) will always return the value 0.185564016 when invoked on startup and if the function has not already been called. 


***


Week 1 - The Door Problem
I find that the main point of this article is to describe how a simple question of whether or not to include a door in a game can be approached from many different angles and have a plethora of answers. Different individuals in the industry have responses that can vary widely, relating to what aspect of a door most relates to their position in the production and development process. To me the gameplay programmer seems like the best position because they are the ones that decide how the player is going to interact with the world they inhabit and struggle through the process of making that vision into a reality. I feel as though the tools programmer is the most surprising position because it is something that I would have overlooked when considering the development cycle of a game, but after reading its purpose I completely see the need for such programmers to allow others on the project to easily accomplish their tasks.