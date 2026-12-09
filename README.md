# CMac Maya Camera Rigs

Camera rigs for layout in Autodesk Maya, built to the size and range of real camera support gear. Reference one in, look through its camera, and move it the way a grip crew would.

By [CMac Hwang](https://cmacvfx.com), layout supervisor.

| CMac Tripod | CMac Dolly | CMac Crane |
|:---:|:---:|:---:|
| [![CMac Tripod demo](images/tripod_demo_poster.jpg)](https://cmacvfx.com/downloads/#tripod) | [![CMac Dolly demo](images/dolly_demo_poster.jpg)](https://cmacvfx.com/downloads/#dolly) | [![CMac Crane demo](images/crane_demo_poster.jpg)](https://cmacvfx.com/downloads/#crane) |
| Cinema tripod, OConnor Cine HD Tall height range | J.L. Fisher Model 10 dolly | Technocrane Supertechno 50 |

Click a picture to watch the demo on [cmacvfx.com/downloads](https://cmacvfx.com/downloads/).

## Download

| Rig | Version | Download |
|---|---|---|
| CMac Tripod | 1.7.7 | [CMac_Tripod_v1.7.7.zip](https://github.com/chrismac734/cmac-maya-camera-rigs/releases/download/tripod-v1.7.7/CMac_Tripod_v1.7.7.zip) |
| CMac Dolly | 1.0.3 | [CMac_Dolly_v1.0.3.zip](https://github.com/chrismac734/cmac-maya-camera-rigs/releases/download/dolly-v1.0.3/CMac_Dolly_v1.0.3.zip) |
| CMac Crane | 1.1.7 | [CMac_Crane_v1.1.7.zip](https://github.com/chrismac734/cmac-maya-camera-rigs/releases/download/crane-v1.1.7/CMac_Crane_v1.1.7.zip) |

Every version is on the [Releases](https://github.com/chrismac734/cmac-maya-camera-rigs/releases) page. Each zip holds the rig (`.ma`), a README with the full guide, and the license.

## What they do

- Real ranges: tripod height, dolly boom, crane column, arm and telescope stop where the real gear stops, and the values show next to each control while you drag.
- Aim Lock, Focus Lock and Ground Lock, each with as many targets as you like. The camera keeps the targets' centre, whichever one moves.
- A panel under the Channel Box for every lock, with tooltips on each button.
- Works with Duplicate Reference and Replace Reference, and several rigs side by side, each with its own colour.
- The rig never shows up in its own camera and never renders in Arnold.

## Quick start

1. File > Create Reference and pick the `.ma` file. Give each rig its own namespace.
2. Look through `<namespace>:tripod_CAM` (or `dolly_CAM`, `crane_CAM`).
3. Select the orange base control (`tripod_base_CTRL`, `dolly_base_CTRL`, `crane_base_CTRL`) and the panel opens.

The rig runs a small Python script stored in the file. If Maya asks whether to run it, choose Allow; without it the rig still moves, but the labels, the panel and the locks stay off.

Tested in Maya 2027. Maya 2022 or later should also work.

## Get notified of new versions

- On GitHub: Watch > Custom > Releases.
- By feed: [releases.atom](https://github.com/chrismac734/cmac-maya-camera-rigs/releases.atom), or [cmacvfx.com/downloads/feed.xml](https://cmacvfx.com/downloads/feed.xml) for everything on the downloads page.

## License

[MIT](LICENSE). Free to use in personal and commercial work.
