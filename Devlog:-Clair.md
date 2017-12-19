# Post Mortem

For our project, we decided to try and remake Mario Circuit from Super Mario 64. We set a pretty clear scope: 2 characters with the same stats, just the one track, as close to the original physics as time allowed, as many items as time allowed. 

I served as the main programmer for the group, focusing on race management and multiplayer support. I coded the entire race manager, which keeps track of who is in first and second, displays that information, and provides important information to other scripts. My other contributions include: the minimap, dynamic axis names for multiplayer support, the mushroom boost, most of the modern implementation of movement (drifting, reverse, axes instead of hardcoded keys, etc), the tree model (I know it is simple but I am actually quite proud considering my ineptitude with maya, and I think the substance painter texture looks really good, now that I know how to implement the normal and smoothness maps), most of the camera code (I’m really happy with that one, a lot of variable tuning went into it. Martin helped quite a lot too, putting all of it into fixed update solved a lot of camera jerkiness, and though the modern version looks quite different, it is based on his initial code), and solving 93% of merge conflicts, along with helping others with their coding woes. 

So, for two things that went right, I am going to go with the camera code, because while it was immensely frustrating for a while, the end result functions far better than I could have hoped. The initial plan was to lerp the camera’s position to prevent some very jerky movement, but in the end, we also lerped rotation, which really gives a sense of movement. As well, the camera gets further away right up until you reach max speed, and catches up when you slow down, giving more sense of movement and also making it harder to clip the camera through walls! For the second thing, it’s hard to pick just one, but I guess I will go with the overall atmosphere. While it was in development, the whole project seemed soulless to me, but in the end when we put everything together on Sunday, when I got to hear Martin’s sound effects and see Sam’s bright, happy textures, and use Spencer’s bananas to keep my lead, it felt a whole lot more fun. The whole project turned out much better than I would have anticipated just a couple of weeks ago.

For the two things that went wrong, I think organization was our weakest point. I was using the 3d map model in my prototype scene, and so pretty quickly everyone started putting all of their experimental stuff in my test map, which slowed down our work flow quite a lot. I had to fix far more merge conflicts as a result, and in this last week the scene actually broke, probably because of those merge conflicts. It was all fine, my tendency to make several backups meant nothing was lost, but it was still more of a hassle than was required. Another difficulty we faced was getting Unity Physics and Sam’s 3D map to play nicely together. There were plenty of unintended side effects, some that still persist even into the final build, and I probably spent 5 hours working on patented anti-flip technology over the course of this project as a result (that said, the characters are now truly unflippable, and aside from some difficulty getting onto the road, they seem to work together perfectly now). In the end pretty much everything functions, and I am quite proud of my work on the project.

Thanks so much for the semester!!


# MarioKart Remake Devlog

I could handle more of this project. I think I could have gotten away with coding this whole thing in theory, but having other people makes things a lot easier. Figuring out the Total distance formula was difficult but fun. I’ve done all of my tasks, coding lots of things but mostly the race manager, and modeling a tree!

# Homework 7

There are 4 types of prototype: Role, implementation, look and feel, and integration. Example 2 is designed to show what the final version will look and feel like, and is therefore a look and feel prototype, as labeled. Example 10 is also a look and feel prototype, though admittedly much more on the feel side of things, demonstrating the weight and shape much more than the form.

# Homework 6

This project is going alright. I wish I could dedicate more time to it, so I could have a more complete level, the second type of obstacle, and use GL commands to draw lines instead of a texture.

I would love to get that stuff done, but first I need to worry about that minor camera bug and add art to the walls. Shouldn't be too crazy to handle those.

Still loving the code, still hating Maya, nothing new to report as far as my preferred aspects of game dev.

# Homework 5 

How does one render a hitbox? I can't just have the cameras line of sight be a line, but I can't think of a half decent way to illustrate a cone hitbox to the player. I can change the rotation to avoid the rendering through walls issue, but I still fundamentally need to render the mesh collider. I changed design and scope by removing random level generation, I figure it is better to have one good level than a thought experiment that generates a myriad of eh at best levels. I love the coding, solving those problems still seems fun, but I wish I never had to touch Maya.

# Homework 4 

So initially I had planned out a game meant to explain the feeling of dysphoria to cis people. That turned out out to be be a little too dark for this assignment, so I have moved to the happy-go-lucky topic of art theft! When I was a kid, my brother, father, and I planned out how we would steal the art we were looking at when bored in museums. This game is going to be inspired by that, making the player navigate a floor of a museum without being noticed. The major difficulties I see depends quite a lot on how much I integrate into the game. No matter what, Maya tasks are going to be difficult for me, but I am also debating adding some sort of procedural level generator, or at the very least changing the target piece from run to run, both of which are fairly difficult to code, but more fun than having a single static level. Having some abilities, like temporarily disabling cameras, would be fun too, but it all depends on how many problems I run into while developing the core gameplay mechanics.

# Homework 3 

A port is an adaption of a piece of software from one platform to another. Creating these is critical, as it allows the largest number of people to make use of your program or game. My favorite of the 10PRINT ports is far and away the Unicode Perl adaption, simply because it seems the most maze like to me, whereas the other adaptions make the walls hard to visualize. The book agrees, saying this version enhances the appearance of the output. I love a bunch of the esoteric languages, two of my favorites being COW and Pikachu, as though the code is almost unreadable, it looks hilarious.

# Homework 2 

Platform Studies analyzes code at a low level, paying attention primarily to the platform the code is for, in terms of hardware, operating system, etc.

The 10 changes nothing about the function, it is just convenient for editing. It's a line number, and while logically starting at 0 would make the most sense, at this point adding and moving lines was much more of a hassle. By starting at 10, if additional lines are needed earlier in the script, 0-9 can be used.

The 1 is a seed, allowing for the pseudo random number generator to function. The seed is run through a formula to produce a seemingly random number. That said, the same input will always produce the same output. Modern languages typically use the system clock or more advanced systems rather than the user providing a seed.

# Homework 1
The main point of this post appears to be that even a seemingly simple question can have surprisingly complicated answers when looked at from a wider scope. The behavior of doors in games can actually be quite complex when it is analyzed from these various perspectives, but from the view of the player it should be exceedingly simple to understand.

As for my favorite of the roles, pretty much all of the ones ending in programmer seem entertaining enough, though the Core Engine Programmer seems particularly exciting. That said, I would hope to be better than the one mentioned, a limit as low as 1024 dors seems odd, though they are likely talking about an individual scene rather than a complete world.

The only thing that really surprised me about the jobs is the sheer number of them. Looking at any individually, their existence makes sense, but having worked only with small teams a more generalized approach was adopted out of necessity. It makes me wonder what working on a AAA team would be like.
