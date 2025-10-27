## Post 6: October.
Hello Again... lets just see what we did in this 3 month time (most of the work done in sept to oct only)...

### Development Status
So, Current efforts in development has been to work on systems and even more work on laying out the systems. for this post, i have few worthy things to show. for next post in december, i will try to piece together a playable build for first area of the game (Aka Actual world building)

### Vegetation, Vegetation and Vegetation
<img width="1270" height="714" alt="Screenshot (6)" src="https://github.com/user-attachments/assets/ee001dc2-f560-444c-a8bb-7067a10dcc4b" />

 A lot work in art side is being done for vegetation from crops to plants & fauna, as first area of the game will have a lot of greenery, and a lot of emphasis on farming, with depth and complexity for mechanics of rotting past season, rip with various stages like under ripe, ripe and over ripe etc... But at the same time, i don't want to feel so mechanical that it feels like an game disguised as excel work. there is a lot of quality of life , and easy to pick of mechanics to i want to add to the system, like rotting, only happens after a week into next season, marking a smooth shift in seasons etc...
<img width="953" height="390" alt="log_plants" src="https://github.com/user-attachments/assets/7d618638-cad2-4788-b954-4267b9378738" />

 Below are current sprites for Leek and carrot growth stages. I want to introduce variation to crops and also teach how genetics in real life work too. Here we have 4 types of carrots, with multiple colors from orange, violet, yellow and red. From a store bought seeds, u will get orange more consistently, while wild carrot sees offer more diversity. This mostly inspired by how different vegatbles like bell peppers or carrots can be multiple colors. This kinda feature is present in Stardew valley with its flowers like blue jazz, poppey and summer spanges.
<img width="1221" height="730" alt="log_plants2" src="https://github.com/user-attachments/assets/b843c49c-f245-456e-a982-b3121b5e17d6" />

### Editor and Shaders

 In programming side, work in done mostly on shader this month, and some on editor with addtitions of Layers, multiple tilesets, and tools (broken but present). In next devlog, i will transform it more, to add save & load, and add a map file type to translate map from editor to game.

<img width="1278" height="753" alt="log_editor" src="https://github.com/user-attachments/assets/3afb023a-ee61-48ab-8311-1dd07b48bc06" />

Working rain shader, with parameters to control angle, speed, strength, and even sprites and splash particles. and a seperate shader for color grading. I do know that monogame - DesktopGL, the version I currently has strict hlsl limitations like one textCoord per shader or Support up to SM_3_0 etc or aggresive optimizations leads to weird features... so it is hard, but rewarding to work with it. Goal is to expand this system so that this shader system can be used for multiple effects we will need in future like snow, fog, and many weather and effects...

<img width="1269" height="714" alt="Screenshot (8)" src="https://github.com/user-attachments/assets/5d525c70-dab3-43d0-8e74-06c56a731964" />

_Published Date 27th October 2025_

## Post 5: Big Time Jump
Hello Again... Its been a while... lets just see what we did in this 4 month time...

### Development Philosophy changes
So, I made a big change that made developing and learning the engine much easeir... So, what i did was create a mega project with mini projects inside it which will be used to develope different systems seperatly... one is for world rendering, another is for physics, or animation... This way i can polish each aspect to the best fit, and combine it in the final project to finish a full game... so, that is it for now, lets move on to new additions i made so far...

### World Rendering
![Screenshot (510)](https://github.com/user-attachments/assets/0b253aac-a9a2-49ea-849e-1052078456a5)

this just a very basic prototype of the forest area and also, world rendering order from taking sprites, and placing them on world grid etc... u will see more updates to it in future

### Physics based Wind - Tree movement

For now its basic and unpolished. But it has the potential. It uses nodes and bones to move each sprites of tree (in this case each branch of tree)

https://github.com/user-attachments/assets/be24e6d1-7da6-466f-9eb7-c6f64ccdc0ec

### Animation and Art Works
 
So, Far some work is begin done on the character animation (in asperite) and building and world (and its assets) (in PixiEditor).


![Screenshot (508)](https://github.com/user-attachments/assets/b6f6e785-efa4-4689-b2e0-bd9f58c63e23)
![Screenshot (509)](https://github.com/user-attachments/assets/b36daa6c-eca1-404b-977d-454836d0a7b5)


### Future 

Next Post/Update will be by End of October

_Published Date 29th July 2025_



## Post 4: Slow March
Hello Again... Everyone... Its a long time, since last progress report.. So what is been done in these two months?

### Feburary - Side Project
  So, I worked on a side project for this entire feburary and late march on a side project. It is a web based offline only game, that runs entirely on client side... 

It might been unnessary, as It is not completed... I might finish probably sometime really later. But it does hold some fundamentals that we will be using for this game, like camera, dialogue trees, Shader Work or Interior Management system etc

![Screenshot (422)](https://github.com/user-attachments/assets/801f445b-74b6-42bd-81c3-2aecd0cb58f9)
![Screenshot (438)](https://github.com/user-attachments/assets/fabe10c9-7be1-41e4-ac2f-451786277f24)

### March (Last week) - Real Progress
 So, I did work on some part of editor after january, but also want to layout another fundemantal in the editor and also rendering part - Lighting...
So, I created some prototypes of some high level concepts i want to use in this game, like Ray tracing (Still working), Multi Pass Rendering (we render game in 480 * 270 natively, then upscale it to 1920 * 1080, and then apply lighting and shader effects), Dynamic Shadows etc...

![Screenshot 2025-03-31 032135](https://github.com/user-attachments/assets/bb5063ce-55d3-41f5-87df-e009956fd876)
 
_Has a almost 3d like shading. For this we use normals from a normal map of ball_

![Screenshot (460)](https://github.com/user-attachments/assets/0afe6b05-5ae5-4c8c-95c1-0e7f39193f59)

_Using ray from light source. We will add more feature like Actual ray tracing techniques like deffering and scattering of light etc_

### What's Next?

We will see next post probably at the end of july, as i will have two months of summer vaction free to work on this. So, progress in april and early may will be slow as I do have other things like acadamics & mini - projects etc to take care.  So, see u next time

_Published Date 31th March 2025_

## Post 3: Redefining the Contour (Redéfinir le Contour)
Hello Everyone, again. So, after a month I'm here to show progress made so far in January. And I will be sharing some new changes and ideas for futures.

### Technical Basis
The progress for this game, is happening... but slowly as expected. Gettting used to Visual Studio and Monogame is great, as it is a workspace if you know what you really want. There are ofcourse some weird things with visual studio, as in microsoft fashion.

I am, for now reducing time spending on game to create a level editor for the game. I did tried Tiled and Level Designer Tool kit (LDTK). Both are great, but kinda either not advanced enough or difficult to import into game. So, I am making custom editor for the project. Same goes with GUI elements.

Also, For future and reducing workload, I will be adding Monogame.Extended to the project. It has cool Scene-Entity managment system and inbuilt UI and Physics Elements.

![Editor - Alpha](https://github.com/user-attachments/assets/25019a7f-0ae2-4a0e-b3fa-501ff5a35bed)

What does this editor do? Its purpose is for Map creation, tileset, Entity management and Other Cooler features. This makes ingame intergration and modification easier, without having to switch between multiple tools. In most likelyhood it will take like 3-4 months to finish it with feature rich. So, Its a heavy work. Usally most indie devs use other tools or use Engine feature. but monogame is not a engine. its a revived Xna frame-work.

### Progess on Other Exciting Aspects
I am not really a great programmer, infact probably least programmer among my CSE friends. But what I am is a great artist. So far, in graphics I just made a prototype of Protaganist for scale and artstyle. After finishing and polishing this model, I will focus on animation. 

![Character Art Style](https://github.com/user-attachments/assets/a84735e0-5cb4-4b6b-9154-8aead4f888ea)

And Also, I been researching about Ilwaco and Cape of Disappointment for creating an authenic nature and countryside of Pacific County. After finishing Level Editor, I will focus on map-making (Which is my most exciting part). For now, I am just laying out maps and landscape. Probably show them in future when done.

Next Update will probably be in first week of March or something. So stay tuned

_Published Date 27th January 2025_