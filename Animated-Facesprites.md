# — Animated Facesprites —
Animated Facesprites aren't very complicated to create, however still notable enough to have a Wiki Page on how to set them up

## Creating an Animated Facesprite
Animated Facesprites consist of 2 parts, the **Base Frame** and the **Animation**
the base frame is just the normal part of the Facesprite you call, example being `@niko_speak`

The second half is the **Animation** which is the frames that make up the animation looking like `niko_speak_1` — `niko_speak_2` — `niko_speak_3` and so on.

Overall an animated Facesprite should look like the following

```
niko_speak.png      <-- Base frame you call in game with @niko_speak
niko_speak_1.png    <-- Animation Frames
niko_speak_2.png    <-- Animation Frames
niko_speak_3.png    <-- Animation Frames
niko_speak_4.png    <-- Animation Frames
niko_speak_5.png    <-- Animation Frames
niko_speak_6.png    <-- Animation Frames
```

### Non looping animations
To mark an animation as non-looping it's as simple as adding `_end` to the filename of the last frame.

Example:
```
niko_speak.png           <-- Base frame you call in game with @niko_speak
niko_speak_1.png         <-- Animation Frames
niko_speak_2.png         <-- Animation Frames
niko_speak_3.png         <-- Animation Frames
niko_speak_4.png         <-- Animation Frames
niko_speak_5.png         <-- Animation Frames
niko_speak_6_last.png    <-- Last Frame
```