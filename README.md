# Tlender

**English** · [Português](README.pt.md) · [Español](README.es.md)

**Tlender is a 3D app for modeling, animating and rendering characters and scenes**, written from scratch in C and
Vulkan to be fast. It uses the same shortcuts, menus and concepts as Blender, so Blender users feel at home, and it
opens and saves `.blend` files.

**Current version: 0.63** (2026-12-21) · Windows 10/11 64-bit · English, Português, Español ·
[Tlender Mobile for Android (0.38)](https://github.com/NathanLourencoPeixoto/tlender-mobile-releases)

## What you are downloading

The [latest release](https://github.com/NathanLourencoPeixoto/tlender-releases/releases/latest) has three files:

| File | What it is |
|---|---|
| `Tlender-<version>-win64.zip` | **The program.** Extract the folder anywhere and open `tlender.exe` (nothing to install). |
| `Tlender-<version>-win64.zip.sha256` | The checksum to confirm the download arrived intact. |
| `Tlender-<version>-win64.zip.sig` | The signature Tlender's updater checks before installing a new version. |

The zip contains `tlender.exe`, the update installer (`tlender_updater.exe`), the denoiser (Intel OIDN), NVIDIA DLSS,
the Visual C++ runtime and a `LEIA-ME.txt` (readme). Nothing is installed on the system; preferences are kept in
`%APPDATA%\Tlender`. The interface language is set in *Edit > Preferences > Interface > Translation*.

**Requirements**: a graphics card with Vulkan 1.2. Rendering on the GPU needs hardware ray tracing (NVIDIA RTX, AMD RX
6000 or newer, Intel Arc); without it, rendering uses the CPU.

**Windows warning**: the executable does not have a code-signing certificate yet, so SmartScreen or your antivirus may
warn you the first time. Click *More info → Run anyway*. Every package is signed by the author (the `.sig` file), and
the updater only installs versions that carry that signature.

## Updates

Tlender checks for a new version when it opens and downloads **only the files that changed**. The new version is
installed when you close the program. Tick *Use Tlender Beta Version* in the Preferences to join the **Beta channel**
and get test versions first (they end in `_b`). Everything that changed in each version is in the
[releases](https://github.com/NathanLourencoPeixoto/tlender-releases/releases) and in the program itself (*Help >
Release Notes*).


### What's new in 0.63
- **Animation** — Temporary parenting can follow an animated hand or bone in another rig over a chosen frame range. You can bake the motion back into the control, and the animation outside the range is preserved. The temporary pivot can be moved independently of the scene cursor.
- **Posing and curves** — More predictable selection of overlapping rig controls, fractional-frame Bézier handle edits, a pinned control in the Graph Editor, and feedback on where keys are saved.
- **Auto Pose and motion capture** — More stable pose dragging, smoother foot contacts and roll, and automatic selection of the matching facial capture when retargeting.
- **Fast Final Render** — A Render X preset with up to 64 adaptive samples, indirect-light caching and the Precise denoiser. Blocking GPU renders can start with a compatible kernel already on disk, and progressive previews transfer less GPU data.

### What's new in 0.62
Render kernels ready on disk: a fixed set of 58 precompiled kernels (`--precompile-kernels` and a Ready kernels panel in Preferences) so you can open a scene and render, or switch engine, without waiting for compilation. Export to Unreal can now bake chosen materials into PBR textures (BaseColor, ORM, Normal, Emissive, Opacity, Specular) from a list in the export window, with a see-through glass cornea, a progress screen with Cancel, `--bake-materials` on the command line and `M_Tlender_Baked_*` masters in the Unreal script. Limits: iris refraction and parallax cannot be baked.

### What's new in 0.61
Rendering that no longer fails for lack of memory: the scene is estimated against the graphics card first and, if it does not fit, the render continues on the CPU with the same image. The acceleration structure is compacted (-69% on the BLAS in a 360k-triangle test, identical image), a new **Hybrid** device renders on GPU and CPU together (the CPU is dropped when it helps too little), and the rendered viewport steps down and back up by itself when memory runs short.

### What's new in 0.60
Unreal export closer to Tlender: the World color and exposure travel in the package (SkyLight and camera exposure), animated material values and visibility become Level Sequence tracks, fur gets a per-region color map, and the eye no longer blows out with auto exposure. Fur and global illumination are still not identical.

### What's new in 0.59
**Export to Unreal Engine** (*File > Export > Export to Unreal*): deform-only skeleton with animations and shape keys, baked materials, fur as Groom, a cinematic package with cameras and lights and a script that builds the Level Sequence, Game mode (root motion, sockets, collision, LODs), a scale from 0.01 to 100, animation-only export and the **Tlender Importer** plugin for Unreal 5.8. Rendering large scenes also uses much less system memory. Fur does not look identical to Tlender yet.

### What's new in 0.58 and Mobile 0.37
Large scenes: renders no longer come out black when textures exceed what the graphics card can read, the 256-image limit is gone, less video and system memory, and command-line real time compiles much faster. Textures that do not fit are reduced for rendering only, with a warning. Fur and hair are still turned into triangles.

### What's new in 0.57 and Mobile 0.36
Crowd skinning on the graphics card, fluorescence, caustics, path guiding and spectral on the GPU, rod ropes with self-collision and wind, OCIO per node, and two fixes (the floating Reference Compare window and the Import/Export menus). Version 0.56 came between: more of the studio pipeline limits. Not yet checked: GPU crowd skinning on screen, .ma/.mb/.c4d files in real Maya/Cinema 4D, and the Mobile APK on a phone. Full notes in the app.

### What's new in 0.55 and Mobile 0.34
Studio pipeline (shot publishing, render queue, review, EDL, USD layers, MaterialX), Reference Compare editor, Import/Export special with Maya and Cinema 4D, caustics, path guiding, spectral and Ptex rendering, new simulations (sparse fire and liquid, rods, soft body, destruction) and face and rig libraries. Not yet checked: .ma/.mb/.c4d files in real Maya/Cinema 4D, and the Mobile APK on a phone. Full notes in the app.

### What's new in 0.52 and Mobile 0.32
Gathers everything that went through betas 0.49_b to 0.52_b and what came after.
- **Fast rigs again**: imported meshes with empty custom normals were rebuilt on the processor at every pose; they
  deform on the graphics card again (on a character with 161 meshes, about 130 ms down to 9 ms per pose, not counting
  the screen drawing).
- **Grease Pencil**: draw and animate in 2D in the scene, with layers, onion skin, keyframes, fill bucket, shapes,
  stroke Edit Mode, interpolation and the drawing in the render (F12). A **2D Animation** tab and **2D Animation** on
  the splash screen; on the phone, the tools are in the touch bar.
- **Video**: color balance, curves and `.cube` LUT per strip, waveform, vectorscope and histogram, retiming, slip,
  ripple, roll, disk proxy and scene strip.
- **Sculpting**: vector displacement (VDM), Insert Mesh and the Tube brush; on huge meshes Tlender estimates the memory
  and **refuses with a warning** instead of freezing, and entering sculpt mode is faster (10 million scanned
  triangles: 6.3 s down to 2.2 s).
- **More modifiers**: Smooth, Cast, Laplacian Smooth, Warp, Wireframe, Build, UV Project, UV Warp, Vertex Weight (Edit,
  Mix, Proximity), Normal Edit and Data Transfer, measured against Blender 5.3.
- **Weights and animation**: a paintable mask on weight layers, per-pose correctives with position and scale (and
  mirroring), and physics animatable with keyframes.
- **Materials**: skin (subsurface) in Real-time and in the Preview, MikkTSpace tangents, rough glass without energy loss
  (brighter, as in Cycles), Microfiber sheen, thin film on metal, Thin Wall and Shader to RGB.
- **Texturing**: editable decals and path strokes, several layers selected, curves and gradients, clone and occlusion
  in 2D, curvature by rays, save as material, and procedurals and baking on the GPU.
- **File exchange**: normals, vertex colors, second UV and several actions in FBX and glTF, generated textures exported
  as images, UDIM in OBJ, glTF and FBX, PLY with colors and PSD.
- **For beginners**: a First steps tutorial, example projects, a summary before an animation render and guided
  rotoscoping (Clip tab, pins in ~0.1 s, 16-bit PNG export without freezing the screen).
- **Scripts, extensions and AI** (PC): Python extensions (installed turned off; a turned-on extension is not sandboxed
  and has the same access to the computer as you do), `--python`, modeling by script and MCP, and an AI that models,
  rigs, animates and renders to check its own work. Shader node groups (no visual editor yet) and the Pointiness output.
- **Fixes**: the crash when rebuilding the Rendered view, safe undo with a memory limit, video editor alpha, Elastic,
  Explode, Ctrl+J with shape keys, and the package without the symbols file (.pdb) or folder paths from the computer
  that built it.
- **Heads up**: files saved in this version (format 108) don't open in earlier versions; old files open.
- No effect on the render yet: the AO, Bevel and Wireframe nodes.

### What's new in 0.48 and Mobile 0.29

- **Smart cutout with pins, no green screen**: circles on what stays and what goes; SAM 2.1 makes the mask and follows
  the object, and ViTMatte refines edges and hair (hair error from 14.9 to 2.5 in a test). Saved as 16-bit PNG or EXR.
- **The cutout in the 3D scene**: it becomes a physical plane in front of the tracked camera, lit and shadowed by the 3D,
  and areas pinned to the scene (like the floor) stay visible too.
- **PBR maps from the cutout**: Albedo, Normal, Roughness and Metal plus a ready material (MoGe-2 and Marigold on the PC).
- **Tracking like RealScan's**: rolling shutter and full lens in the solve, about 100× faster (4K hallway from 81 min to
  50 s), dense mode, per-frame error graph and a tripod warning.
- **ARCore takes** in Tlender Mobile, sent to the PC over Wi-Fi with camera, floor, mesh and light.

### What's new in 0.47

- **Open source**: Tlender's source code is now public at [tlender-source](https://github.com/Nathan3DAnimator/tlender-source), under the GPL-3.0-or-later
  (the same family as Blender's). The DLSS SDK is downloaded from NVIDIA by a script at build time.
- **Episode editor** starts with no folder picked (it used to point at a folder that only existed on the author's computer).

### What's new in 0.46 and Mobile 0.28

- **Limits that stop G, R, S and the gizmo**: with *Affect Transform* (on by default) the value of a bone or object with
  a Limit stops at the limit, and moving back answers at once (it used to go past and you had to drag it all back).
- **Clearly visible selected bones**: thicker wires (control shapes too) and a lighter color on the selected one.
- **Physics chains that don't jump when colliding**: a Heavy Chain wire lying on the body no longer bounces or whirls;
  on a test character the links turning more than 60° in a frame went from 420 to 0, at the same cost.
- **Fur that follows the hands** on meshes with a Subdivision before the Armature.
- **Export to Rivora Engine**: parts parented to bones come out attached to them.

### What's new in 0.45 and Mobile 0.27

- **Temporal denoise in animation renders** (Render > Temporal Denoise in Animations, on by default): each Ctrl+F12 frame
  continues the denoise of the one before, carried by the motion, so the noise left no longer blinks. In all three
  engines; the blinking dropped to less than half, without trails on what moves.
- **On/off drivers matching Blender**: bones that light up eyes, show props or switch IK/FK at their limit now change as in
  Blender (checked on NovaBandit's FNAF 2 rigs).
- **Fur with the material's color in the viewport**: in Material Preview and Solid > Texture, the material's texture on
  each strand.
- **A sharp Real-Time view without DLSS**: when still, the view goes back to full resolution.
- **Bones with Visible and Selectable**, in the bone panel and in the Outliner (eye and arrow).

### What's new in 0.44 and Mobile 0.26

- **G and R on bones with Child Of** no longer make the bone jump away from the mouse (the head of a rig with a space switch).
- **Bone simulation chains settle**: many short bones with Dynamic Chain and Heavy Chain (wires, cables) no longer spin
  nonstop; they fall, come to rest and whip when swinging.
- **Driver editor**: the Add Variable menu no longer closes the program.

### What's new in 0.43 and Mobile 0.25

- **Virtual camera from the phone**: with Tlender Mobile, turning and walking with the phone moves the camera filming
  the PC's scene (following the Ctrl+B cuts), with the camera's image on the phone's screen and keys recorded while playing.
- **Real-Time renders at the best quality**: F12 and Ctrl+F12 always use the whole mesh, the whole images and every frame,
  with no time limit; characters' meshes no longer flicker in animations.
- **Playblast through the Real-Time engine**: with the view in Rendered, the Playblast records the Real-Time image, with
  lights, shadows and motion blur.
- **Heavy characters play at more than 300 frames per second instead of 36**, without hitches (normals on every core,
  unused movies left out of playback).
- **Sync to Audio at the scene's pace** even when the program is slow, and the **camera view** no longer switches cameras
  when objects are added or moved (Ctrl+Numpad 0 picks the scene camera).

### What's new in 0.42 and Mobile 0.24

- **Files inside the .tlend**: *File > External Data > Pack Resources* keeps textures, sounds, videos, volumes and fonts
  inside the file, which opens on another computer without the folders; unpack with Blender's options.
- **Relative paths (`//`)**: whatever is inside the project folder is saved as `//folder/file`, so the whole folder can be
  moved or sent.
- **Smart search for missing files**: when a scene's textures, sounds or videos are not on the computer, Tlender looks for
  them by itself: by content (even renamed), by the project's folders, by name, by another extension and by similar names,
  and replaces them all with one click.
- **"Saved" notice** after Ctrl+S and **Blender 2.79 files** (layers, groups and Blender Internal materials).

### What's new in 0.41 and Mobile 0.23

- **Characters full of modifiers play back much faster**: with Mirror, Armature, Delta Mush, Subdivision, Solidify and
  Displace over the skeleton, an animation frame went from 134 ms to 9 ms (from 7 to over 100 frames per second); the
  deformers only move the vertices instead of copying the whole mesh, and the result is the same.
- **Scenes with thousands of separate objects**: 10,000 objects play at 37 frames per second (4 before); the viewport no
  longer draws what is outside the frame and the Outliner went from 60 ms to under 1 ms a frame.

### What's new in 0.40 and Mobile 0.22

- **Third-party rigs that match Blender**: 14 of NovaBandit's 15 FNAF 2 animatronics now move exactly as in Blender
  (4 before): parts on the pistons, wires, eyes driven through a curve, two IKs on one arm; Bezier handles follow the
  current Blender rule on every animation curve.
- **Wires that drag during playback**: on rigs with wire "physics" the wire trails behind the hand while playing, and
  settles when stopped.
- **The Retarget recognizes many more characters**: Valorant agents, FNAF 1 and FNAF 2 humans, Mario, Woody, Kissy Missy,
  Huggy, BoxyBoo and more (56 of 254 rigs surveyed got better); five rigs that closed the program on opening now open.

### What's new in 0.39 and Mobile 0.21

- **Fast heavy scenes**: a character full of modifiers with a mocap baked frame by frame played at 8 frames per second and
  now plays at 33; saving a scene of 1 million keys went from 3.3 s to 0.45 s and autosave waits for you to stop moving;
  undo no longer copies every key on each step.
- **G and R through the camera and X/Y in the Graph Editor**, like Blender: G moves and R rolls the camera while looking
  through it; G X / G Y and S X / S Y in the Graph Editor.
- **Cleaner mocap**: feet that don't slide in the Retarget (from 30–50 cm to about 2 cm a step), correct fingers on rigs
  whose joints copy a control, and a pelvis without flicks (PC).

### What's new in 0.38 and Mobile 0.20

- **Face on characters with parts**: a character with only a jaw, eyes and eyelids as bones (no lips or shape keys) gets
  the mocap face on what it has: the mouth through the jaw, the eyes looking left, right, up and down, the eyelids
  blinking. Expression shape keys with eyes on bones too.
- **Rig limits in the Retarget**: the character's Limit Rotation and Limit Location kept in the Retarget, the bake and the
  face; the bones below make up for what the one above could not do.
- **Body only, Face only, Body and face** (PC): in the Mocap tab, record the body with one camera and the face up close
  with another; the Face only video gives its face to the group's body, synced by sound.

### What's new in 0.37 and Mobile 0.19

- **Retarget on every auto-rig**: Auto-Rig Pro, Rigify (new, legacy and FBX), Mixamo, MetaHuman, the Unreal Mannequin, Character Creator / iClone / AccuRIG, Daz Genesis 8 and 9, VRoid / VRM, Maya's HumanIK and Unity's Humanoid names, and studio rigs of their own (accessories never become a
  limb). Hands and feet in **IK or FK**, each limb its own way; a rig with only IK goes through the IK; **Configure Rig**
  for an own rig, saved in the profile.
- **Modular face**: own expressions (a non-human face), many to many, Portuguese shape keys and the face through a
  slider panel beside the head.
- **Bone physics** on the mesh while playing (before only after the bake), a bone with physics animatable in Pose Mode
  and the bake into the timeline's action.
- Videos out of sight are not decoded while playing (no lag); the mocap's video in the Image Editor.

### Fix of 0.36 and Mobile 0.18

- 0.35 closed on start when the saved interface had a Retarget editor. **If your 0.35 closes on start**, download
  `Tlender-0.36-win64.zip` from the [release](https://github.com/NathanLourencoPeixoto/tlender-releases/releases/latest) and extract it over the Tlender folder. From 0.36 on, a start
  that closes makes the next one open with the factory tabs and check for an update at once.

### What's new in 0.35 and Mobile 0.17

- **The saved interface, as in Blender** (PC and Mobile): changing tabs and areas no longer saves by itself; Save
  Preferences keeps the interface, and it comes back when Tlender opens and on File > New.
- **The Mocap tab follows the file**: File > New leaves the tab empty, each .tlend has its own video list and each video
  has a trash button to take it off the list (plus "Clear the List").
- **Clear Map in the Retarget** (PC and Mobile): takes the bone off every role of a side (Ctrl+Z undoes it), and Clear
  All on the face; and the character's IK off by default (the limbs go in FK; "Use the Rig's IK" turns it on).

### What's new in 0.34 and Mobile 0.16

- **Mocap rebuilt on RGB MoCap**, inside Tlender (using the runtimes and models of your RGB MoCap installation): ExMR,
  FlowHMR or GVHMR, **several videos** (new person or another angle, synced by themselves), turning the video, finding
  people, a bar with the time left, editable contact correction, face, FBX/BVH export, a **3D figure** and **root
  motion** (travelling or in place). On a webcam + phone take, the body's world error fell from 13.5 cm (RGB MoCap) to
  9 cm with the webcam and 7.1 cm with both angles. PC with NVIDIA.
- **Retarget to any character** (PC and Mobile), now an editor: body-part silhouettes, a preview equal to the bake,
  "In place", per-bone offsets, the **face** on shape keys or bones/controls (each expression linked to a target) and
  **profiles** saved per rig. The math is RGB MoCap's: 1.4 cm from its result (13 cm before), and real rigs work
  (Auto-Rig Pro, game rigs, IK legs with a pole, stretching rigs).
- **Import RGB MoCap's FBX**, with the ARKit/Live Link face.

### What's new in 0.31

- **Mocap on your own characters**: Apply prepares any human rig by itself (Auto-Rig Pro included), the character holds
  steady (no shaking, no wandering), Auto-Rig Pro faces go through their controls, the tongue is detected, and the
  polish gets its own layer over an editable mocap layer with fewer keys.
- **No more body spins** with one camera, and the arms no longer pop between frames; a leg that shows in the middle of
  the picture is followed.
- **Tracking 3 times faster** (a 35-second video: ~90 s -> ~30 s); 4K videos read more than twice as fast.
- **Check with Claude** (optional, your Claude API key): key frames checked for which way the actor faces and what
  the frame shows.
- **Webcam + phone**: portrait phone videos come in upright, two cameras without sound sync by movement, and the
  calibration works even when one camera does not show the feet.
- **Feet on the floor without hops**: the mocap cleanup uses RGBMocap's contact ideas, each measured first: the hips'
  height follows a smooth curve that keeps still feet down (hips wandering 4.4 m while standing -> 2.8 m), locked feet
  ease in and out without a jolt, and real jumps stay jumps.
- **Legs out of the frame no longer pull**: with one camera, the 3D guess of a bone only counts when the network really
  sees it.
- **Body by FlowHMR (external, PC with NVIDIA)**: the Track step can use FlowHMR, a whole-body temporal model that
  shakes much less than frame-by-frame networks, run in your own Python environment (`tools/flowhmr_setup.ps1`).

### Also new since 0.29 (first in beta 0.30_b)

- **Mocap with real videos**: what the video doesn't show (the legs on a webcam, an arm leaving the frame) stays still
  instead of thrashing: T-pose if it never shows, the last pose seen for up to 2 s, and a smooth way back. Upper-body
  videos now track both the body and the face.
- **3D face preview** in the Track step: a head with the 52 ARKit expressions driven by the tracking, and the face mesh
  (eyes, irises, lips, outline) drawn over the video.

### What's new in 0.29

- **Video mocap**: the Mocap tab goes from video to animation in 6 steps (Sources, Sync, Calibrate, Track, Clean,
  Apply). Body, hands and face, together or on their own, from videos, the webcam, the phone (it becomes a camera over
  Wi-Fi with a QR code) or several cameras and a drone at once, synced and calibrated automatically.
- **Onto any character**: the ready skeleton "Mocap Tlender" or your character's rig (Mixamo, Unreal, CC, auto-rig,
  Rigify); the face onto shape keys, real bones, mixed rigs or rigs with controls.
- **Export to the Rivora Engine (.tlend)** with the evaluated meshes and the nodes baked into images.
- Box select like Blender's (any visible part of the object), textures that update by themselves when the file changes
  and faster startup (~7 s -> 2.4 s).

### What's new in 0.28

- **No more waiting for GPU kernels**: F12 and the Rendered view show the image almost at once (34.8 s -> 0.6 s in the
  test scene) while the full kernel finishes in the background, and switch to it with no black screen.
- **Kernels kept one by one**: the second launch has everything ready in 0.3 s; after an update only what changed
  recompiles; a real progress bar that says what is left.
- **Realtime compiles faster** (only the node groups the scene uses: 128 s -> 56 s).
- The portals between scenes were removed; several scenes, View Layers and scene-in-scene stay.

## Screenshots

![The Rendered view with Ray Tracing: brick, glass, chrome and lava materials](img/rendered-view.jpg)

![Edit Mode with the modeling tools in columns](img/modeling-columns.jpg)

## Faster than Blender

Measured on the same machine, with the same file in both programs (Blender 5.1):

![How many times faster Tlender is than Blender](img/speed-vs-blender-en.svg)

![Render time: Tlender vs Cycles](img/render-vs-cycles-en.svg)

## Faithful to Blender

The goal is the same result Blender gives, from the same file:

| What was compared | Result |
|---|---|
| Lights (sun, spot and area) against Cycles | sun and spot identical; area light within 0.1% |
| Exported glTF files opened in 6 Blender versions (4.0 to 5.3) | 66 of 66 correct |
| Exported FBX files opened in the same 6 versions | 54 of 54 correct (skinned vertices within 0.000005) |
| Drivers of a production rig imported from `.blend` | 370 of 370 identical |
| `.blend` | opens Blender 2.7x to 5.3 files and saves for 4.0, 4.2, 4.5, 5.0, 5.1 or 5.3 |

## What Tlender has that Blender doesn't

- **Three renderers**: *Ray Tracing* (a path tracer like Cycles), *Render X* (faster with indirect light) and
  *Realtime*, with **DLSS** and Ray Reconstruction in all three.
- **Drag posing on any rig**: recognizes Auto-Rig Pro, Rigify, AdvancedSkeleton, Mixamo, MetaHuman, VRoid, Character
  Creator, Daz and more, and poses through the rig's own controls.
- **Animator tools**: Block/Spline/Polish stages, temporary spaces, world lock, per-frame 2D drawing, ghosts, arcs,
  spacing chart and physics help (center of mass and trajectory).
- **Portuguese lip sync**, pin-based cutout without a green screen (SAM 2.1 + ViTMatte) with PBR maps and a physical camera plane, crowds and live motion capture.
- **Physics**: voxel liquids and gases, fire that lights the scene, cloth, ropes and chains, rigid bodies, destruction,
  rain that wets and drips, hair with physics.
- **Texture Graph** live in materials, in 16 bits, animatable and computed on the GPU.
- **Maya mode**: shortcuts, icons, Hotbox and Attribute Editor for people coming from Maya.
- **Temporal denoise in animations**, path tracer too: the noise left doesn't blink from frame to frame.
- **Finds missing files by their content**: the renamed texture or the project folder moved to another drive.
- **Exports to Rivora Engine**, the game engine by the same author.
- **An AI that works in the scene (MCP)**: it models, rigs, animates, edits materials and renders through the camera to
  check its own work; it only acts when you connect it (Preferences > AI).
- **Tlender Mobile**: the same program on Android phones and tablets, with an interface for touch and pen.

## Reporting a problem

In the program: *Help > Report a Bug* (or the bug icon in the status bar) or *Send a Suggestion*. The text, images and
crash report are sent directly, no GitHub account needed.
