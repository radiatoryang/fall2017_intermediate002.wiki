_welcome to my dark twisted midn_

DEVLOG 01: [the door problem.](http://www.lizengland.com/blog/2014/04/the-door-problem/)

The primary point of The Door Problem is to comically illustrate the duties of each and every role in game development by giving a description of each member of a dev team through their involvement with a simple door. I’d say Concept Artist sounds like one of the best, most creatively rewarding jobs, and is also fairly influential on the production pipeline as these concepts will come to be created by Environmental Artists, and worked on by even FX Artists. On the other hand, Core Engine Programmer seems tedious and underappreciated as a role. Release Engineer is duty that I knew existed, though I did not know there was a dedicated job title for it.


DEVLOG 02: 10PRINT

Platform studies is the analysis of how the systems and platforms that run code operate, as well as how they have evolved and in what ways they have grown obsolete over time. The '10' in 10PRINT is the line number on which is is typed, as it was common practice to write lines in increments of ten to more easily add more lines of code after. The '1' on RND(1) is a seed, so no matter the circumstances under which RND(1) is run, it will return the same random number.

DEVLOG 03: PORTS

A 'port' of a game is a conversion or translation of it from one platform to another.  This applies to both the physical console, as well as the differing scripting languages of these systems. Thus, a good port is one that runs efficiently on this new system, both in terms of computation, as well as adapting to any new physical changes between platforms. The Unicode Perl port of 10 PRINT is the most aesthetically pleasing in my opinion, and continues to read as the beloved pattern even from a distance, I also appreciate how it makes the best use of unicode characters to achieve this. My favorite esoteric programming language would have to be Piet, most because it transcends the concept of written language at that point to simply become a pixellated piece of modern art. I think that in of itself is art.

DEVLOG 04: MIDTERM MILESTONE ONE

The world of my game will be a library that I worked at for a few years back in high school, one of the first and longest 'jobs' I ever had, really. It was menial and repetitive work for the most part, and the main gameplay will be finding books on a RPL (request pull list) and either fetching them or putting them back. The more interesting bit of my time as a librarian would come in discovering strange books people request or just letting my imagination go nuts, and will probably be surreally represented in the game space. This seems like a fairly simple game to me in concept so I hope to add more mechanics, aside from that the 3D assets that I will need to make for this, as well as any surreal events I want to add, will likely be the largest challenge for this project.

DEVLOG 05: MIDTERM MILESTONE TWO

I've changed my mind on a couple of the game mechanics as I've considered more and more of the gameplay, and thus had to rewrite or implement a few more aspects into my code that are tedious to go over and reorganize, which has been more of an annoyance than a problem. My code does feel like janky now, which is always a good feeling! The scope is about the same, but since visual information is a big part of my game, the road ahead in terms of creating art assets is daunting. However, I do enjoy modelling and polishing up my assets, creating the bookcase in my more recent build was kind of relaxing in a way? Anyhow, I hope you enjoy it!

DEVLOG 06: MIDTERM MILESTONE THREE

My game is going relatively well, creating a book case and being able to paint it in Substance Painter, then seeing a library full of them in Unity is oddly satisfying, just knowing that I made the whole thing with my own two human hands. In terms of difficulties, I'm at odds with myself over how difficult I want book-finding to be, currently I have six books to find but the player only needs to find three to win (they can find the rest if they're a completionist, maybe), which seems to emulate how it went in the real world library, but feels a bit cheap or discounted as a solution. Also, movements are a bit jittery but I don't really think I have a real way of fixing that.

DEVLOG 07: PROTOTYPES

The four prototypes discussed in the reading are: role, look and feel, implementation, and integration. Example 2 and 10 are both look and feel prototypes, though in different ways. Example 2 focuses on the user's interactions and overall experience, while Example 10 is a prototype that is physical and visual.

DEVLOG 08: FINAL PROGRESS

The project is going relatively more, I feel like now that we've figured out how to do animation rigs and it's within the realm of something I can do, I'm feeling a big overwhelmed in terms of the amount of characters and animation I'll have to do, if only because from where I am at the moment, the difficulty curve is daunting. I had quite a few problems with the way the UV meshes were laid out on the characters models to the point where it became an absolute nightmare to paint in Substance Painter, so I imported them to Photoshop and more or less used SP as a guide for painting on the textures in PS. Also Gitkraken is an enigma but thankfully if feels like less of one every week.
I primarily do Maya tasks by making the character models, and will continue to make them and rig them later. I coded in the unit stat manager but it's a very simply piece of code so I may be doing more in the future.

DEVLOG 09: FINAL POST-MORTEM

Our final project was a recreation of Warcraft II. This is a project that not only contains a deceptive amount of art and sound assets that must be created, but is also swamped with programming intricacies. We scaled back our ambitions to just recreating the second level of the game, but even that called for recreating the code for the majority of the game building mechanics, as well as ground traversal and unit combat. Throughout this project, I took on an art-oriented role. This primarily meant modeling and texturing the unique models for six entities: Orc Peons, Orc Grunts, Troll Axethrowers, Zul'jin, Human Warriors, and Human Archers, from most important to least. In the end, due to complications with how working combat scripts would fit into the scope of our project, and the amount of the art assets I had to deliver, I did not end up creating the last two of the six. Along with modeling, I also implemented the stat manager script for the units, which called for researching what each variable did in relation to the rest of the code, such as what Armor meant in regards to combat, to formatting how they would (supposedly) display in the UI. The resource and building mechanics as well as the visuals of our game are the biggest successes, as these were prioritized and were given the most attention out of the gate and had the most thorough playtesting. Meanwhile the collision errors and remnants of combat and UI that became dropped due to time constraints became the biggest failures. Primarily, these came about due to scoping issues. Even though we only aimed to create the second level of Warcraft II, it is a complex game with intricate systems that only so much time could be dedicated to. And even though I only had six character models to create, I put too much effort into modelling and texturing each individual when I could have been sacrificing detail for completion. Overall, this project was a lesson in priorities and overambition. 