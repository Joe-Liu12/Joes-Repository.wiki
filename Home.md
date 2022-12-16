Journal Week #1 9/3/22

What have you learned from watching recent development in game & simulation development ? I recently began learning about some of the upcoming being featured by meta. One game caught my eye because of their previous revolutionary title I'd researched previously. Stress level(VR game company) previous developed 'Boneworks' which was the first game of it's time to truly give the player the complete vr physics based experience. Using inverse kinematics and unity they were able to create a fully functional physics based body. In the game you would be able to see you virtual body and it would interact with objects and terrain within the game.
Link: https://www.youtube.com/watch?v=UzximcHLn34&ab_channel=MetaQuest

What have you learned on Unity ? I learned how to add and manipulate 2d rigidbody velocities in order to move the player side to side and left to right. I also used a tutorial on youtube in order to add a 2d platformer mechanic where the player is able to jump off the wall and gain upward momentum. This mechanic also for the player to scale the wall. I was able to script hitboxes on the bottom left and right of the player to detect whether the player was on the ground or sticking to a wall. In the code I also used gizmos the display the hitboxes on the player(which was a cube) during play mode.

What issues you encountered and how can we addressed them? I've ran into a few minor issues where I forgot to the set the objects in the inspector because I'm using public and/or serializing private fields in order to see it in the inspector. This would cause the script to not work properly until the object was set. Also manipulating hit hitboxes proved tedious but no major issues there.

Journal Week #2 9/15/22

I learned about Unreal 5 engine's lumen. It's a lighting system that is able to render your scene in realtime and it very powerful for both game development and cinematic renders. This pushes the industry forward allowing for creator to quickly pump out works of art without the lengthy process of rendering it every time you want to see what it will look like.
Link: https://docs.unrealengine.com/5.0/en-US/lumen-global-illumination-and-reflections-in-unreal-engine/

I've been learning about how to use unity events and how they can make your unity projects more organized. I went through a few tutorials on youtube. I came to the conclusion it takes more time to setup initially but once setup is complete it can be applied to any object. This is very powerful if you intend on using the same or a similar event on many objects.

I didn't encounter any major issues this week.

Journal Week #3

I've been messing with and reading about Stress Level Zero's Bonelab game that was released. You are able to mod in your own character or any 3D model. In essence you can play as anyone you want. I'm currently looking into seeing how to mod the game because they have allowed anybody to use their sdk which is in Unity.
Link to modding tutorials for BoneLab SDK: https://www.youtube.com/channel/UChAddbocIBUqRB_SiR2WIxg

I learned about 2D tilemaps in unity using youtube and the unity api. I was able to figure out how to put a collider on a tilemap to use as the foreground of a 2D platformer level. This is useful to the creation of our game because it allows us to quickly build out new levels and change and adjust old ones just as quickly. These tilemaps can also be used as the background scenery for the level.

I ran into a few issues with the tile maps. I'm not sure how to effectively slice sprite sheets in order to use them as tiles. Depending on the sprite sheets it's easier or harder to get the sprites into tiles cleanly. Also I learned the hard way that you need to apply your tilemap collider before you start painting the tiles because it will not apply to tiles which have previously been placed.

Journal Week #4

I've been reading and learning about unity ECS (aka DOTS) which has been around but is relatively new. ECS allows developers accommodate a larger amount of gameObjects. ECS differs from monobehaviour because it uses entities instead of gameObjects. On the learn unity webpage is says "using data-oriented design (DoD), as opposed to the object-oriented approach of Unity without DOTS."
Link: https://learn.unity.com/tutorial/what-is-dots-and-why-is-it-important#5ef9fe55edbc2a002094eff1

I learned how to create a moving platform in unity through scripting. I used unity's movetowards command in order to move the platform to a certain area. I created two separate gameObjects to act as start and end positions. In the code I detect whether the platform has reached the end position and once it does I change the platforms destination to the start gameObject. Then once it reaches the start the same thing happens and it begins to move towards the end position. This cycle repeats endlessly. All in all this is how I created my platform.

Besides syntax errors and forgetting to set random things in the unity editor the only major issue I ran into this week was making sure the player animation for wall jumping did not trigger when the ability was not yet unlocked. The way I solved this issue was by locking the the wall jump animation logic behind an if statement that checks if the player has the ability or not.
Journal Week #5

Meta human is a tool that allows you to quickly create realistic humans and use them in cinematic stories or games. Using meta humans you can scan anybody and get a 3D model from it. The realism allows developers to bring their movies, games, and much more to an entirely new level. There are so many possibilities when it comes to using this tool and the best part is that it's free and a cloud tool.
Link: https://www.unrealengine.com/en-US/metahuman

I learned how to effectively use the onTriggerEnter function in unity. This function allows for you to detect when an object collides with another object. I learned you can detect specifically which object you collided with by using CompareTag in an if statement. By using CompareTag you can set tags in the unity editor on gameObjects and then in the script you tell which tags it should be looking out for.

Issues I ran into were I didn't assign the tag in the editor to the object I wanted to collider with so it wasn't working until I finally assigned the correct tag to the object. Also you need a rigidbody on at least one of the objects in order to have objects collide.

Journal Week #6

Mixamo isn't a new tool by any means but I think it's revolutionary for aspiring game developer who don't have dime to spare. It's a free tool that is based on the web browser making it's accessibility very easy. The tool allows you download free textured and game ready characters. Also you can choose from a vast variety of animations and apply them to your character and immediately see them preforming the animation in your browser. Then you can download them and apply them to you game, animation, movie, or whatever you want. Mixamo also provides a auto-rigging tool for any 3D model. So you can have mixamo rig your model and then apply any animation on the site to your character.
Link to website: https://www.mixamo.com/#/

I learned how effectively organize my scripts by creating new classes for each function. I know there's better ways out there but this was simple for me. In order to avoid the long spaghetti code on one script for example having all you features crammed into one player script. Instead I create a new class for each feature. I can still communicate with the other scripts because I set the variables I need to access to public.

Problems I ran into was getting access to other variables from other scripts. I solved this by creating a public class and accessing the script directly by assigning it in the editor manually.
Journal Week #7

I learned unity has their own 2D rigging system. I messed around with the rigging system a bit but was unable to make reasonable progress but I got more familiar with how it works at least. The rigging system allows for you to setup limbs and create your own animations with the rig. This makes animation much easier and can be used for pretty much any 2d side scroller. Once you have your character setup all you have to do is create animations.
Link: https://learn.unity.com/tutorial/rigging-a-sprite-with-the-2d-animation-package

I learned how to use unity raycasting in both 3d and 2d. Basically unity allows you shoot a invisible line from any gameObject pointing in any direction. Using layer masks in unity you're able to tell the raycast which layers it can and cannot hit. For example if I wanted a raycast to go through a wall I would exempt the wall layer and it would allow for the raycast to travel through it without colliding. Raycasts are important because they can bee used for practically anything in your game. For example my 2D enemies can use raycasts to detect whether the play is in front of them or not and whether to attack or retreat from the player.

I ran into issues with raycasts detecting specific gameobjects. I solved the issue by creating new layers and telling unity which layers the ray could pass through and which it could not.

Journal Week#8

The meta quest pro is a new virtual reality headset being developed by meta starting at a cost of $1499.99. The headset will allow for both Augmented and Virtually reality, and is targeted for industry and work environment. However is still can be used for entertainment.
Link: https://www.oculus.com/blog/meta-quest-pro-price-release-date/ 

I learned in unity how about the function SendMessage() and how to use it. It's essentially an easy way to communicate with other scripts. It's nice the use when you're lazy and don't feel like caching a class or getting the another classes component, but ultimately it's a trap because it's not efficient and slow due to needed to search. 

https://docs.unity3d.com/ScriptReference/GameObject.SendMessage.html

Issues I ran into were trying to access other scripts in unity in order to communicate with them. For instance I wanted a fire to light up when the player collided with the trigger for the campfire. But I needed to tell the script on the campfire to turn the fire effect on by communicating through the player script to it.

Journal Week #9

Unity released their new multiplayer system utilizing networking with gameobjects. They even have a sample project anyone can download and reverse engineer and learn from. I have not personally downloaded the project yet but I have been reading into the need system and watching a few videos on how to get started. I'm familiar with PUN 2 also known as photon which is a plugin for unity multiplayer that has been around before unity's multiplayer's system and it seems similar in some ways. I look forward potentially learning this multiplayer system in the future.

https://docs-multiplayer.unity3d.com/

I've been working our game's enemy AI. Currently the skeleton is able to detect the player with a raycast and walks towards the player until the another ray that is shorter distance hits the player, then the skeleton will go into attack mode and start it's attack animations and function creating a hitbox that damages the player at the middle of the attack animation. 

Issues I've been having is getting the background of the tile map and the foreground to be stand out from each other. Currently the tiles are the very similar color so it makes certain objects in the foreground blend in such as platforms or bridges making it difficult for the player to tell the difference from the background and the foreground. 

Journal Week #10

Unity's particle system while not a new development is a very important one and is constantly evolving. I'm a beginner but I have begun watching videos about it. You can practically make any effect you want with enough time effort. In order to create new effects you modify variables such as numbers of particles, colors, size, shape, and much more. The possibilities are many.

I've been continuing to work on the enemies of the game while Josh figures out the camera movement. Then next enemy I'm working on is the archer. I copy pasted the same ai from the skeleton so I can detect the player in the same way. But I increased the seeing distance as well as the attack range because it's a ranged enemy. I also removed the code for the melee attack and replaced it with an Instantiate command. Instantiate is used the create gameobjects in game. In this case I created a prefab of an arrow and then used Instantiate to spawn it every few seconds and add velocity to it. That is process of how I created the archer enemy.

Issues I ran into were changing the skeleton ai to a ranged archer ai. It was difficult to decide which lines of code could stay and which had to go. I wanted to keep the core of the skeleton ai, such as detecting and walking towards the player but I didn't want the same animations and melee attacks. In hindsight I could've created a basic ai script and then used it as the blueprint for all my enemies instead of copying the skeleton ai everytime.

Journal Week #11
Unity's shader graph create is a newer way in unity that allows developers to create effects and dynamic materials for you game or application. While the result could look similar to that of a particle effect they are much different. And from what I have seen I think shader graph has much more potential. I watched a video tutorial showing me how to create a force field effect. From my experience if a bit similar to unreal engines blue print system in that you use nodes. However the nodes are used for creating distortion and various effects instead of scripting. Here the tutorial I followed.

https://www.youtube.com/watch?v=NiOGWZXBg4Y&ab_channel=Brackeys

I created for our game the third enemy which is a mini boss. The idea behind him is it's a skeleton that carries a shield and can only be attack from behind. Attacking while he is facing will result in zero damage dealt. The way I coded only being able to attack the boss from behind is by first creating a boolean that returns if the boss is facing right or left. Then I got the player and the bosses x position and using the direction the boss is facing and if the player was in front or behind the boss I decided if the player did damage.

Issues I ran into was figuring out the logic that would allow the player to only deal damage to the boss if it was behind him. But I explain above what I eventually decide to do in order to solve the issue.

Journal Week #12

Unreal Engine 5 has a new world partition tool that manages data based on distance. It divides large levels into sub levels and cells. It streams detail based on distance greatly increasing performance. rom my understanding this tool is a new way to control the level of detail through the large levels and increase performance automatically. 

https://docs.unrealengine.com/5.1/en-US/world-partition-in-unreal-engine/

In our unity game I worked on the checkpoint system. Since the asset pack we are using already has a campfire with a particle affect I used it as the visual checkpoint the game. In the player script I created a Vector3 variable which holds the position of the last checkpoint the player crossed. So the each time the player crosses a checkpoint I set the Vector3 as that position of that checkpoint then destroy the checkpoint trigger so the player cannot cross the same checkpoint again. 

Issues I ran into were getting the player destroying the trigger for the checkpoint because I didn't know how to get the object from another script but I eventually found out you can just get the gameobject from the collider variable in the on OnTriggerEnter2D function parameter.

Journal Week #13

Addressables are a way to manage your assets which helps with unity's loading time and memory. This allows you to determine which assets are loading the game this way you can load only the assets the player needs instead of loading everything causing the player to have to sit through a long loading scene. Addressables can also help with performance.

https://www.youtube.com/watch?v=C6i_JiRoIfk&ab_channel=CodeMonkey

I began working on the first phase of the final boss. In the first phase I want the boss stand on platform and play a cast animation and then a spell appears above the player that spills liquid on the player from a portal. If the player is hit with by the liquid they will take damage. For the spell I created a coroutine which I believe is specific the unity. Essentially it's a special function, but I used it as a timer so I can delay the attack hit box from appearing until the animation reaches the middle part where the liquid has spilled out of the portal. This script is put on the spell prefab. 

Issues I ran into was figuring out the waitforseconds coroutine. I have used it before but I forgot how to use some part of it. I was able to figure and the spell cast works to my liking. 

Journal Week #14
This link is about speculation on valves next headset. I'm very excited for this headset because the valve index was an incredible headset. The next valve headset called the deckard is rumored to be wireless and have increased resolution when compared the quest 2. I expect this deckard to over take the quest 2 which is currently the most affordable while being a top of line headset. 

https://www.gfinityesports.com/vr/valve-index-2-release-date-specs-price-deckard/

I've been working on finishing phase two of the boss. I used Invoke which I use to call a function but at later time. I used invoke to trigger the next phase of the boss. They way it works is once the player gets within a certain distance the boss locks the player in, by spawning locked doors and triggers an invoke which counts down however many seconds I set it to. When it reaches 0 I triggers a function that makes the boss go to the second phase. During the second phase the boss' platform is destroyed and it falls to the ground. While on the ground the boss continues to cast seconds but also has a melee attack. He uses the same ai as the skeleton on the ground but has much more damage and a large hitbox for his attack. 

Issues I ran into were the boss would run off the stage so I had to put doors to lock both the player and the boss in the room. Another issue was if the player dies they would spawn at a checkpoint outside of the boss room and be locked out by the doors. I solved this problem by putting a campfire within the boss room, that way the player could just continue fighting the boss until they won.






