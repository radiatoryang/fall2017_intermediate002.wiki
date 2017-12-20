Class Slack: https://fall2017intermediate2.slack.com

TO GET OTHER PEOPLE'S FILES / RESOLVE MERGE CONFLICTS:
1. in GitKraken, right-click your remote ("origin" or "github"?) and click "Fetch [remote]"
2. right-click on the remote master, and select "merge [remote]:master into local-[your-branch]" **(DO NOT CLICK "merge [your branch] into master")**
3. resolve any merge conflicts **(DO NOT CLICK "MARK ALL RESOLVED")**
    - in the GitKraken stage, click on the file conflict to "diff" it
    - you can choose which version of the file to use: the one on your branch, or the one from master
    - when you are done, click the button in the upper-right
	
TO SEND FILES TO EVERYONE ELSE:
1. first, do steps 1-3 above (get master files, resolve merge conflicts) or else your PR might fail
2. commit and push your branch
3. go to github.com and submit a PR
4. ask ppl to review your PR, and eventually approve it

***

# FINAL PROJECT: clone a game
- this project is about studying a game and thinking about how it was made
- you decide project scope; how much of the game to clone?
- you cannot intentionally deviate from the original game design unless you finish early
- all games must use primarily 3D assets; if it was a 2D game, adapt it into a 2.5D game
- each group member must CODE+IMPLEMENT at least 1 "system" and MODEL+TEXTURE at least 1 asset

### FINAL DELIVERABLE due Dec 18
- an itch.io game page with a WebGL embed, 3+ screenshots, and Windows + OSX standalone builds (in .ZIP files)
- devlog 15: at the end of the project, each group member must individually write a 300 word ["project post-mortem"](https://www.gamasutra.com/features/postmortem/)... (a) describe the project concept and its scope, (b) describe your contributions to the project, (c) 2 things that went right and why, (d) 2 things that went wrong / what could be improved, and why

OG-Zelda Crew: https://gaynor.itch.io/zelda

Warcraft II but with 5x the Microtransactions: https://spencerpilarski.itch.io/warcraft-the-second

KarioMart 64: https://rialc.itch.io/kariomart64?secret=LuHHt6dlXecRQaOX4WDD9kwRXOM



Devlog: Spencer Pilarski: https://github.com/radiatoryang/fall2017_intermediate002/wiki/Devlog:-Spencer-P

Devlog: Sam Grant: https://github.com/radiatoryang/fall2017_intermediate002/wiki/Devlog:-Sam-Grant
[martin](https://github.com/radiatoryang/fall2017_intermediate002/wiki/devlog:-martin)

Devlog: Abby Austin: https://github.com/radiatoryang/fall2017_intermediate002/wiki/Devlog:-Abby

Devlog: Rachel Geng: https://github.com/radiatoryang/fall2017_intermediate002/wiki/Devlog:-Rachel

***

## WEEK 14 HOMEWORK, due Dec 14
- no class on Dec 12 (Tuesday runs on a Monday schedule)
- last class meeting / in-class playtest on Dec 14
- remember: every group member must code+implement 1 "system" and model+texture at least 1 3D asset
- remember: this has to run in WebGL, please do a test build in WebGL

***

## WEEK 13 HOMEWORK, due Dec 5
### iterate on project
- we have 2 weeks of class left in the semester!
- does it work on WebGL? you must turn-in this project as a WebGL game btw
### prepare for playtest on Dec 5
### be advised: on Week 15, we only have class on Thursday (Dec 14)

***

***

## WEEK 12 HOMEWORK, due Nov 28
### update your group's task boards (move completed tasks to "Done" column, add new tasks to Backlog, move tasks from Backlog to TODO, etc)
### continue iterating on your project! be ready to playtest next week (November 28)

***

## WEEK 11 HOMEWORK, due Nov 21
### continue iterating! next playtest is on november 28
- for Tuesday: build out to WebGL, check for errors... does WebGL break anything?
### each person, write their own DEVLOG 11: 
- how is this project going for you? are you feeling like you want more to do, or do you feel overwhelmed?
- talk about one dev problem that happened, and how you solved it... some tricky code? a broken git thing? how to tune some values? etc
- have you done a code task? what was it? if not, what will it be?
- have you done a Maya task? what was it? if now, what will it be?
### yes, we have class on november 21, you are expected to be here

***
***

## WEEK 9 HOMEWORK, due Nov 7 -- setup your group workspace and do initial prototyping

### 0. DON'T DO ANYTHING ON GITHUB OR IN UNITY YET, UNTIL YOU DO ALL THIS STUFF BELOW...
- we want to talk about how to do all this first
- be patient

### 1. SETUP YOUR GROUP WORKSPACE
- create a Slack channel *on our class Slack* and invite me and TA to it
- the person who is "best at GitHub" (?!) should make a new Unity project and initialize it on GitHub
	1. in Unity, setup some basic subfolders in /Assets/ like /Scenes/, /Scripts/, /Models/, /Prefabs/, /Materials/ ... *make sure you save an empty placeholder scene file inside them, or else Git will ignore them*
	2. in GitKraken, initialize the Unity project as a Git repo with a Unity .gitignore
	3. make the first commit, and push the repo to GitHub
	4. add all group members as "Collaborators" on the GitHub (on the repo page, click "Settings")
	5. ask Robert or the TA to look it over, and make sure it looks ok
	
### 2. PRACTICE THE GITHUB STUFF WE TALKED ABOUT
- when the GitHub repo is setup, each group members should make a branch and push a test commit
	1. in GitKraken, clone the repo (DO NOT "DOWNLOAD .ZIP" FROM GITHUB)
	2. click "Branch" and name your new branch after yourself (e.g. "Robert")
	3. in Unity, open your project, and save a blank scene with a unique name (e.g. "RobertTestScene")
	4. in GitKraken, commit and push your change to your branch on GitHub
- after you push your changes to GitHub, you need to ask for permission to send those changes into master (a pull request)
	1. on GitHub, click "Pull Requests" and create a new one -- then click on the link for your branch
	2. give your PR a good description, what does it do?
	3. politely ask your group members to check your Pull Request ("hey Frank, can you look at my PR? thanks")
	4. your group member should look over the file changes and code changes, and then leave a comment ("looks good to me")
	5. when at least 2 people have said yes, then someone else should click "Merge Pull Request"... NEVER MERGE YOUR OWN PULL REQUEST!!!
	6. other people can now merge master into their branch, and get your changes!

### 3. DO PRELIMINARY PLANNING
do this on a whiteboard, take a photo, and post it your Slack channel:
- which level(s) are you doing? find a map of it, or sketch the actual layout of the game world
- list the main game scripts you will need (e.g. a "Monster.cs" script, a "GameManager.cs" script)
- define what each script will be doing ("GameManager.cs keeps track of points, and loads the next level after 60 seconds")
- ask Robert or a TA to look at your planning

### 4. PLAN YOUR SPRINT AND TASK BOARD FOR NEXT WEEK
- your goal for next week: **each of you should prototype one aspect of your game, and be prepared to show progress to your group on Tuesday**
	- examples of role prototypes: level design block-out, gameplay documentation
	- examples of look and feel: input, UI, player movement, core interactions or mechanics?
	- examples of implementation: monster AI, powerup, items, game systems
- on your group's GitHub, setup a Project board with 4 columns: BACKLOG, TO-DO, IN-PROGRESS, and DONE...
	1. as a group, add 5-10 task cards to the BACKLOG column
	2. as a group, decide which tasks are most important, and move some to TO-DO
	3. as a group, assign at least 1 TO-DO task to a person; write their name in it, then move it to "IN-PROGRESS"
	4. when that person is done with the task, they move it to "DONE"

***
***

list of possible games you can try to clone:
- Doom 1 (first person arcade shooter, complex tuning and level design)
- Superhot (balancing game feel, stylized low poly)
- Mario 64 (platforming physics, simple art style)
- Gone Home (AAA art and narrative system, surprisingly complex game feel)
- Star Fox 64 (arcade flight simulator, low poly, needs dialogue system?)
- Overcooked (2 player co-op, complex object handling)
- Mario Kart 64 (2 player, complex track design and driving physics)
- Nidhogg 1 (competitive 2 player, very complex game feel and elaborate levels)
- Warcraft 2 (difficult system architecting, building the game map)
- Pokemon Stadium (2 player, difficult menu UI / architecting)
- OR, if you have a VERY GOOD SUGGESTION, THEN MAYBE??????

![](http://www.vlambeer.com/wp-content/uploads/2013/04/level3.gif)

# WEEK 8 homework, due Oct 31 (Tues)-

## DEVLOG 08: read ["What Do Prototypes Prototype?"](https://pdfs.semanticscholar.org/30bc/6125fab9d9b2d5854223aeea7900a218f149.pdf) by Apple, and respond in 50-100 words:
- according to Apple, what are the 4 different kinds of prototypes?
- what type of prototype is example 2, and why?
- what type of prototype is example 10, and why?

## INTRO TO PROC GEN LAB
- go to https://github.com/radiatoryang/nyu_vlambeerLab
- FORK the repo to your account, then CLONE your fork to your laptop (copy the ".git" URL from the green button, and then select "Clone" in GitKraken)
- open the project folder in Unity, open Assets/scripts/Pathmaker.cs, read the instructions
- you will be making something kind of like [what Vlambeer did for "Nuclear Throne"](http://rami-ismail.squarespace.com/blog/2013/04/02/random-level-generation-in-wasteland-kings)
- EXAMPLE FROM PAST SEMESTER: https://rahuljoshi.itch.io/floor-generator?secret=dadn6bQ43QKOu0uNqd101Cayw

***
add links to your WebGL demo + forked GitHub repo below:
***
Allison: https://ahw301.itch.io/procedural-map
https://github.com/6AWesome16/nyu_vlambeerLab

Spencer P: https://spencerpilarski.itch.io/fun-proc-gen   |||  https://github.com/expomonkey/nyu_vlambeerLab

Jack T: https://jht301.itch.io/proc-gen https://github.com/jht301/nyu_vlambeerLab
rachel: https://rg3112.itch.io/like-lucky-charms-but-just-the-charms |https://github.com/koloquials/nyu_vlambeerLab  
Jack G: https://creative-cauldron.itch.io/i-guess-its-a-farm |https://github.com/CreativeCauldron/nyu_vlambeerLab    
  
[bannon](https://github.com/nickbannon/nyu_vlambeerLab), [nick](https://nick-1.itch.io/throne-clone-gen)

Sam G: https://sgg314.itch.io/procedural-level-builder https://github.com/sgg314/ProceduralLevelMaker.git  
Jack C: https://4m4nd4.itch.io/tiny-leaf-maze-generator || https://github.com/4m4nd4/nyu_vlambeerLab

Jonah: https://gaynor.itch.io/proc-gen
https://github.com/JonahGaynor/nyu_vlambeerLab

Noelle: https://noelledino.itch.io/procgen?secret=IuHtnIuN2orOsmzuvzEtgNPZrk
https://github.com/Noelledino/nyu_vlambeerLab

Spencer B: https://github.com/sbernstein9/nyu_vlambeerLab 

Abby: https://abbya.itch.io/path-generator?secret=zxxNJgLWM3ExqyzqRivpW1Jf0o | https://github.com/Abby3456/nyu_vlambeerLab

[martin](https://kariomart.itch.io/procgen?secret=KwzyMVCdo67KpNehLpMDzi7oE) & [nayeri](https://github.com/kariomart/nyu_vlambeerLab)

Clair: https://rialc.itch.io/procedural-gen?secret=SgCj91NT3PvqXXSyO6VU0D4mzk8


           
         

<!--
### HOW TO EXPORT WEBGL, UPLOAD YOUR GAME TO ITCH.IO, AND TURN IN PROJECTS
0. install Unity, MAKE SURE YOU CHECKBOXED "WebGL Build Support" IN THE INSTALLER! [it looks like this image](https://static1.squarespace.com/static/54a80d12e4b03ccd2a07ba13/t/56ae9001be7b96d398624585/1454280730161/?format=750w)
1. in Unity, switch to WebGL build target, and click "Build" (if WebGL is not enabled, re-install Unity and make sure to also install the WebGL module during installation)
2. in Windows Explorer or OSX Finder, ZIP the entire build subfolder that Unity produces (NOT THE PROJECT FOLDER! the build subfolder should have an index.html file in it)..... on Windows, right-click on folder and select "Send To >> Compressed Folder"... on Mac OSX, right-click on folder and select "Compress Items"
3. on [itch.io](http://itch.io), sign-in to your account and create a new game; select "HTML" format; upload the ZIP file from previous step; change itch.io's frame dimensions to 1000 x 800; click "Save" at bottom
4. on itch.io, click "view page" or browse to your game's actual page; verify it works
5. ... then copy the "Secret Link" URL at the top and paste it into the wiki for homework (or, set your game to "Public" and the copy the URL in your browser's address bar)
-->

## MIDTERM PROJECT: autobiographical game
- choose a memory, or moment, or aspect of your life
- keep it small (you only have 3-4 weeks to do this)
- keep it short (1-4 minutes long)
- must be 3D, must be "character based" (we control a character in a game world)
- you need 1 interaction / mechanic other than basic movement (e.g. jump, pick-up, vomit, sing, dance, etc.)
- you must model at least one of each in Maya:
	- a character
	- gameplay object / powerup / pickup / item
	- world object / decoration
- TERRAIN TOOL IS BANNED, UNITY STANDARD ASSETS ARE BANNED
- due October 23 (that may sound like a long time but it's not)

***

# WEEK 7, MIDTERM RELEASE, due 10/24
- "finish" and release your midterm! (it won't feel perfect, it won't feel 100% finished... release it anyway)
	- you must submit BEFORE the timer ends, via https://itch.io/jam/nyu-fall2017-midterms2
	
- release your game: send your game to at least 1 person who does not live in NYC
	- send a private link to friends or family? post a public link on your social media?
	- either way, get some kind of comment / reaction / feedback from the player

***
***

# WEEK 6, MIDTERM MILESTONE 3, due 10/17

- make sure your game is REALLY playable, make sure it ends somehow / has outcomes

- begin art passing: (at least model in Maya, but ideally start painting it too)
	- a character
	- a gameplay object / powerup / pickup
	- a environment / world object

- we'll start playtesting with peers! export to WebGL!! keep updating your github repo

- DEVLOG 06:
	- generally, how is this project going for you? good or bad? why?
	- what are your current problems? what tasks do you have left to do?
	- name 1 thing that felt OK / good / satisfying / or surprising while making your game? 

***
add links to your Milestone 3 WebGL player below here:
***
Allison: https://ahw301.itch.io/midterm-3rd-pass 
https://github.com/6AWesome16/Midterm-First-Pass
 
[martin](https://kariomart.itch.io/midterm-week3?secret=oL9hETW8FVITJhDNMoXViPef24)

[nick](https://_nick.itch.io/midterm-week-3)

Rachel: https://rg3112.itch.io/library-simulator-the-third

Jack G.: https://jg4656.itch.io/ive-worked-at-the-same-restaurant-for-six-years?secret=jUZuwqbo0xXBxGyo5qH74slG7EQ

Spencer P: https://spencerpilarski.itch.io/midterm-demo-for-playtesting-v17

Abby: https://abbya.itch.io/paper-project-3?secret=2UYIw9k3gEPB2PY8m3lJhKEk4g

Sam G: https://sgg314.itch.io/twinsanity-playtest-build
https://github.com/sgg314/TwinGuessingGame0.3

Sam H: https://sjtre.itch.io/midterm-milestone-3?secret=4VQ6Z7RmfkQ4OyLpqReS6U5mw
https://github.com/SJtre/MidtermMilestone1

Keya : https://keya.itch.io/midterm-again

Jonah: https://gaynor.itch.io/subway-riding-week-3-prototype
https://github.com/JonahGaynor/IntermediateDevMidterm

Jack C: https://namada.itch.io/assign04-midterm?secret=Rq93ZFQV9tQC2nWYfcu3N8LMJfs
https://github.com/4m4nd4/Midterm

Spencer B: https://spencerer.itch.io/midterm-milestone-3?secret=U2PMFsBQz1ky44AEQPhkCPijYp8
https://github.com/sbernstein9/IntermediateMidterm

Clair: https://rialc.itch.io/intermediatemidterm?secret=KTFiw4QMOeqP7pdOsji6h5lnZKk
https://github.com/Rialc/IntermediateDevMidterm


# WEEK 5, MIDTERM MILESGNOME 2, due 10/10

- start filling out your game world / do some simple graybox level design (see: [#Blocktober on Twitter](https://twitter.com/search?q=%23Blocktober) )

- add an ending or outcome to your game -- it should be possible to win / lose / complete / end your game

- start art-passing gameplay critical objects in Maya (we will learn 3D painting next week)... if your game is about collecting hot dogs, you should maybe model a hot dog, etc.

- DEVLOG 05: how is your project going? (50-100 words)
	- what design or technical problems are you encountering?
	- are you changing the game design at all? are you making this game's scope smaller or bigger? how? why?
	- which tasks are you ENJOYING while making this game? remember this is supposed to be fun!!

***
link to WebGL player + updated GitHub repo below here:
***
Spencer B: https://spencerer.itch.io/midterm-milestone-2?secret=XKHB9k0edHjhERBW4OTurpHMCI
https://github.com/sbernstein9/IntermediateMidterm

Jack G: https://jg4656.itch.io/ive-worked-at-the-same-restaurant-for-six-years
https://github.com/CreativeCauldron/Running-Food-Oh-What-a-Joy

Jack T: https://jht301.itch.io/midterm-checkpoint-2?secret=6t4rTd9rX2eqo963GUHVSztMlAM
https://github.com/jht301/Midterm_INTERGD

[nick](https://_nick.itch.io/midterm-week-2)

Rachel: https://rg3112.itch.io/library-simulator-part-2-electric-boogaloo
https://github.com/koloquials/midterm-library-simulator

Jack C: https://namada.itch.io/assign04-midterm?secret=Rq93ZFQV9tQC2nWYfcu3N8LMJfs
https://github.com/4m4nd4/Midterm

Sam Hill: https://sjtre.itch.io/midterm-milestone-2?secret=aN74oxyj9mfaEDkLKEQxiMtJVg
https://github.com/SJtre/MidtermMilestone1

Spencer P: https://github.com/expomonkey/GameDevMidterm
https://spencerpilarski.itch.io/midterm-project-week-2

Abby: https://abbya.itch.io/midterm-pt2?secret=kNgssxuXGcYSePBJ0gt6GrG9ptQ
https://github.com/Abby3456/Midterm

Noelle:
https://github.com/Noelledino/IntDevMidterm

Allison: https://ahw301.itch.io/midterm-2nd-time
https://github.com/6AWesome16/Midterm-First-Pass

Clair: https://rialc.itch.io/intermediatemidterm?secret=KTFiw4QMOeqP7pdOsji6h5lnZKk
https://github.com/Rialc/IntermediateDevMidterm

# WEEK 4 HOMEWORK: MIDTERM MILESTONE 1, due October 3
- devlog 04: write 50-100 words and plan your game:
	- what is your game concept?
	- what will happen in it? how big is your game world?
	- what do you think will be hard to do? what development difficulties do you foresee with this game concept? what do you need to learn to do?
- upload a WebGL prototype of: basic movement and core mechanic working, in a basic test level, it's OK if everything is gray boxes for now
- upload your project folder to GitHub

***
link to a WebGL player + GitHub repo below
***

Jack G: https://jg4656.itch.io/ive-worked-at-the-same-restaurant-for-six-years  
https://github.com/CreativeCauldron/Running-Food-Oh-What-a-Joy      

martin https://kariomart.itch.io/midterm-week1?secret=WKBERgmAQL0Jq5KrDXZ4CwKhvqY  
https://github.com/kariomart/intermediate_midterm  

Nick: [https://nick-1.itch.io/midterm-prototype](https://nick-1.itch.io/midterm-prototype)  
[https://github.com/nickbannon/midterm](https://github.com/nickbannon/midterm)

Rachel: https://rg3112.itch.io/library-sim-draft-1   
https://github.com/koloquials/midterm-library-simulator    

Jack T: https://jht301.itch.io/midterm-checkpoint?secret=TBXXolItQR0g3axiJ37GsFrVoo
 https://github.com/jht301/Midterm-IGD

Noelle: https://ncm301.itch.io/midterm-milestone-1?secret=tUULmy3UpsNdGcpJryRAVfbs4
https://github.com/Noelledino/IntDevMidterm.git

Sam Hill: https://sjtre.itch.io/midterm-milestone-1?secret=0aPVNvHDdOX1ObSuWcanNurIME
https://github.com/SJtre/MidtermMilestone1

Spencer B: https://spencerer.itch.io/midterm-milestone-1?secret=gVG6Gg3S15mzgrPZNIV4Kq5RJA
https://github.com/sbernstein9/IntermediateMidterm

Spencer P: https://spencerpilarski.itch.io/midterm-playground
https://github.com/expomonkey/GameDevMidterm

Allison:https://ahw301.itch.io/midterm-milestone-i
https://github.com/6AWesome16/Midterm-First-Pass

Jonah: https://gaynor.itch.io/subwaysurfinprototypeweek1
https://github.com/JonahGaynor/IntermediateDevMidterm

Keya : https://keya.itch.io/midterm-memory?secret=DlbwDN4rLcLUdWEyw47hKQvggw
https://github.com/tamaeki/catRoom

Abby: https://abbya.itch.io/paper-counter-buildone?secret=pSyv7TsqOHItErEgqzeXOsxjDQ https://github.com/Abby3456/Midterm

Sam: https://sgg314.itch.io/midterm-project-milestone-1
     https://github.com/sgg314/SamGrantMidtermMilestone1

Clair: https://github.com/Rialc/IntermediateDevMidterm
https://rialc.itch.io/intermediatemidterm?secret=KTFiw4QMOeqP7pdOsji6h5lnZKk
 
***
# WEEK 3 HOMEWORK, due Sept 26

## DEVLOG 03: read 10PRINT ch. 25 "Ports" and respond
- what is a "port" in game development, and what makes a "good port"?
- which of the 10PRINT ports do you like or dislike the most? what does the book say about it? do you agree?
- look at this [list of esoteric programming languages](https://en.wikipedia.org/wiki/Esoteric_programming_language)... which is most interesting to you, and why?

## CODE HANDOUT 2: complete the "if statements" page, and we'll go over it next week

## DEVELOP: a Rube Goldberg machine + upload project folder to GitHub
- 7+ phases (i.e. 7 dominos = 1 phase)
- model at least 4 things in Maya, and use Mesh Colliders on them (e.g. model a funnel, or a pipe, or a curved ramp, etc)
- include school-appropriate background music (but OK GO music is banned)
- no default Unity colors (no white cubes plz) and no default Unity skybox
- write some code to let the player start it by pressing SPACE (e.g. press space to open a door, that lets a ball drop down...)
- have some kind of "finale" / "finish" using physics triggers to detect when something falls into place, (e.g. ball falls into a basket and makes the text "THE END" appear...) [video tutorial on triggers](https://unity3d.com/learn/tutorials/topics/physics/colliders-triggers)
- use a sequence of cameras, and use code to move the Main Camera to a specific point... review the code from lecture
- an example from a previous year: https://rahuljoshi.itch.io/rube-goldberg?secret=vU4FXNUHOUihZR0fQQm5tJMGc
- github guide: https://github.com/radiatoryang/fall2017_intermediate002/wiki/GUIDE:-basic-Gitkraken-GitHub-Unity

***
add links to your WebGL player + GitHub repo below!
***

Abby: https://abbya.itch.io/rube-goldberg-machine?secret=bkuGYzD1Yy3DNHXpSIQIjV6iTUk
https://github.com/Abby3456/Test

Allison - https://ahw301.itch.io/rube-goldberg-babyyyyy
           https://github.com/6AWesome16/RubeGoldberg

Clair: https://rialc.itch.io/rube-goldberg-machine?secret=T2nnLDR5XW12T0OwmJUIDNoLBs
      https://github.com/Rialc/RubeGoldbergMachineFinal

Jack C - https://namada.itch.io/assign03-balls?secret=zdMbgDTeNzkoDPXuIlId35SEQg
https://github.com/4m4nd4/Week-3-Physics

Jack G - https://jg4656.itch.io/creepy-christmas-of-my-despair-
https://github.com/CreativeCauldron/CreepyChristmasOfMyDespairRubeGoldbergMachine

Jack T - https://jht301.itch.io/rube-goldberg-machine?secret=WgcS9PcfZTKNwVLkZAugnNpM2qI
https://github.com/jht301/Rube-Goldberg

Jonah: https://gaynor.itch.io/rube-goldberg
https://github.com/JonahGaynor/IntermediateDeveWeek3

Keya - https://keya.itch.io/stars?secret=9Ts3PAjO1Y6suKrn074ugkCt3XI

martin: https://kariomart.itch.io/rubego   
https://github.com/Martikle/rubego


[Nick](https://_nick.itch.io/rube-goldberg)

Noelle: https://ncm301.itch.io/rube-goldberg?secret=LA81JZwUff9Qvh4nwbqj35pnnng
https://github.com/Noelledino/IntermediateDevRubeGoldberg

Rachel: https://rg3112.itch.io/rubert
https://github.com/koloquials/week3-rube-goldberg

Sam G: https://sgg314.itch.io/rube-goldberg-assignment
https://github.com/sgg314/Rubegoldberg

Spencer P - https://spencerpilarski.itch.io/week-3-homework-rube-goldberg
https://github.com/expomonkey/Game-Dev-Homework

Spencer B: https://spencerer.itch.io/rube-goldberg?secret=HRUBnAQSzXJakPFr4Ko33W4ovM


***
***

# WEEK 2 HOMEWORK, due Sept 19

## devlog 02: read 10PRINT ch. 10 "Introduction" (free PDF available at: http://10print.org/)
- write 50-100 words in response to:
- (1) what the heck is "platform studies"?
- (2) in the 10PRINT code, what does the "10" do?
- (3) in the 10PRINT code, what does the "1" in "RND(1)" do?

## complete the vector math handout and we'll go over it in class on Tuesday

## develop: a small 2-3 minute "treasure hunt" game prototype
- short game about exploring a space, finding 4 landmarks / clues, culminating in a "treasure" or goal
- camera perspective can be 2.5D "top down" / or a "third person" mode, up to you? also, you can write camera code, OR you can just parent the camera to your player object, it's up to you

#### 1. prototype the world in the Unity editor
add a big floor plane; roughly place landmarks / obstacles / game objects, for now just use cubes as placeholders for all this

#### 2. prototype a capsule player controller
make a player object that we can control with WASD and/or Arrow Keys.... you choose the complexity:

**OPTION A: if you don't need collision in your game,** you can reuse the simple CubeMove.cs controller we made in class

**OPTION B: if you want collision detection,** you will have to use [CharacterController](https://docs.unity3d.com/Manual/class-CharacterController.html) (specifically, [CharacterController.Move()](https://docs.unity3d.com/ScriptReference/CharacterController.Move.html) )... try translating the pseudo-code below into C#:

    // put this script on a capsule with a CharacterController component on it
    // also: make sure to parent the Main Camera to the capsule, behind it (third-person game) or above it? (top-down 2.5D game)

    // make sure you assign this reference in the inspector
    declare a public variable of type CharacterController called "cc"

    UPDATE:
	// TODO: make sure to multiply directions and values with speed values
	// TODO: make sure to make each value FRAMERATE-INDEPENDENT

	if player holds W, call cc.Move( this transform's forward direction )
	if player holds S, call cc.Move( this transform's negative forward direction )
	if player holds A, rotate this transform to the left
	if player holds D, rotate this transform to the right

	// TODO: I wouldn't bother with jumping, but if you have to, look on the CharacterController.Move() manual page for more on that

      // apply gravity
      call cc.Move( downwards )
#### 3. write a hint script
hint system that measures the player distance or position, and offers appropriate on-screen text clues, for example:

     if ( Vector3.Distance(player.position, palmTree.position) > 10f ) { 
             uiText.text = "go West until the palm tree!"; 
     } else if ( player.position.z < -30f ) { 
             uiText.text = "you went too far south!"; 
     }
#### 4. write a treasure script
lets us press [SPACE] near the treasure to win, with text that says "press [SPACE] to pick up treasure"... and then text changes to "you win!" after we pick up the treasure

if you need to review how to use Text UI in Unity, [here's a video tutorial](https://www.youtube.com/watch?v=wlY5sRewfVQ) (or, you can parent a 3D Text Mesh to your camera, and that's kind of the same thing)
#### 5. art pass your prototype
when you are done prototyping with cubes/spheres, do an "art pass" and spend 1-2 hours in Maya to model some assets
- player model (could be a pirate ship? a person hunting for treasure? a UFO looking for cows to abduct?)
- 4+ unique landmark models (a shipwreck? a duck-shaped rock? a palm tree? a giant floating apple? be as weird as you want, just as long as it's not too simple and not too complex and you made it yourself in Maya)
- the treasure object
- NOTE: when you replace art assets in-game, just parent the Maya models to your prototype objects, and turn off the placeholder renderer... e.g. if you had a capsule character controller, then just parent your new Maya model onto the player object, then turn off the capsule's mesh renderer... there, done! **do NOT remake the entire object from scratch!**
#### examples from previous semesters: 
[Mid-Life Crisis](https://mguimaraes42.itch.io/treasure-hunt?secret=dN2RrBArpjNjIxgNv2qdaI6gUA) | [Martian Treasure Hunt](https://katesmith.itch.io/martian-treasure-hunt)

***
add links to your treasure hunt WebGL players below here
***
Jack C: https://namada.itch.io/assign02-treasures?secret=3htQ7jpM1HphoPht9phmPmA9tFQ

Jack G: [https://jg4656.itch.io/burglar-maze](https://jg4656.itch.io/burglar-maze)

Jack T: https://jht301.itch.io/treasure-hunt?secret=njDmKxHnnwKyEhDFp2CsQrUzAxE

martin: [colors](https://kariomart.itch.io/colors)

Nick: [https://_nick.itch.io/treasure-hunt](https://_nick.itch.io/treasure-hunt)

Noelle: https://ncm301.itch.io/mushroom-game?secret=tA2AUDb1S4hiu9QTzyfI2sVoBE

Rachel: https://rg3112.itch.io/cool-treasure-gam (zoom out a few times!)

Abby: https://abbya.itch.io/find-the-signal?secret=FLeCI2DFg5g0dKTTQ4pi6eEuKjo (If you can't read it that's fine, I purposely used an annoying font.)

Allison: https://ahw301.itch.io/dog-maze-search

Sam G: https://sgg314.itch.io/true-find-the-game

Sam Hill: https://sjtre.itch.io/game-dev-week-2-hw-?secret=Z7uIFBQcuvSivsspSH8OLaVAF2w

Jonah: https://gaynor.itch.io/national-treasure

Clair: https://rialc.itch.io/random-maze-gen?secret=sTT4hcsMBAKl29jNJGxI5BK0MY

Spencer: https://spencerpilarski.itch.io/week-2-homework-pirates

Spencer B: https://spencerer.itch.io/g-spot?secret=Xwxk0cm8IqfKWFnUVu0tqtBEbc
***

# WEEK 1 HOMEWORK, due Sept 12
### PREP: download and install Maya 2018 [free student edition](https://www.autodesk.com/education/free-software/maya) before class on Tuesday
### HANDOUT: complete Intro to Code handouts 2 and 3
- we will go over this next week in-class, but it is NOT for a grade... it is to review code + gauge your comfort level with code
- you can do this with a classmate, but make sure you understand each other's answers, don't just copy responses
### DEVLOG 01: read ["the door problem"](http://www.lizengland.com/blog/2014/04/the-door-problem/) and write 100+ words on [your devlog page](https://github.com/radiatoryang/fall2017_intermediate002/wiki#how-to-make-your-devlog-page) and answer these questions:
1. what's the main point of this post? 
2. which job sounds the best/worst? 
3. did any of the jobs surprise you?
### IN UNITY: re-create any place in NYC with a door (your apartment, including the door? the front of the Empire State Building? etc) using 3D primitives 
- place at least ~150 objects (cubes, cylinders, spheres, etc.) AND/OR spend at least 2-3 hours on building the scene (hint: remember to use Ctrl+D / Cmd+D to Duplicate objects!)
- add fog (check the bottom of the ["Lighting" tab in Unity](http://docs.unity3d.com/Manual/GlobalIllumination.html) )
- make a custom "procedural skybox" [first-half of video tutorial HERE](https://www.youtube.com/watch?v=QT-6u6NLaus)
- add custom music (school-appropriate) [video tutorial HERE](https://www.youtube.com/watch?v=OvM5kW8PdGo)
- import a custom font (www.dafont.com) (http://docs.unity3d.com/Manual/class-Font.html)
- add a text label (what is this place?) using 3D Text / "Text Mesh"
- static camera ONLY! no player controllers or input allowed!
- build out to WebGL, upload to itch.io
- examples: https://je1067.itch.io/apartment-exercise / https://beckett-m.itch.io/nyc-location
***
paste links to your WebGL player on itch.io below here!
***

- (example) Robert: https://radiatoryang.itch.io/shapeshit
- Spencer P: https://spencerpilarski.itch.io/homework-1
- Jack C: https://namada.itch.io/assign01-door?secret=C4lXIsjQ8htP0RAEPv3wyYyrqOQ
- Jack T: https://jht301.itch.io/door-project?secret=lj7wK9qGxnWyBS9FQI612cTQXMk
- Allison: https://ahw301.itch.io/the-trump-porta-potty
- Abby: https://abbya.itch.io/forbiddenplanet?secret=8Vwjl5Sdm8L6UFTA8RJaePvsCNI
- Jonah: https://gaynor.itch.io/guggenheim
- Rachel: https://rg3112.itch.io/the-room
- Martin: https://kariomart.itch.io/taj
- Nick: [https://_nick.itch.io/the-met](https://_nick.itch.io/the-met)
- Noelle: https://ncm301.itch.io/week-1-scene?secret=6j977oaju0Zr38o21UKz0sWSPzc
- Sam Grant: https://sgg314.itch.io/door-homework-assignment-extended-version
- Sam Hill : https://sjtre.itch.io/game-dev-week-1-hw-my-apartment?secret=YUraYSNuyxzv5fHEZAtyvXup2oM
- Spencer Bernstein: https://spencerer.itch.io/metrograph
- Keya You: https://keya.itch.io/ctf?secret=fH7v2rK96wp1mObJ7DyCpUlD30
- Clair: https://rialc.itch.io/kurts-place?secret=gj5AecfI1dPE2OFITN2zb29DsW0