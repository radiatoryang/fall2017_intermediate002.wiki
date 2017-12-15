DEVLOG 01: read "the door problem" and write 100+ words on your devlog page and answer these questions:

The main point of "The Door Problem" blog post is to enlighten people about what the job position Game Designer actually means to the development of games as a whole. The first half of the post attempt to do this by explaining how a Game Designer would think about doors and how they work in any given game, while the second half explains how other positions would approach doors. The concept of a door is used to offset the general idea that video games are all about high action sequences, because doors are fairly mundane objects. The post is also written in a way so as to be humorous to other people who work in games.

To me, the best job could be creative director.
The worst job could be PR.
None of the jobs surprised me in any capacity.


DEVLOG 02: read 10PRINT ch. 10 "Introduction"

Platform studies are detailed analyses of the platforms on which code (which is a separate area of study) runs. This includes operating systems as well as hardware or digital machines such as emulators. Platform studies are done in order to divine the computational concepts of specific platforms so as to see how they might have influenced the creation of programs for that system. Platform studies can also be extrapolated to see how production of modern programs could be influenced by older, obsolete platforms.
The first "10" in the 10PRINT line is a typed line number written in the BASIC computer language. 10PRINT starts on line 10 both because it was commonplace to write lines in increments of 10 (in order to be able to go in and add more lines in-between later on), and because BASIC requires written line numbers.
The "1" in RND(1) is simply a seed number for the RND function. 10PRINT will run the same way every time because it is using seed "1".

DEVLOG 03: read 10PRINT ch. 25 "Ports" and respond

In game development, a "port" is a conversion of a game from one platform/scripting langauge/engine to another, while trying to keep the copied game as similar to the original as possible. Different control inputs and interfaces notwithstanding, "good" ports are those that are virtually indistinguishable from their original versions. Rarely, depending on the circumstances, a port may end up running better (performance-wise) than expected or have different or new options or features than the original. Ports that have new/more things and run better than their original versions may be considered "the best" ports.
The best 10PRINT port from chapter 25 of 10PRINT in my opinion is the Apple II port, if only for the neat white on black style. The font is also very angular and crisp. Even though the edges of the lines do not touch, the output seems like something that might be on a computer screen in a movie from the 80's about space, and that's always nice. The code itself is also very very similar to the original, which is probably why it is the first example in the book.
My favorite esoteric programming language from that wikipedia page is Malbolge, because it's so funny. I really like how there has been one program written in Malbolge and it wasn't even done by human hands, which means that the language is so horrible that someone needed to write a program in another language in order to write a program in Malbolge. I imagine it is the operating system of the UAC terminals in DOOM.

devlog 04: write 50-100 words and plan your game:

The basic idea of my game is styled after really really abstract tetris, and is based on my experiences with dot art/sprites/pixel art etc etc etc etc etc
The game window will be split into two cameras (maybe just one if it's too strange); one in a sort of normal third person view and the other will be a sidescrolling (to use game terms) view that shows a pulled out view of the game world from the side, revealing that it's a representation of graphics editing software.
The player will only be able to move horizontally, and they'll be able to pick up colored cubes to be dropped into the main 'window', where they'll fall to the bottom so that players can make their own bad mosaics/ruin their bad mosaics with unity physics. Maybe I'll have the player warp so that physics don't get too horrible.
Getting things to fall into place is probably going to be difficult, and because the main interactive objects will be cubes, it maybe will be hard to come up with something to model in maya that fits as the required gameplay object/powerup/pickup/item.

devlog 05: how is your project going? (50-100 words):

After changing the entire idea of the game, it's actually going well! It's basically Hop On Slippery Stone Simulator now, and it's been pretty fun to make so far. Putting new stones down is the most tedious aspect of it but putting in decorations is a little more fun. Playtesting it is also fun and I've become a lot better at the game so I'm not entirely sure how difficult it will be for first time players. It's funny seeing the player model (just a capsule right now) trip and fall over when they slip on a rock.
For design problems, I'm not totally sure what the ending is going to be. It seems anticlimactic to touch a certain rock that says 'you win'.

DEVLOG 06:

Right now this project is going sort of well, other than a lot of awful technical problems lately. My largest and most recent problem has been figuring out what the main character model will look like, which led to me making a bunch of different half finished models and agonizing over what to do. I'm also not sure how many/which things I want to texture, because I sort of like the clean feel that the game has right now, and I wouldn't really enjoy texturing twelve rock models plus walls plus bridges plus tunnels plus railings plus plants etc etc. I might end up making some more decorative models instead. This week I made some more art assets including a maybe sort of final but untextured player model, completed the gameplay areas, added a finish zone, and tweaked movement and the reset button + the camera + physics materials. It's satisfying to discover an issue and know how to fix it immediately.

DEVLOG 08:

The four types of prototypes that Apple describes in _What Do Prototypes Prototype?_ are role, look and feel, implementation, and integration prototypes. Role prototypes are used to determine what the things they are meant to represent can do for their users, look and feel prototypes are used to simply determine the look and feel of the things they are meant to represent, implementation prototypes are used to answer future technical questions, and integration prototypes are used to represent the end goal of a complete user experience. Example 2 is a look and feel prototype because the subtitle says it is. Example 10 is a role prototype I think, because it seems to be more about size and portabiloty than look or function at the stage it's at.

DEVLOG 09:

Right now the project is going pretty well, I think. I don't feel overwhelmed but to me it seems like there is a lot I have to do possibly compared to some other people in the group. Currently the amount of work is fine, I think, but maybe it will get a lot tougher when finals actually begin for other classes. One of the code tasks I've done has been adding the goomba enemy to the game, how they move and jump and stuff. I had a problem with figuring out how to have coroutines inside a state machine but that's all figured out now and goombas are hopping around and having a good time in the digital world. I haven't done a maya task this week but previously I've made the big map for the game, where mario can jump around and live in.

DEVLOG 15: Post-Mortem

My group’s final project was to clone the first world area of Super Mario 64; the Bob-Omb battlefield. We wanted to have a couple enemies or items and some classic mario elements, like coins and a star. We didn’t want to have a specific goal really other than to get the star, and we knew that we weren’t going to reproduce the level one to one, or copy all of mario’s movement features, like wall jumping or grabbing stuff. My personal contributions to the project were: The level model and textures, the script for billboard sprites locking to the camera’s rotation, and the code for coin spawners and coins. I also rewrote Mario’s movement script after receiving the older version from one of the other members in my group, and I placed all of the coins in the level and made a the models and wrote the code for the goomba enemies. One thing that went right was the amount of energy that our group had at the beginning of the project, which is where the bulk of a lot of groundwork for the project went and allowed us to refine smaller stuff later. Another thing that went well was how much time we had during the labs to work on things and talk to each other. One thing that went poorly was how half of our group couldn’t figure out how to use push requests on github for almost the entire span of the project. Because of this, getting new things from people was difficult. Another thing that went poorly was that the same half of the group basically didn’t do very much work and acted like that was the other half’s problem. Honestly at some times, other than right at the end, it seemed a little bit like a two-person project.