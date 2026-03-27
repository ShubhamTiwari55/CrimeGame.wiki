## Post 08: 
Hi Again... Its been two months since last update. So lets see what is being done during this time...

### Editor Upgrades
Most of the work is done for editor. I can create levels, edit them, export/save them...Plus it got big additions like Objects, Tags, Links, Mask layer (Useful for various things like biomes, spawn areas, etc...) , a major UI redesign (Uses child parent system, Reusable for game too) and lots of quality of life features. So most of the bulky engine work is over, and plan is to focus on game side...
<img alt="image" src="https://github.com/user-attachments/assets/a8165cf4-4133-4055-8f58-3fec05f3d960" />

### Project Clean up and Architectural Changes
A lot of time is spent on removing the old game architecture (And Gutting majority of old code) and replacing a new UI <-> State <-> Controller System along with ECS (Entity component system. Like Gamestate class holds various sub classes like map, player, asset managers, time system etc...). For next update (Possibly May) I will try to finish work on prototype maps. 
<img alt="image" src="https://github.com/user-attachments/assets/5d16282b-2663-4a88-9101-bf08a021a831" />
<img alt="Screenshot (95)" src="https://github.com/user-attachments/assets/31bd579f-72c8-4d17-ae0c-06cd0b5710ca" />

_Published Date 27 March 2026_
## Post 007: New Year and New Problems

Hi Everyone... I know, I usally post logs at the end of months, But next one will certainly be at the end of April. So Lets Breakdown what I been doing.

### Brand New Editor
So, in November, I tore down the entire editor down and Rebuilt it. This time with a stroner Architecture of Editor Data <--> Editor Controller <--> Editor UI, with most important thing for project, Event Bus.

In the Old Architecture, it felt like adding new tools felt like, adding a new mountain but also massivley changing the surrounds just to make sure it fits... This new Architecture is better, as new Features can be added without any rewrites or bugs to older ones, and has good debugging supports...
<img alt="image" src="https://github.com/user-attachments/assets/f0cb264c-87b5-45d2-b3f5-3aad527c2141" />

What it can Do.
*   Supports Brush, Eraser, Rectangle (Free form and snapping to grid) and pointer tool
*   Supports Multiple Layers and Layer Types (TileSet, Objects, Collision, Navigation etc...)
*   Supports map saving (in .json), loading and exporting (in .map)
*   Supports Infintite Drawing space (Using chunks) and zoom levels (0.5x to 4x)

### Grass Rendering. and Rendering Pipeline.
From Last Devlog, I have mentioned about world rendering part of this project, which all about graphics.

<img alt="Screenshot (25)" src="https://github.com/user-attachments/assets/85661b2c-e527-47da-8d64-5d1d41caed1a" />
This is just Dynamic Render Target, intend to draw all the moving parts of the world from grass to building. And this is also the old grass rendering, which is just a random draw of one of 4 possible grass sprites with some constrains like no overlapping etc... It looks good. but It can be better

**Forest grass**
<img alt="image" src="https://github.com/user-attachments/assets/cec40321-7357-455e-979f-898df4ce8332" />

**Wheat Field**
<img alt="Screenshot (38)" src="https://github.com/user-attachments/assets/7b6146fe-8f43-4697-9aeb-fe1d141a92b1" />

**Pixelated Wheat Field**
<img alt="Screenshot (39)" src="https://github.com/user-attachments/assets/9bb3c4fc-734c-4f44-a2d7-9a7d3276a083" />

**Marsh Grass**
<img alt="Screenshot (32)" src="https://github.com/user-attachments/assets/b0b03367-73a6-41f2-ae1f-6b59229dbc4a" />

**High Land Grass**
<img alt="Screenshot (42)" src="https://github.com/user-attachments/assets/6a2c2644-538b-46fd-989f-68ea776f506f" />

**Desert Grass**
<img alt="Screenshot (43)" src="https://github.com/user-attachments/assets/b037f3a7-7cef-453c-bba3-85dc9afdeaf4" />

I do know, there is a bit of Style Clash, especially with Forest grass and pixel man. Porblem is that, when u draw the grass in same resolution as pixel art, it tends to horrible anti aliasing and insuffiecnt pixel density to draw anything. I will solve, and one big problem is depth matching, as currently our player is drawn over the grass, not in it... But this is a robust system, as all these grass types can be made by changing 15 parameters.

### Extras: Lighting and New Arts

Reworked Lighting model, with more work to be done
<img alt="Screenshot (13)" src="https://github.com/user-attachments/assets/c2dd8477-b6f5-4d44-9284-2e5c56b844dd" />

More crops are being added (New ones are Turnips, Daikon, Beets, Celery and Corn) and further more will be added
<img alt="image" src="https://github.com/user-attachments/assets/94489992-a4a6-47cc-bdd7-23dfea02d0d9" />


_Published Date 09 January 2026_

