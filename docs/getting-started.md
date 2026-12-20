# Getting started

What you need, how the camera screen is laid out, and your first capture.

## Requirements

- An iPhone with iOS 18 or newer (tested on an iPhone 14 Pro).
- Optional: a LiDAR sensor, which adds a depth map (a distance for each pixel) to each photo the app keeps and grey hatching over surfaces the reconstruction does not cover yet. The capture works without it.

## Install

!!! note "Coming soon"
    Capture Guide will be available through TestFlight or the App Store. The links will appear here.

iOS asks for up to three permissions:

| Permission | When iOS asks | What for |
|---|---|---|
| **Camera** | as soon as the app opens | the app starts on the camera |
| **Location** | the first time you tap Record | to name a capture after the place and show it on a map; recording starts right away, whatever you answer |
| **Local network** | only when you choose "Mac" under Live splat | to look for a Mac running the planned companion app |

??? note "Details"
    - Camera access off: tapping Record shows "Camera access is off. Allow it in Settings to record." with an "Open Settings" button.
    - With Live splat on "This iPhone" (the default) or "Off", the app never asks for local network access.

## The camera screen

Capture Guide opens on the camera, and nothing is saved until you tap Record. Like the Camera app, the controls stay dark even in Light Mode.

<figure class="callouts" markdown>
![Camera screen before recording: side rail, Live splat chip, Record button, captures and gear](img/getting-started-camera.jpg)

1. [**Side rail**](guidance.md#the-side-rail): one button per guidance layer. White disc means on.
   { data-anchor="rail" data-side="r" }
2. [**Live splat chip**](#live-splat): where the 3D model is built. Tap to change.
   { data-anchor="chip" data-side="r" }
3. [**Your captures**](exporting.md#your-captures): your newest capture. Tap it to see all.
   { data-anchor="captures-tile" data-side="l" }
4. [**Record**](#your-first-capture): starts a capture.
   { data-anchor="record" data-side="l" }
5. [**Settings**](#settings): the gear.
   { data-anchor="gear" data-side="r" }

</figure>

??? note "Details"
    - The chip reads, for example, "Splat: iPhone". The 3D model is made of many splats, tiny blobs of colour.
    - The picture of your newest capture appears after your first capture.

## Your first capture

The phone builds the 3D model itself, so you need no other device.

1. Open Capture Guide and wait while it reads "Preparing splat engine…".
2. Leave the chip on "Splat: iPhone" and tap **Record**.
3. Walk slowly with the camera on the scene and follow the guidance ([Capturing a scene](capturing.md), [Reading the guidance](guidance.md)).
4. Tap **Stop** when you have everything you want. "No more suggestions" means the app has no further spot to show you; you can stop then, or carry on.
5. When the button at the bottom changes from "Saving splat…" to "Done", tap it. [Your captures and exporting](exporting.md) shows what you can do with the capture.

<figure class="callouts" markdown>
![Camera screen while recording: status pill, guidance line, side rail, map button, Stop and gear](img/getting-started-recording.jpg)

1. [**Status pill**](capturing.md#keyframes): tracking state and the number of keyframes.
   { data-anchor="status-pill" data-side="l" }
2. [**Guidance line**](guidance.md#the-guidance-line): what to do next.
   { data-anchor="guidance-line" data-side="r" }
3. [**Side rail**](guidance.md#the-side-rail): guidance layers on and off.
   { data-anchor="rail" data-side="r" }
4. [**Map button**](guidance.md#minimap): shows the map again. Tapping the map hides it.
   { data-anchor="map-button" data-side="l" }
5. [**Stop**](guidance.md#progress-ring): ends the capture. Its ring and number show coverage.
   { data-anchor="stop" data-side="l" }
6. [**Settings**](#settings): some rows are locked while you record.
   { data-anchor="gear" data-side="r" }

</figure>

??? note "Details"
    - While it prepares, the app tunes its engine for your phone; the camera appears once the engine is ready.
    - A white border flashes once each time the app takes a keyframe, a photo it keeps.
    - The pill reads, for example, "Tracking · 0 frames"; the number counts keyframes.
    - The white ring around Stop appears once the phone has a first coverage figure, with the share as a number above it, for example "38 %". It fills as more of the scene is covered, but never reaches full.
    - For the first 20 seconds the guidance line gives a general tip, such as "Walk slowly along the walls, phone at chest height".
    - The capture opens when you tap Stop. After saving, the line above "Done" says what was saved, for example "Saved with splat". "Done" takes you back to the camera.
    - The capture stays on the phone. Open it later from the picture at the bottom left, or find it in the Files app.

## Settings

Open Settings with the gear or the Live splat chip. Rows that change how the camera runs read "Stop to change." during a capture. Some rows explain themselves in a grey second line.

<figure class="callouts" markdown>
![Settings with Live splat, Capture, Photos and Guidance](img/getting-started-settings.jpg)

1. [**Live splat**](#live-splat): where the 3D model is built.
   { data-anchor="live-splat" data-side="r" }
2. [**Use LiDAR**](#requirements): on by default; greyed out without the sensor.
   { data-anchor="use-lidar" data-side="r" }
3. [**Scene**](#other-settings): "Indoor" or "Outdoor".
   { data-anchor="scene" data-side="r" }
4. [**Matcher**](#other-settings): what will reconstruct your photos; sets how much a new keyframe shares with the last.
   { data-anchor="photo-overlap" data-side="r" }
5. [**Guidance sounds**](guidance.md#guidance-sounds-and-taps): a click and a tone for the targets.
   { data-anchor="guidance-sounds" data-side="r" }
6. [**Proximity ticks**](guidance.md#guidance-sounds-and-taps): taps that speed up near the yellow camera.
   { data-anchor="proximity-ticks" data-side="r" }

</figure>

### Live splat

- **This iPhone** (default).
- **Mac**: for the planned Mac companion app, which Capture Guide does not need; pick a Mac found on your network, or type an address. The app looks for Macs only while "Mac" is chosen.
- **Off**: no 3D model and a cooler phone; the guidance still works, without the grey hatching.

??? note "Details"
    - If the phone cannot start its engine, the chip adds "(unavailable)".
    - If no Mac answers within a few seconds, the capture runs without a 3D model and the chip adds "(not found)".

### Other settings

- **Scene**: "Outdoor" is for scenes that reach far away.
- **Matcher** (under Photos): choose the software that will turn your photos into a 3D model. Not sure? Keep the default, "SIFT (60 %)", which suits Capture to COLMAP. More overlap takes more photos ([the entries](#matcher-entries)).
- **Save location in photos** (under Capture, off by default): while you record, the phone notes where each photo was taken. Capture to COLMAP can use this to [place the model on a map](exporting.md#placing-the-model-on-a-map). Switched off, only the place of the whole capture is kept.
- **Coverage colours** (under Guidance): the colours of the quality dots and the map, "Blue-Orange" by default or "Cividis", which runs from dark blue to yellow.

??? note "Details"
    - With Live splat on "This iPhone", "Outdoor" gives the phone's 3D model a sky behind the scene and checks the model in 20 cm blocks instead of 10 cm. The chip then adds "Outdoor" with a sun.
    - Outdoors with "Save location in photos" off, the camera screen shows "Location off: exports can't be placed on a map" before you record.
    - With "Save location in photos" on, your photos and a shared capture contain the path you walked. Switch it off before sharing captures you want to keep private.

#### Matcher entries

SIFT and ALIKED are two methods 3D software uses to find the same spot in different photos. The percentage is how much a new photo shares with the last one.

- "SIFT (60 %)": the default; suits Capture to COLMAP, which uses SIFT.
- "SIFT — more overlap (72 %)": more photos, for hard scenes or other 3D software.
- "ALIKED (35 %)": the fewest photos, for software that matches with ALIKED and LightGlue.
- "Custom": a slider from 25 to 85 %.
