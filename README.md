# Blockout studio

A simple 3D blockout tool that runs in the browser. Build a rough scene, animate people and cameras, then export an MP4 to use as a video-to-video reference in Seedance, along with a matching prompt.

Open `index.html` in Chrome, Edge or Safari. There is nothing to install, but it needs an internet connection to load three.js and mp4-muxer.

## Workflow

1. **Scene tab**: start from a template (street, dialogue, chase, drive-by) or an empty scene.
2. **+**: add people, cars, walls and props. Drag them into place.
3. **Draw path**: select a person and click spots on the ground. They walk or run there on their own.
4. **Camera**: look through the shot camera, drag to frame it, then pick a move such as push in, circle or slide.
5. **New shot**: cut to a new camera at the playhead.
6. **Export**: make the MP4, say who each coloured stand-in becomes, and copy the prompt.

## Export format

H.264 MP4, 24 fps, no sound, 2 to 30 seconds, up to 1080p. That fits the published Seedance 2.5 reference-video limits on [fal.ai](https://fal.ai/models/bytedance/seedance-2.5/reference-to-video/llms.txt): MP4 or MOV, 1.8 to 30.2 s, 24 to 60 fps, at most 200 MB. Other apps may set their own limits.

Scenes are kept in the browser between visits. Use Save and Open to keep or move them as files.
