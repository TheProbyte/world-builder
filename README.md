# Blockout studio

A simple 3D blockout tool that runs in the browser. Build a rough scene, animate people and cameras, then export an MP4 to use as a video-to-video reference in Seedance, along with a matching prompt.

Open `index.html` in Chrome, Edge or Safari. There is nothing to install, but it needs an internet connection to load three.js and mp4-muxer.

## Quickest start

**Quick shot** makes a finished, editable shot from four choices: who, what they do, how the camera moves, and where.

## Workflow

1. **Worlds**: open a starter (street, dialogue, chase, drive-by, empty), a world made for you, or one you saved.
2. **+**: add people, cars, walls, props, boats and landscape (sea, open ocean, rocks, trees, islands). Drag them into place.
3. **Draw path**: select a person and click spots on the ground. They walk or run there on their own. Or press **Record** and drag them while time runs. Pick a **Walk style** and a **Body** for each person in the Object tab; the prompt describes the walk in words.
4. **Camera**: look through the shot camera, drag to frame it, then pick a move such as push in, circle or slide.
5. **New shot**: cut to a new camera at the playhead.
6. **Export**: make the MP4, say who each coloured stand-in becomes, and copy the prompt.

## One world, many scenes

A world is one place. It holds as many **scenes** as you like (up to 40), and each scene has its own people, timing, shots and exported video. Press **Scenes** to see them as a grid or a list, switch, rename, reorder or delete them. A new scene can:

- **carry on from the end** of the current one, with everyone and everything where that scene left it
- be a **copy**, to try another version
- be the **same place without people**

The land and trees are shared by all scenes. Everything else belongs to its scene, unless you press **Put in every scene** in the Object tab.

## Walk around

Press **Walk** (W) to stand in the scene at eye height. The bright frame shows exactly what a camera there would see.

- Computer: W A S D to walk, drag to look, Shift to run, Space to jump, Q and E for eye height, scroll for the lens.
- Phone: left thumb walks, right thumb looks. Tap a spot to go there.
- **Use for shot** moves the current camera to where you stand, **New shot here** adds one, and **Record my walk** turns your walk into the camera's movement.

On a phone, **Film shot** records with the phone itself. It starts from where you stand, counts down, then runs for the length of the shot. Turning the phone aims the camera, and real steps, or steps on the spot, move it forward. Change **Each step** to cover more ground in a small room, and use the left thumb to go backwards or sideways. This needs Safari or Chrome with motion allowed: the Claude app does not pass motion to pages.

**Full motion** also follows crouching, leaning and stepping in any direction, using the phone's own augmented reality tracking. It needs Chrome on an Android phone, or Kite with its room tracking, on https://theprobyte.github.io/world-builder/. In another Android browser, **Full motion** opens the current world and spot in Chrome. **Your movement** makes each real metre count for more, for small rooms.

Walls, doors, steps, hills and water behave as you would expect. People and animals do not block you.

## 1970s moves and film looks

The Camera tab has **1970s moves**: crash zooms, three quick zooms, a slow searching zoom, whip turns, circle and zoom, and a slow lean. The Scene tab has **Film look**: faded print, gritty street, soft and dreamy, bold horror colour and Super 8, with strength, grain, dust and light leaks. The look appears in the camera view and the MP4. Untick **Show it in the exported video** to keep the video clean and only mention the look in the prompt.

## Size and measurements

One square is 1 m, or one block. An adult is 2 m tall. The ground and sea run to the horizon, land can be shaped over about 4 x 4 km, and things can stand up to 2 km from the middle. Sizes and distances show while you drag or resize; press **M** to keep them on.

## Land and trees

**Shape the land** (T) raises, lowers, smooths and flattens the ground, paints it (sand, grass, rock, earth, snow, road) and plants pines, leafy trees, palms, bushes, tall grass or rocks. Set the brush size, strength, density and plant size. Hold Shift for the opposite. Up to 12,000 plants per world.

## Your own objects

Select several things and press **Ctrl+G** to group them. **Make one object** joins them so they move, scale and follow paths as one. **Save as my object** also keeps it under **+** for every world. **Break apart** gives the pieces back. **Travels with** lets a person ride in a boat, and **Float on the waves** makes it bob.

## Export format

H.264 MP4, 24 fps, no sound, 2 to 30 seconds, up to 1080p. That fits the published Seedance 2.5 reference-video limits on [fal.ai](https://fal.ai/models/bytedance/seedance-2.5/reference-to-video/llms.txt): MP4 or MOV, 1.8 to 30.2 s, 24 to 60 fps, at most 200 MB. Other apps may set their own limits.

## On a computer

Right-drag orbits, middle-drag slides the view, and scroll moves toward whatever is under the mouse. Keep going and you pass through walls to what is behind; you never go down through the ground. On a phone, pinching does the same toward the spot between your fingers. Click selects, dragging over empty space draws a selection box, and Shift adds to the selection. Dragging a person or prop still moves it. On a trackpad, Alt-drag orbits. **G**, **R** and **S** move, rotate and scale with the mouse; X, Y or Z locks an axis, and typing a number sets the exact amount. Hold the right mouse button with W A S D to fly. In the timeline, Ctrl+scroll zooms, Shift selects several keys, Alt-drag copies them, and Ctrl+C and Ctrl+V move them to another time or another object. **Ctrl+K** finds any command by name, and Help lists every shortcut.

## On a phone

The picture fills the screen, with a small dock at the bottom and two thumb sticks above it.

- **Move around:** the left stick moves you, the right stick looks around, and Up and Down raise and lower you. Dragging an empty spot and pinching work too.
- **Add:** tap Add, tap a picture, then tap where it goes. Tapping on top of something stacks it.
- **Edit:** tap a thing and the dock changes to its tools. Drag it to move it, pull the orange ring to turn it, and tap Done when finished.
- **Camera:** tap Camera to look through it. The same sticks move and turn it. **Save spot** at two different times makes it glide between them, and **Film** records what your thumbs do.
- **Timeline:** pull up the handle above the play button. Tap a spot or action to select it, then drag it to retime it. Pinch to zoom.
- **More** has everything else. The name at the top left opens scenes and worlds.

Under More, **Thumb sticks** turns the sticks off. In Camera, More also sets what dragging the picture does: Circle, Turn, Slide, Zoom or Lean. All of it works with the phone sideways too.

## Saving

**Save** (Ctrl+S) keeps the whole world, with all its scenes, in the Worlds gallery. When the page runs as a claude.ai artifact, saved worlds and objects also sync to your Claude account, so a world saved on a phone shows up on a computer and the other way round. The unsaved world you are working on stays on its own device. If two devices change the same world, both versions are kept.

Opened as a local file, worlds stay in that browser. For a backup, or to move one by hand, use Save file and Open file in the Scene tab.

Syncing needs the artifact's `db` and `user` capabilities. Each world is one document under `data/users/<id>`, which only that person can read, at most 256 KB each. A typical world is around 40 KB. One with more than about a square kilometre of sculpted hills can pass the limit and then stays on its device.

## Adding a built-in world

Add an entry to `SCENES` in `index.html`. It appears in the gallery under "Made for you". `coast` is the worked example: it places objects from pixel positions measured in a photo. `coastworld` builds four scenes on top of it. `village` is the largest: ten houses and a church built from boxes as movable objects, placed from a camera solved against an annotated frame, with eight scenes from the boat to the second house.
