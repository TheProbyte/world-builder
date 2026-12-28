# Blockout studio

A simple 3D blockout tool that runs in the browser. Build a rough scene, animate people and cameras, then export an MP4 to use as a video-to-video reference in Seedance, along with a matching prompt.

Open `index.html` in Chrome, Edge or Safari. There is nothing to install, but it needs an internet connection to load three.js and mp4-muxer.

## Quickest start

**Quick shot** makes a finished, editable shot from four choices: who, what they do, how the camera moves, and where.

## Workflow

1. **Scenes**: open a starter (street, dialogue, chase, drive-by, empty), a scene made for you, or one you saved.
2. **+**: add people, cars, walls, props and landscape (sea, rocks, pines, hills). Drag them into place.
3. **Draw path**: select a person and click spots on the ground. They walk or run there on their own. Or press **Record** and drag them while time runs. Pick a **Walk style** and a **Body** for each person in the Object tab; the prompt describes the walk in words.
4. **Camera**: look through the shot camera, drag to frame it, then pick a move such as push in, circle or slide.
5. **New shot**: cut to a new camera at the playhead.
6. **Export**: make the MP4, say who each coloured stand-in becomes, and copy the prompt.

## Export format

H.264 MP4, 24 fps, no sound, 2 to 30 seconds, up to 1080p. That fits the published Seedance 2.5 reference-video limits on [fal.ai](https://fal.ai/models/bytedance/seedance-2.5/reference-to-video/llms.txt): MP4 or MOV, 1.8 to 30.2 s, 24 to 60 fps, at most 200 MB. Other apps may set their own limits.

## On a computer

Right-drag orbits, middle-drag slides the view, and scroll moves closer. Click selects, dragging over empty space draws a selection box, and Shift adds to the selection. Dragging a person or prop still moves it. On a trackpad, Alt-drag orbits. **G**, **R** and **S** move, rotate and scale with the mouse; X, Y or Z locks an axis, and typing a number sets the exact amount. Hold the right mouse button with W A S D to fly. In the timeline, Ctrl+scroll zooms, Shift selects several keys, Alt-drag copies them, and Ctrl+C and Ctrl+V move them to another time or another object. **Ctrl+K** finds any command by name, and Help lists every shortcut.

## On a phone

In Camera view, the buttons under the picture set what one finger does: Orbit, Look, Slide, Zoom or Lean. Swipe the timeline under the fixed playhead and pinch it to zoom. Tap a key or action to select it, then drag to retime it. The toolbar at the bottom changes with the selection. Turn the phone sideways to get the picture and controls side by side.

## Saving

**Save** (Ctrl+S) adds the scene to the Scenes gallery. When the page runs as a claude.ai artifact, saved scenes also sync to your Claude account, so a scene saved on a phone shows up on a computer and the other way round. The unsaved scene you are working on stays on its own device. If two devices change the same scene, both versions are kept.

Opened as a local file, scenes stay in that browser. For a backup, or to move one by hand, use Save file and Open file in the Scene tab.

Syncing needs the artifact's `db` and `user` capabilities. Each scene is one document under `data/users/<id>`, which only that person can read, at most 256 KB each.

## Adding a built-in scene

Add an entry to `SCENES` in `index.html`. It appears in the gallery under "Made for you". `coast` is the worked example: it places objects from pixel positions measured in a photo.
