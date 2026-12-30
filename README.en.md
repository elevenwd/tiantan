# Building the Temple of Heaven · Timber, Stone and Light

[Gujian toolkit](README.md) · <picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/cobuild/logo-dark.svg"><img src="docs/images/cobuild/logo.png" width="32" alt="Project CoBuild"></picture> [**Project CoBuild · Build with your agent**](README.md#build-with-your-agent) · [Explore the hall in 3D](https://kelaocai.github.io/tiantan/explore/?lang=en) · [Open research](research/README.md)

**Build Beijing’s Hall of Prayer for Good Harvests from the ground up with Python and Blender.** This 3D documentary gives you the code, models and all 91 shots so you can reshoot a scene or make your own cut. [简体中文](README.zh-CN.md#film)

[![A 3D view from the north-east, past the water-stained stone terrace and vermilion doors to the three tiers of blue tiles. Open the 6000 × 4000 render.](docs/daylight/images/marble-B.webp)](docs/daylight/full/marble.webp?raw=true)

**[▶ Watch the 11-minute film](https://www.youtube.com/watch?v=YMZwzL-V8iw)** · [Watch in five parts on X](https://x.com/kelaocai/status/2134939030064369868) · [Download the 3D models](#download-the-3d-models)

What holds up those three sweeping tiers of eaves? Look beneath the blue tiles and watch the timber frame take shape.

[![Rafters fan out over the circular frame and boards cover the roof. Click to watch the film.](docs/images/roof.webp)](https://www.youtube.com/watch?v=YMZwzL-V8iw)

[Download the 54-second roof animation](examples/roof.mp4?raw=true) (720p, 7.9 MB, Chinese subtitles, silent) · [Explore the roof structure from shot 52](docs/SHOTS.en.md#11-from-the-notch-to-the-eaves)

## Project CoBuild

[![Project CoBuild · One part each. One temple together. Digital rights technology provided by RightOS Technology.](docs/images/cobuild/cover-en.png)](https://github.com/kelaocai/tiantan/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22help%20wanted%22)

[Pick a component and read how to contribute with your agent](README.md#build-with-your-agent)

## How would you shoot this scene?

<a href="https://kelaocai.github.io/tiantan/daylight/?lang=en&amp;mode=M#rafter"><img src="docs/daylight/images/rafter-M.webp" width="52%" alt="Glazed tiles, drip ends and rafters. Compare the surface finishes."></a>
<a href="docs/daylight/full/angle.webp?raw=true"><img src="docs/daylight/images/angle-B.webp" width="46.2%" alt="Vermilion lattice doors in sunlight. Open the 4824 × 3618 still."></a>

**[Change the light on the blue tiles](https://kelaocai.github.io/tiantan/daylight/?lang=en&mode=M#rafter)**. Drag the divider and follow the gold line under the eaves. Press `M` to see just the new materials, then `B` to add the new lighting. Which would you use for a close-up?

[Compare the wide shots](https://kelaocai.github.io/tiantan/daylight/?lang=en#marble) · [Zoom in on the lattice doors](docs/daylight/full/angle.webp?raw=true) · [Render your first still in Blender](docs/daylight/README.en.md)

**Bring the phoenix in two seconds earlier.** These three clips are ready to edit. Change the last frame of the dragon shot from `108` to `60`, then play the sequence again. How does the rhythm change?

<a href="shots/boards"><img src="examples/stills/boards.jpg" width="32%" alt="Laying the roof boards"></a>
<a href="shots/dragon"><img src="examples/stills/dragon.jpg" width="32%" alt="Close-up of the coiled dragon"></a>
<a href="shots/bird"><img src="examples/stills/bird.jpg" width="32%" alt="The phoenix appears"></a>

[Make your first cut](#make-your-first-cut) · [Browse all 91 shots](docs/SHOTS.en.md) · [Move the camera in Blender](docs/SCENE.en.md#move-the-camera-in-blender)

## Explore in your browser

**No installation needed.** The storyboard and guides are available in English and Chinese. The film and its timed captions are in Chinese.

| Curious about… | Start here |
|---|---|
| How the hall rises from the first column to the roof | [Browse 20 chapters and follow each shot to its files and sources](docs/SHOTS.en.md) |
| What changed over a century | [Compare photographs from 1900 and 2024](https://kelaocai.github.io/tiantan/?lang=en#A02+E119) |
| Whether the dragon always sits above the phoenix | [Compare photographs, SVG drawings and 3D studies across bays](https://kelaocai.github.io/tiantan/motifs/?lang=en) |

Want to come back for another shot? **Star** this repository to save it. Spot a detail we got wrong? [Help us fix it](CONTRIBUTING.en.md) with a shot number and a reference image.

## Download the 3D models

| Download | Size | What you get |
|---|---:|---|
| [Animated Blender scene](https://github.com/kelaocai/tiantan/releases/download/v1.0.0/Tiantan-Blender-v1.0.0.zip) | 400 MB | 91 cameras and 10 minutes of construction animation. Extract and open `Tiantan.blend` in Blender 5.3. |
| [Lightweight GLB](https://github.com/kelaocai/tiantan/releases/download/v1.0.0/Tiantan-Lite-v1.0.0.glb) | 28.6 MB | Static temple complex for viewers supporting `EXT_mesh_gpu_instancing`. |
| [Component kit](https://github.com/kelaocai/tiantan/releases/download/v1.0.0/Tiantan-Components-v1.0.0.zip) | 314 MB | 10 independent Blender files, from one bracket set to the Hall of Prayer. |

[Release notes and checksums](https://github.com/kelaocai/tiantan/releases/tag/v1.0.0) · [License for that release](https://github.com/kelaocai/tiantan/blob/v1.0.0/LICENSE-CONTENT.en.md)

## Try it on your computer

[Download the project ZIP](https://github.com/kelaocai/tiantan/archive/refs/heads/main.zip), unzip it and open a terminal in the folder containing `tt.py`. Use Python 3.10–3.12. On Windows, you can use `py` in place of `python3`.

### Open the offline storyboard

All you need is Python. Run this command, then double-click `renders/index.html`.

```sh
python3 tt.py desk
```

Choose **English** if needed. In **Shots**, search for `dragon whiskers` and select shot 64. Open **Notes** to see how the carving was reconstructed. [Try trimming a clip and exporting notes](docs/EDITING.en.md#use-the-offline-storyboard).

### Make your first cut

Install [FFmpeg](https://ffmpeg.org/download.html) with ffprobe and libx264, then run the command below. It uses three bundled clips, so you can skip Blender.

```sh
python3 tt.py demo
```

Play `renders/workbench.mp4` to see a 10.7-second sequence of the roof boards, dragon and phoenix. The Chinese subtitles are in `renders/workbench.srt`.

Open [edits/workbench.json](edits/workbench.json) in a text editor. Under `dragon`, change `"end": 108` to `"end": 60`, save and rerun `python3 tt.py demo`. Change it back to `108` and rerun the command to restore the original cut.

<details>
<summary>Explore the evidence · 145 atlas notes and 87 motif studies</summary>

## Visual atlas of the Hall of Prayer

**[Explore the motifs](https://kelaocai.github.io/tiantan/motifs/?lang=en)** · [Read on GitHub](docs/atlas/motifs/README.en.md)

Which comes first, the dragons or the phoenixes? Move one bay to the side and the order reverses. Compare photographs, 13 SVG drawings and 30 model studies. Each of the 87 entries explains what can be established and what remains open.

**[Open the interactive atlas](https://kelaocai.github.io/tiantan/?lang=en)** · [Browse on GitHub](docs/atlas/README.en.md) · [Download the offline ZIP](https://kelaocai.github.io/tiantan/tiantan-atlas.zip)

[All 32 pages of Zumbrun’s *Temple of Heaven*](docs/atlas/README.en.md#group-zumbrun) · [Compare the historic and modern ceiling views](https://kelaocai.github.io/tiantan/?lang=en#Z06+I007)

Compare [the hall in 1900 and 2024](https://kelaocai.github.io/tiantan/?lang=en#A02+E119) or zoom in on [the dragon and phoenix spouts](https://kelaocai.github.io/tiantan/?lang=en#F127+F124). Explore 145 bilingual notes by subject, with sources for every entry and 71 credited plates you can view side by side.

</details>

## Go further

[Edit subtitles and shots](docs/EDITING.en.md) · [Move the camera in Blender](docs/SCENE.en.md#move-the-camera-in-blender) · [Review the evidence](docs/EVIDENCE.en.md) · [Contribute](CONTRIBUTING.en.md)

The model code, shot files and scripts cover the **10-minute edition with 20 chapters and 91 shots**. The full film, narration audio, music, font files and original third-party image files are excluded. Atlas previews carry individual credits and terms. Some construction sequences are interpretations of historical evidence.

Krish Nerkar’s [sagrada-familia](https://github.com/krishnerkar/sagrada-familia) inspired the workflow. Noncommercial research, academic activities and personal use are free. For commercial use, including modified versions, contact Wu Kelin at RightOS Technology ([kelaocai@rightos.cn](mailto:kelaocai@rightos.cn)) in advance to negotiate and obtain [written copyright permission](LICENSE). [Credits and usage notes](NOTICE.en.md)
