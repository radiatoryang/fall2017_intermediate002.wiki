Dev Log: Samuel Hill

Week 1: "The Door Problem"

1. What's the main point of this post?

Liz England tries to explain what exactly game designers, and many of the other roles in game development, do through the example of "The Door Problem." She uses the creation of an in-game door as an example because it displays how even the most simple and mundane aspects of game development can require a surprising amount of work.

2. Which jobs sound the best/worst?

The combat, systems, monetization, and of course the catchall designer jobs all seem especially interesting to me; even though I would naturally love to be something like the creative director or CEO too. The only jobs that are noticeably worse than the others are: PR, community manager, and customer support.

3. Did any of the jobs surprise you?

The two jobs that surprised me would be lighter and release engineer. While it makes sense that it's its own job, I assumed that the lighter's job would fall under the environment artist or level designer's job. To be honest, I just don't even know what exactly a release engineer actually does besides apparently keep realistic deadlines.



Week 2: 10PRINT ch. 10 "Introduction"

1. What the heck is "platform studies"?

"Platform studies" is the study of code focusing on lower computational levels, the platforms, where the code runs. It is necessary to take into account the platform and its intricacies as well as the code itself.

2. In the 10PRINT code, what does the "10" do?

It is the typical starting line number in BASIC.

3. In the 10PRINT code, what does the "1" in "RND(1)" do?

The "1" is used to produce the same numbering using the current seed, no matter what Commodore 64 is running the program.



Week 3: 10PRINT ch. 25 "Ports"

1. What is a "port" in game development, and what makes a "good port"?

A "port" of a game is when the game is written and programmed for a particular system and is then rewritten to be compatible with another system, such as a console game being ported to the PC. A good port is as similar to the original version as possible, but changing the necessary aspects of the game to accommodate the new system as well as fixing any huge bugs/glitches that were present in the original. Assuming that this game isn't an entirely new experience with the same title, the game should only be changed to pair well with the new technology especially when having to do with the input and output devices. The exception to this is when a game is ported to a console with much greater power than the original; then features and polish can and should be added to the game where it was otherwise impossible for the original to do the same.

2. Which of the 10PRINT ports do you like or dislike the most? What does the book say about it? Do you agree?

I definitely liked the Unicode Perl port (fig. 25.4) the most. While still looking different, it was the most faithful to the original. It might be even more attractive. The text notes that the Unicode Perl port actually overlaps at the mazes conjunctures rather than leaving some space, which actually enhances the original's appearance.

3. Look at this list of esoteric programming languages... which is most interesting to you, and why?

The most interesting esoteric programming language on this list is by far LOLCODE. It's hilarious, and who doesn't like lolcats? Even though it is criticized for not being very esoteric, I'd give it my vote.



Week 4: MIDTERM MILESTONE 1 
Write 50-100 words and plan your game:

I once did community service at a community center named the Children's Bureau. There I helped the librarian prepare for the activities she lead for the children as well as organize their small library. Most of my time there was spent labeling the donated books and placing them in the correct section by age; the game will probably be based on that.

The player will pick up blue, red, and green colored books from a basket and place them on three different shelves based on certain age groups. Which color goes where will be displayed in the top left of the screen. You win once all the books are in their correct section.

I would like it to be a first person game where you click or hit a key while looking at books to pick them up and then once again to place them on a shelf, but I will have to learn how to actually do that. I will also have to figure out how to check if all the books are in their correct place.

Week 5: MIDTERM MILESTONE 2

Once I imported the bookshelf models I realized that putting the books in a trigger larger than the book itself will make it unable to be picked up. While I did momentarily fix it, the books now are able to trigger the shelf checks, but it can be slightly difficult to get them exactly in the trigger.

I'm not changing the design of the game at all.

The thing I mostly enjoy is seeing everything work correctly in the end, especially things that give immediate feedback to the player.

Week 6: MIDTERM MILESTONE 3

I think my project is going pretty smoothly. I think the scope I chose was suitable to the amount of time I usually have. This way I can meet the requirements and then try to make things better/more fun along the way.

I just recently ran into the problem that it seems to be lagging in the browser as well as I can't seem to get the scene to restart easily.

When I put in the models for the little girls I decided to make them pickupable, which I thought was hilarious and fun.

Week 8: "What do Prototypes Prototype?"

1. According to Apple, what are the 4 different kinds of prototypes?
Role, Look and Feel, Implementation, Resolution.

2. What type of prototype is example 2, and why?
Example 2 is a prototype mostly used to determine the look and feel of the user interface. It did not represent how the final product would necessarily work or the role it would play.

3. What type of prototype is example 10, and why?
The pizza box prototype was used to gauge how the user would handle and carry the computer. The pizza box was weighted in order to study how and with what someone would carry the the box with. This was successful because it took very little time to implement and the data they got was very helpful. This prototype was focusing on literally only the feel of the weighted computer.

Week 11:

1. The project seems to be going well overall, but my unfamiliarity with Warcraft as well as my limited amount of time leaves me with only minimal amounts of progress on my own tasks.

2. The main problem I had was trying to do fetching. Since I wasn't familiar with how the other systems work in our code worked, I couldn't successfully complete that task, so it was delegated to Spencer.

3. I've only done code tasks so far. Everything having to do with the camera and figuring out basic movement.

4. I haven't done any Maya task yet. I do not know what the task will be.

Week 15: Final Project Post-mortem

a) Describe the project concept and its scope.

For our final we set out to recreate Warcraft 2's Orc Campaign Mission II - Raid at Hillsbrad. This level was chosen for its relative simplicity, but also enough substantial content.


b) Describe your contributions to the project.

My primary contribution was the combat and unit stats system but I also helped with camera movement, basic unit movement, and I modeled a rock.


c) 2 things that went right and why.

The first assignment I had was to learn how our unit movement would work, which was a fairly smooth and effective process using NavMeshes. Once we researched how exactly the combat worked in Warcraft 2, figuring out how to implement stats and combat took a while but turned out well. The enemy AI turned out to cause a couple problems with movement later down the line and I wasn't able to fix it in the way I was intending, but I settled for a unfavorable, but still better, work-around. I wasn't (and still am not) very familiar with Warcraft or any RTS game, so being able to hone in and focus on a couple of systems of the game enabled me to work my best.


d) 2 things that went wrong / what could be improved, and why.

One of my earlier assignments was to begin on the resource gathering loop for peons, but I was unable to do so because I wasn't familiar with the greater systems of the game and how we were recreating them. Even after trying to read through our code, I couldn't really grasp how everything was working or how I should begin implementing it so Spencer picked up on that task as I moved onto another. The other task that I was unable to do was trying incorporate movement with the mini-map, however that task was deemed too complex and not worth the time.