# Concrete Jungle 3D

A multiplayer survival game about living rough in New York City. Dig through trash for cans and food, sell them at the can redemption, build a camp out of cardboard and barrel fires, and make it through the cold nights, alone or with friends.

## Download and play (Windows)

1. Go to the [latest release](../../releases/latest) and download **ConcreteJungle3D.exe** (about 50 MB).
2. Double-click it. Windows may show *"Windows protected your PC"* because the file isn't code-signed: click **More info**, then **Run anyway**.
3. The first launch unpacks the game (a few seconds, with a progress bar). Later launches start straight away.

Needs 64-bit Windows 10 or 11 and a graphics card with DirectX 11 or 12. Press **F11** to switch between windowed and fullscreen.

## Controls

| Key | Action |
| --- | --- |
| W A S D | Move |
| Shift | Run |
| Space | Jump |
| Mouse | Look around |
| Mouse wheel | Pick the next or previous hotbar slot |
| Ctrl + wheel, or + / - | Zoom the camera in and out |
| Left click | Swing, or use the selected item (cast and reel in with a fishing rod, fire a slingshot) |
| Right click or X | Pick up |
| E | Search trash cans, ask people for change, talk to trading hobos, enter shops, board a subway train |
| L | Light a trash can on fire (needs a lighter) |
| C | Sit |
| F | Eat |
| Tab or I | Bag, crafting and camp building |
| B | Build mode |
| T (hold) | Emote wheel: point at an emote and let go |
| M | City map |
| G | Give to another player |
| Enter | Chat |
| 1 to 9 | Pick a hotbar slot |
| F11 | Fullscreen |
| Esc | Menu |

**In build mode:** Z / X flips between the Camp, Furniture and Decor pages, 1 to 9 picks a piece, mouse wheel or Q / E turns it, Shift + wheel or R / F tilts it, T squares it up, left click places it, right click leaves build mode.

Walls snap end to end at whatever angle you turn them, and a corner post closes each joint. Aim at the top of a wall to stack another wall on it, or pick the **Scrap roof** and aim at a wall top to lay a roof across it. Standing under a roof halves the night cold.

The compass at the top of the screen points to your camp, the spot you were last knocked out, your dropped stuff, nearby fires and other players, with the distance to each.

## The city

The grid of streets and avenues is cut by **Broadway**, a brick-paved boulevard running corner to corner through a string of squares: Lincoln Square, Columbus Circle, Times Square, Herald Square, Madison Square, Union Square and Astor Place. Every corner has street signs and every shop has its own sign, so you can find your way by name.

Off the streets there's more to explore: **Central Park** with its pond, paths, a gazebo and a bandshell; the **rail yard** with boxcars you can shelter in; **the projects**; piers with sheds along both rivers; and an **elevated highway** along the East River that keeps the snow off anyone camped underneath. The map (M) labels them all.

## The subway

Look for the green globes and the **SUBWAY** sign, and walk down the stairs. It's warm down there, even on the coldest night. But the transit cops don't like loiterers: after a minute and a half they warn you, and after two and a half minutes they ticket you ($10, then $20, then $40). If you can't pay, they walk you back up to the street. The corner of the screen shows how long you've been down there and when the next train is due.

A train pulls in about every 48 seconds. While its doors are open, stand by one and press **E** to ride to another station: pay the $2.75 fare, or hop on without paying and hope the cops don't notice. Riding a train resets the loitering clock.

## Hobos who trade

Five hobos around the city trade with you. Walk up and press **E** to talk. The map shows them in green.

- **Tinker Tom** (the rail yard) sells gadget blueprints: the **slingshot**, a camp stove and a razor-wire barricade.
- **Sir Reginald** (in his armchair under the elevated highway) sells furniture blueprints: crate seat, armchair, cable-spool table, shelf, rug and lantern.
- **Lawn Gnome Larry** (Central Park, by the gazebo) sells decor blueprints: snake plant, plastic flamingo, garden gnome, Christmas tree, flag and an old TV.
- **Threads** (the subway platform) sells nine complete outfits, from a Cardboard Knight to a Traffic Cone King. Change your look any time in the bag's **Style** tab.
- **Jiggy Joe** (Times Square) sells emotes. Hold **T** for the emote wheel, point at one and let go.

A blueprint unlocks its recipe or build piece for good. The slingshot fires nuts & bolts: craft 8 from one scrap, or find them in scrap heaps and boxcars. Sit in your armchair, on your rug or on a crate to stay warmer at night, and use the stove as a small fire.
## Fishing

Craft a **fishing rod** from 2 wood, 1 rag and 1 scrap, or buy one at the pawn shop. Hold it, face the pond in Central Park and click to cast. When the float dips, click fast to reel in. The pond is full of fish; the river works too, but bites are slower and you'll pull up more junk. Cook raw fish on a fire (E) before you eat it.

## Music

The game comes with its own six-track album, *Hobo Survival Soundtrack*, played on real instruments: harmonica, guitars, fiddle, banjo, sax, trumpet, piano and strings. By default the music follows what you're doing: a wandering tune on the streets, a calm one at camp, a fight track, chase music when the cops are after you and a sad one when you're hurt or knocked out. In **Settings** you can switch to playing the whole album on shuffle, skip to the next song or change the volume.

## Playing with friends

- **Same network (LAN):** everyone opens **Multiplayer**. One player clicks **Host a game**, which shows their local IP address (for example `192.168.1.20`). The others type that address and click **Join**. Allow the game through Windows Firewall when it asks.
- **Over the internet:** the host has to forward **UDP port 7777** on their router to their PC. Friends then join using the host's public IP address.
- Online join codes aren't set up yet.

## Where things are stored

- Game files: `%LOCALAPPDATA%\ConcreteJungle3D`
- Saves (your character and camp): `%USERPROFILE%\AppData\LocalLow\Concrete Jungle\Concrete Jungle 3D`

To uninstall, delete both folders and the exe.

## About

Built with Unity 6 and the Universal Render Pipeline, with soft shadows, ambient occlusion, real-time reflections and colour grading that changes from golden hour to night to the fluorescent subway. The models and animations were made in Blender: each model is put together from simple shapes, then melted into one smooth, seamless surface. Music: *Hobo Survival Soundtrack*, with instrument sounds from GeneralUser GS by S. Christian Collins, rendered with FluidSynth.
