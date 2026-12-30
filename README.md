# Gujian · Chinese architecture in Python

[简体中文](README.zh-CN.md) · <picture><source media="(prefers-color-scheme: dark)" srcset="docs/images/cobuild/logo-dark.svg"><img src="docs/images/cobuild/logo.png" width="32" alt="Project CoBuild"></picture> [**Project CoBuild · Pick a task**](#build-with-your-agent) · [**Explore in 3D**](https://kelaocai.github.io/tiantan/explore/?lang=en) · [**Visual atlas**](https://kelaocai.github.io/tiantan/?lang=en) · [Build a pavilion](#build-a-pavilion) · [Open research](research/README.md) · [Toolkit guide](docs/TOOLKIT.en.md) · [Original film project](README.en.md)

**Build the Temple of Heaven, one part at a time.** Start with a column base or a stone step. Model it in Python and check how it fits its neighbors in Blender.

[![Beijing’s Hall of Prayer for Good Harvests. The white model on the left separates into layers and reassembles. The render on the right shows the blue tiles, painted beams and brackets. Open frame 250 in 3D.](docs/images/cobuild/assembly-compare.webp)](https://kelaocai.github.io/tiantan/explore/?lang=en&frame=250)

**[Pick a part to build →](https://github.com/kelaocai/tiantan/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22help%20wanted%22)** · [Starter task · Lingxing Gate stone supports #23](https://github.com/kelaocai/tiantan/issues/23) · [Explore the hall in 3D](https://kelaocai.github.io/tiantan/explore/?lang=en&frame=250)

Check the comments and assignees before you start. If a part is free, comment with its ID and your target date, then [follow the contribution steps](#build-with-your-agent) to submit your model, tests and previews.

### From three roofs to a single bracket set

[See the brackets at frame 105](https://kelaocai.github.io/tiantan/explore/?lang=en&frame=105) · [Look up at the ceiling](https://kelaocai.github.io/tiantan/explore/?lang=en&view=inside) · [Download the original assembly shot · 15 s, 1080p, silent](examples/assembly.mp4?raw=true) · [Watch the 11-minute documentary](https://www.youtube.com/watch?v=YMZwzL-V8iw)

On the left, the wireframe shows how the Hall of Prayer fits together. On the right, a photorealistic render shows the finished hall. Click the image to open the exploded view, orbit under the eaves and select a tile to see its source ID.

**[Build the Hall of Prayer](https://kelaocai.github.io/tiantan/assemble/?lang=en)** · [Watch the 24-second reconstruction](https://kelaocai.github.io/tiantan/assemble/?lang=en&watch=1)

Fit 184 units in 21 stages, from the first terrace to the gilded finial. Pause the film at the brackets and try fitting a set yourself. At the upper terrace, check why the model adds 52 cm before the first column base. Choose **Play offline** for a single HTML file, or [export your own](docs/SCENE.en.md#offline-hall-of-prayer-assembly-game).

## Build with your agent

[![Project CoBuild · One part each. One temple together. Digital rights technology provided by RightOS Technology.](docs/images/cobuild/cover-en.png)](https://github.com/kelaocai/tiantan/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22help%20wanted%22)

Pick one part of the Temple of Heaven. Your coding agent can model it in Python and render previews in Blender on your machine. Review the fit and submit the code and images.

> **Project CoBuild · 众筑计划**
>
> RightOS Technology plans to promote and distribute the work through YouTube and distribution partners, and to license high-resolution images and footage through stock media platforms. If a release featuring your model or render earns revenue, we plan to share that revenue with you and other contributors for as long as the release continues to earn.
>
> We plan to track contributions through Git commits and a list of contributions used in each release, and to credit contributors in published files using C2PA. **Before you claim a task**, consider the time and computing resources you’ll provide. Eligibility, calculation methods, rates and payment schedules are still undecided. Claiming a task or having a PR merged does not guarantee payment. The [project license](LICENSE) remains unchanged.

| Level | Component | Task details |
|---|---|---|
| Beginner | Stone post supports at the Circular Mound’s Lingxing Gate | [L01 · #23](https://github.com/kelaocai/tiantan/issues/23) |
| Beginner | South steps of the Gate of Prayer for Good Harvests | [G01 · #20](https://github.com/kelaocai/tiantan/issues/20) |
| Beginner | Column base and lower shaft at the same gate | [G02 · #21](https://github.com/kelaocai/tiantan/issues/21) |
| Intermediate | Lattice panel for the east end bay of the Gate of Prayer | [G03 · #22](https://github.com/kelaocai/tiantan/issues/22) |
| Advanced | East arch ring beneath Danbi Bridge | [D01 · #24](https://github.com/kelaocai/tiantan/issues/24) |

**[Browse all open tasks](https://github.com/kelaocai/tiantan/issues?q=is%3Aissue%20is%3Aopen%20label%3A%22help%20wanted%22)**. Check the comments and assignees first. If nobody has claimed the task, comment “I’ll take L01 and share a first draft by Friday.” Use your own task ID and date. The first claim counts. You can start right away.

**Copy this into your coding agent** and replace the first line with your issue URL. Each task above includes instructions in English and Chinese.

```text
https://github.com/kelaocai/tiantan/issues/23
Read the English brief in this issue and the contribution guide.
Branch from the specified commit. Build only this component and test its parameters.
Render locally in Blender. Inspect the wireframe, clay and material views and fix any issues.
List sources, assumptions, reproduction steps and failed checks. Draft a PR for my review before publishing.
```

Follow the [contribution guide](CONTRIBUTING.en.md), link the issue in your PR and attach the previews there.

## The Hall of Prayer in photographs

**What changed in 124 years?** Start with the two front views on the left, then look up at the ceiling. Click the gallery to zoom in, compare photographs side by side or trace a plate to its source.

[![Six plates showing the hall in 1900 and 2024, the ceiling in Zumbrun’s album and in 2013, painted eaves and a carved stone dragon spout.](docs/images/atlas-gallery.png)](https://kelaocai.github.io/tiantan/?lang=en)

**[Open the visual atlas ↗](https://kelaocai.github.io/tiantan/?lang=en)** · [Compare the façades](https://kelaocai.github.io/tiantan/?lang=en#A02+E119) · [Compare the ceilings](https://kelaocai.github.io/tiantan/?lang=en#Z06+I007) · [Image credits and terms](NOTICE.en.md#atlas-gallery)

## Build a pavilion

From a checkout of this repository with Python 3.10 or newer, run

```sh
python3 -m gujian init my-pavilion
python3 -m gujian build my-pavilion --animate
```

Open **`my-pavilion/out/index.html`** in a recent browser. It works offline. The same directory contains a GLB with a five-second assembly loop and a JSON file listing **40 components and 61 connections**. Python’s standard library is enough for this step.

Change `"sides": 6` to `"sides": 8` in `building.json` and run the second command again. The post spacing, beams, rails and roof change together. Try `"tiles": "blue"` or `"railings": false` next.

<a href="https://kelaocai.github.io/tiantan/explore/?lang=en&amp;model=bracket&amp;open=65"><img src="docs/images/bracket.jpg" alt="Seven pieces of the film’s bracket set, separated in fitting order" width="49%"></a>
<a href="https://kelaocai.github.io/tiantan/explore/?lang=en&amp;model=pavilion"><img src="docs/images/pavilion.jpg" alt="Generated hexagonal pavilion with green tiles, upturned corners and an open entrance" width="49%"></a>

| Start with | What to try |
|---|---|
| [A **dougong** bracket set](examples/bracket/building.json) | [Select the second projecting arm](https://kelaocai.github.io/tiantan/explore/?lang=en&model=bracket&open=80&part=arm-2). Follow its support or [find the same piece under the eaves](https://kelaocai.github.io/tiantan/explore/?lang=en&model=hall&open=75&view=joint&part=p-730536fc51ee5e-02&focus=1). |
| [A timber bay](examples/bay/building.json) | Change the span between two posts. [Fit two of the film’s bracket sets to a new bay](examples/reuse.py). |
| [A pavilion](examples/pavilion/building.json) | [Lift the roof](https://kelaocai.github.io/tiantan/explore/?lang=en&model=pavilion&open=72). Compare four, six or eight sides in your own project. |
| [The Hall of Prayer](https://kelaocai.github.io/tiantan/explore/?lang=en&view=joint) | Select any of 39,294 addressable parts in a lightweight view of the documentary model. Download the GLB or open the full film project below. |

## Assemble with named joints

A column carries a local `base` and `top`. Attach it to a footing and its position follows the footing. A beam can specify two supports. Gujian checks that both ends line up before adding it.

```python
from gujian import Assembly, Column, Footing, HallBracket, save

frame = Assembly("One column")
frame.add("stone", Footing())
frame.attach("post", Column(height=3.2), "stone")
HallBracket(scale=0.48).install(frame, parent="post")
save(frame, "one-column", animate=True)
```

[Parameters, installation frames and Blender export](docs/TOOLKIT.en.md) · [Python API](gujian) · [Showcase camera and timing](tools/showcase/shot.json)

The pavilion is a design study. Its dimensions and simplified brackets are editable. The seven-piece example comes from the documentary’s close-up. The kit checks geometric alignment and makes no structural safety assessment.

## Review the shot as it renders

At frame **105** the camera is under the eaves. At **190** the three roofs are apart. See both in the first **14 key poses**. The next pass adds 41 frames for a 3 fps preview of the full 15 seconds. Resume to fill in 6, 12 and 24 fps.

[![Offline review of the Hall, with key poses and a timeline of image changes](docs/images/render-review.webp)](docs/RENDERING.en.md)

Try the reviewer on the included film with Pillow, FFmpeg and ffprobe. No Blender render is needed.

```sh
python3 -m gujian inspect examples/assembly.mp4 --showcase -o renders/review
```

Open **`renders/review/index.html`**. Select a frame, step through its neighbours or open its 3D camera. [Render in passes, resume a job and compare against reference frames](docs/RENDERING.en.md)

## Where do the extra 52 cm come from?

In the film model, the upper terrace sits **5.20 m** above ground. The column bases start at **5.72 m**. Three steps rise 52.2 cm, ending 2 mm above that datum. Do the [two level marks on page 057 of *The Temple of Heaven*](https://kelaocai.github.io/tiantan/research/?lang=en&entry=levels-057#QN-001) refer to the same surfaces? A measured section could tell us.

[![Section of the model with the three terraces, the 5.72 m floor datum and an enlarged view of the steps.](docs/images/research-en.jpg)](https://kelaocai.github.io/tiantan/research/?lang=en#QN-001)

[Check the 52 cm rise](https://kelaocai.github.io/tiantan/research/?lang=en&compare=upper.floor#QN-001) · [Inspect the 2 mm gap](https://kelaocai.github.io/tiantan/research/?lang=en&compare=floor.tread#QN-001) · [Overlay the eave plans](https://kelaocai.github.io/tiantan/research/?lang=en&compare=lower#QN-003)

Help check [the height of the steps](https://kelaocai.github.io/tiantan/research/?lang=en#QN-001), [two conflicting totals for the Circular Mound](https://kelaocai.github.io/tiantan/research/?lang=en#QN-002) or [a ceiling photograph dated to around 1945](https://kelaocai.github.io/tiantan/research/?lang=en#QN-006). [Point to a detail in a photograph](https://kelaocai.github.io/tiantan/research/?lang=en&region=F127.7e9a0b5e7efe.1136.720.696.522#QN-005) and share the view. A page or drawing number helps even when the image is restricted.

The [repair table](https://kelaocai.github.io/tiantan/research/?lang=en&entry=steps#QN-001) counts three white stone steps. How high was each one? In the [Qing works register](https://kelaocai.github.io/tiantan/research/?lang=en&entry=lower#QN-004), follow the highlighted columns to compare the three tiers of brackets. [Read the reconstruction records](docs/atlas/QING-REBUILD.en.md).

[All 32 pages of Zumbrun’s *Temple of Heaven*](docs/atlas/README.en.md#group-zumbrun) · [Compare the historic and modern ceiling views](https://kelaocai.github.io/tiantan/?lang=en#Z06+I007)

**[Explore the evidence and contribute](https://kelaocai.github.io/tiantan/research/?lang=en)** · [All six discussions](research/README.md) · [How the model uses historical evidence](docs/EVIDENCE.en.md)

<a id="直接下载三维模型"></a>

## The original Temple of Heaven project

[![Hall of Prayer and marble terrace. Open the full 6000 × 4000 still.](docs/daylight/images/marble-B.webp)](docs/daylight/full/marble.webp?raw=true)

**[Watch on YouTube](https://www.youtube.com/watch?v=YMZwzL-V8iw)** · [Five parts on X](https://x.com/kelaocai/status/2134939030064369868) · [54-second roof sequence](examples/roof.mp4?raw=true) · [91 shots with sources](docs/SHOTS.en.md)

The original **`tt.py`** workbench, its 20 chapters and the 10-minute editable cut remain independent. The published film is the 11-minute edition. [Open the film guide](README.en.md) or [read it in Chinese](README.zh-CN.md#film).

[Blender scene · 400 MB](https://github.com/kelaocai/tiantan/releases/download/v1.0.0/Tiantan-Blender-v1.0.0.zip) · [Temple complex GLB · 28.6 MB](https://github.com/kelaocai/tiantan/releases/download/v1.0.0/Tiantan-Lite-v1.0.0.glb) · [Ten Blender components · 314 MB](https://github.com/kelaocai/tiantan/releases/download/v1.0.0/Tiantan-Components-v1.0.0.zip) · [Checksums](https://github.com/kelaocai/tiantan/releases/tag/v1.0.0)

<a id="如果这一镜由你来拍"></a>

### Look closer

<a href="https://kelaocai.github.io/tiantan/daylight/?lang=en&amp;mode=M#rafter"><img src="docs/daylight/images/rafter-M.webp" width="52%" alt="Compare glazed tiles, drip ends and rafters under the same light"></a>
<a href="docs/daylight/full/angle.webp?raw=true"><img src="docs/daylight/images/angle-B.webp" width="46.2%" alt="Vermilion lattice doors, full-size still"></a>

[Compare materials and sunlight](https://kelaocai.github.io/tiantan/daylight/?lang=en#marble) · [1900 and 2024 side by side](https://kelaocai.github.io/tiantan/?lang=en#A02+E119) · [Dragon and phoenix motifs](https://kelaocai.github.io/tiantan/motifs/?lang=en) · [中文全景](https://kelaocai.github.io/tiantan/daylight/?lang=zh#marble) · <a href="https://kelaocai.github.io/tiantan/daylight/?lang=zh&amp;mode=M#rafter">中文檐下对照</a>

<a id="一键开箱"></a>
<a id="在电脑上试一试"></a>
<a id="打开离线分镜台"></a>
<a id="剪一段自己的样片"></a>

### Try the film tools

```sh
python3 tt.py check
python3 tt.py desk
python3 tt.py demo
```

Open `renders/index.html` to explore the bilingual storyboard. The last command uses FFmpeg, ffprobe and libx264 to edit three bundled clips into `renders/workbench.mp4`. [Change the cut](README.en.md#make-your-first-cut) · [Move a camera](docs/SCENE.en.md#move-the-camera-in-blender)

<a id="祈年殿图像考据"></a>
<a id="继续创作"></a>

## Contribute

Try changing a component, or point out a detail that needs better evidence. Include the project parameters, a part ID or shot number, and a reference image where relevant. [Contributing](CONTRIBUTING.en.md) · [Checks](docs/TESTS.en.md) · [Historical evidence](docs/EVIDENCE.en.md)

Noncommercial research, academic activities and personal use are free. For commercial use, including modified versions, contact Wu Kelin at RightOS Technology ([kelaocai@rightos.cn](mailto:kelaocai@rightos.cn)) in advance to negotiate and obtain [written copyright permission](LICENSE). Third-party material has separate terms. [Credits and usage notes](NOTICE.en.md)
