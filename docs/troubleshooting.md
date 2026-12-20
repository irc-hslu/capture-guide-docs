# Troubleshooting and FAQ

Common problems and what to do about them, plus short answers to the questions people ask first.

The camera screen shows problems as dark banners near the top. The symbol tells you the kind:

| Symbol | Kind |
|---|---|
| orange arrows | tracking is lost |
| yellow tortoise | a hint |
| orange thermometer | the phone is hot |
| yellow crossed-out location arrow | location is off |
| red octagon | an error |

## Tracking is lost ("Walk back to where you were")

A banner appears under the status pill. The phone lost track of where it is, usually after fast movement or in a scene with little to see, such as a blank wall.

- Walk back to where you were and hold the camera on something with detail. If the phone recognises the place, capture carries on in the same segment.
- To carry on from here instead, tap "Start new segment here". Capture continues in a new segment with fresh guidance.
- Or do nothing: the app starts a new segment by itself when the banner's countdown ends.
- A new segment becomes a separate 3D model; it is not joined to the earlier part.

[Capturing a scene](capturing.md#when-tracking-is-lost) explains segments.

??? note "Details"
    - The banner reads "Walk back to where you were" and "Otherwise a new segment starts in N s." with a "Start new segment here" button, or "Tracking restarting. A new segment starts when tracking returns."
    - A second banner may read "Move the phone slowly around to start tracking."
    - The countdown is 15 seconds.

## "Tracking limited" and "Not enough detail"

The status pill reads "Tracking limited", and a yellow pill reads "Not enough detail: aim at textured surfaces or add light". The phone sees too little to track well, for example a blank wall or a dark room.

- Point the camera at something with texture.
- Turn on more light.

??? note "Details"
    - The pill reads, for example, "Tracking limited · 12 frames", with an orange dot instead of a green one.
    - If you move too fast, "Slow down" shows instead of "Not enough detail".
    - Only the main camera shows these messages, not the ultra-wide.

## The result looks warped

Walls bend because the camera positions have probably drifted (slid away from the truth) without the app noticing.

- Keep captures short, with plenty of detail in view (this generally drifts less).

## Keyframes are not being taken

The frame count in the status pill stays where it is while you walk. Frames are too blurry, or you are standing still.

- Walk and turn more slowly. A yellow "Slow down" pill tells you when you are too fast ([Walking pace](capturing.md#walking-pace-and-distance)).
- Add light.
- Check the hand button on the side rail. With manual capture on, the app takes keyframes only when you tap the shutter.

[Capturing a scene](capturing.md#walking-pace-and-distance) has the details.

??? note "Details"
    - The pill reads, for example, "Tracking · 12 frames".
    - A dim room makes blur worse, because the camera exposes longer.

## No guidance appears

- Wait a little. There is nothing to judge right after you tap Record.
- Check the side rail: a layer without a white disc behind its button is off.
- Turn the splat view off. The layers show only while it is off.
- For the grey hatching, turn "Use LiDAR" on and set Live splat to anything but "Off".

[Reading the guidance](guidance.md) describes each layer.

??? note "Details"
    The dots, the map and the ring appear a little after you tap Record. Next-view targets wait for 20 seconds after a segment starts; until then the guidance line shows a starting tip.

## The phone is hot

A banner with an orange thermometer reads "Phone is hot". The dots and targets may lag behind what you have just captured. With Live splat on "This iPhone", the phone trains the 3D model while it also tracks, films and draws the guidance.

- With Live splat on "This iPhone", tap "Pause training" in the banner. The capture goes on; the 3D model waits.
- While the phone is still hot, the banner keeps "Phone is hot", now with a "Resume training" button.
- Once the phone has cooled down, the banner reads "Training paused" until you tap "Resume training".
- Let the phone cool down in the shade, out of its case, before you go on.
- Turn the dots off with the "Quality dots" button on the side rail. This saves drawing work.
- For the next capture, set Live splat to "Off" in Settings ([what that changes](#what-does-live-splat-off-do)).

??? note "Details"
    - In general, an iPhone that gets hot slows itself down to cool off, so the guidance comes later.
    - When the phone gets very hot during a capture, the app saves the list of photos straight away, in case iOS closes it to cool down.
    - Stop also resumes training, so the 3D model can be saved.

## A red banner starts with "Live splat:"

The 3D model has a problem.

- If the banner stays, tap Stop to save your photos. The line above Done may then read "Saved · no splat".

## Record does not start

A red banner explains why.

| Banner | What to do |
|---|---|
| "Phone storage almost full. Free at least 1 GB to record." | delete photos, videos or old captures, then tap Record again |
| "Camera access is off. Allow it in Settings to record." | tap "Open Settings", turn on Camera, come back and tap Record |

## The capture stopped by itself

The capture ends as if you had tapped Stop, and the line above Done starts with "Stopped:".

| Line starts with | Cause | What to do |
|---|---|---|
| "Stopped: phone storage almost full" | less than about 300 MB was left | free up space; the photos taken so far are saved |
| "Stopped: could not save photos (…)" | the phone could not write a photo; the reason follows in brackets | free up space and capture again |
| "Stopped:" and a camera message | the camera cannot be used, for example camera access was turned off | check camera access in Settings |

## The camera stopped

A red banner starts with "Camera stopped:".

- Tap "Restart camera" in the banner.
- No "Restart camera" button means the capture has stopped: see [The capture stopped by itself](#the-capture-stopped-by-itself).

## "Location off: exports can't be placed on a map"

A banner with a yellow crossed-out location arrow shows before you record, with Scene set to "Outdoor". The capture works; only placing the model on a map needs the location.

- To record your path, open Settings with the gear, then under Capture turn on "Save location in photos" ([what it saves](getting-started.md#other-settings)).
- Or ignore the banner.

## I left the app during a capture

Switching apps, locking the phone or a call pauses the capture; the photos taken so far stay saved. [Leaving the app during a capture](capturing.md#leaving-the-app-during-a-capture) explains what happens when you come back.

- Tap Stop before you leave for longer, so the capture is complete.

## "Server and app versions do not match"

It shows in a red banner. You chose "Mac" under Live splat, and the Mac companion speaks a different version from the app. Until you update, the app cannot read the guidance from the Mac. Capture and export keep working.

- Update both the app and the Mac companion so they match.

??? note "Details"
    The message appears when the first guidance update from the Mac arrives in a format the app does not know. With "This iPhone" or "Off" you never see it.

## The export is missing or incomplete

A save fails after Stop, a red banner reports an export error, or photos you expect are missing from the capture's folder. The phone could not write the files; in general, the usual cause is a full phone.

- Free up space on the phone and capture again.
- Look in Files under On My iPhone, then "Capture Guide", not iCloud Drive.
- Tap Stop before you leave the app for longer, so the capture is complete. Wait until the button reads "Done" if you want the `splat.ply` too.
- Photos missing from the photo list are still in the `images` folder. [Your captures and exporting](exporting.md#where-your-captures-are-stored) explains the folder layout.

??? note "Details"
    - After Stop, the line above Done may read "Save failed · waiting for the splat", "Save failed · no splat", "Splat saved · photos failed" or "Splat on the Mac · photos failed".
    - During the capture, a red banner may read "Cannot create export folder segment-N: …", "Export write failed: …" or "Export flush failed: …".
    - If the app ends unexpectedly before you tap Stop, the newest photos can be missing from the photo list (`transforms.json`). Leaving the app normally saves the list first.
    - "Saved · no splat" on its own means the photos are saved but the 3D model could not be written. The capture is still complete for export.

## FAQ

### Which iPhones does it work on?

Capture Guide was tested on an iPhone 14 Pro. It needs iOS 18 or newer and a phone that supports ARKit, Apple's augmented reality framework.

### Do I need a LiDAR sensor?

No, the app captures without it. LiDAR adds a depth map to each keyframe and makes the grey hatching possible.

??? note "Details"
    On a phone without the sensor, "Use LiDAR" in Settings is greyed out.

### Do I need an internet connection or Wi-Fi?

No: with Live splat on "This iPhone" or "Off", the capture runs entirely on the phone. Only the "Mac" option and the place name use a network.

??? note "Details"
    - The "Mac" option looks for the Mac companion on your local network, so iOS asks for that permission when you choose "Mac", and only then. With "Mac" chosen, the keyframes go to that Mac over your network.
    - To name a capture after its place, the app asks Apple's map service for the place name, which sends the capture's coordinates to Apple.
    - Without a connection the capture is named by date and time, and it gets the place name the next time you open it online. Without location access it keeps the date and time.

### Where is my data stored?

On the phone, in the Capture Guide folder of the Files app. The app sends your photos nowhere by itself; what goes over a network is in the [answer above](#do-i-need-an-internet-connection-or-wi-fi).

### What does Live splat "Off" do?

The phone builds no 3D model and stays cooler, but it saves the same photos and still guides you with the dots, the map, the ring and the next-view targets. There is no grey hatching, and you export and train as usual.

??? note "Details"
    The capture's Splat tab says "Live splat was off".

### Is there a Mac app?

A Mac companion app is planned. Capture Guide does not need it.
