<div align="center">

# Metal Vibe Tracer

**A spectral GPU path tracer for macOS, built with Swift and Metal.**<br>
Real-time ReSTIR, OpenPBR materials, OpenUSD import, and denoised exports.

![macOS 26+](https://img.shields.io/badge/macOS-26%2B-000000?logo=apple&logoColor=white) ![Swift 6](https://img.shields.io/badge/Swift-6-F05138?logo=swift&logoColor=white) ![Metal](https://img.shields.io/badge/Metal-ray%20tracing-8A8A8A) ![License: MIT](https://img.shields.io/badge/license-MIT-blue) [![Latest release](https://img.shields.io/github/v/release/gabinfor/metal-vibe-tracer)](https://github.com/gabinfor/metal-vibe-tracer/releases/latest) ![Status: paused](https://img.shields.io/badge/status-paused%20%28archived%29-lightgrey)

</div>

> [!IMPORTANT]
> **This project is paused, not abandoned (archived on 2026-12-03).** Development is on hold while the author focuses on other projects, and it is meant to resume. Until then there is no active development, no new releases, and issues and pull requests are not reviewed. The latest release is [0.4.0](https://github.com/gabinfor/metal-vibe-tracer/releases/tag/v0.4.0); `main` also holds the changes listed under *Unreleased* in [CHANGELOG.md](CHANGELOG.md), which are not released yet. The code, documentation and measurements are kept as they were when the project was paused, and the MIT license applies.

![Architectural Pavilion lit by an HDRI environment: mirror, copper and glass spheres and a gold cylinder](docs/images/pavilion-hdri.jpg)

<p align="center"><sub>The built-in Pavilion scene lit by an HDRI environment, with spectral transport and a thin-lens camera. 1024 spp, denoised with Open Image Denoise.</sub></p>

## Highlights

- 🔬 **Recent research, implemented and cited.** ReSTIR DI, GI and PT, plus 2025–2026 papers on spatial reuse, reservoir splatting and control variates. [REFERENCES.md](REFERENCES.md) maps every method to the code that implements it.
- 🌈 **Spectral light transport.** Four wavelengths per path, CIE illuminants, dispersion and thin-film interference, through every ReSTIR mode.
- 📏 **Defaults chosen by measurement.** A new method becomes the default only where it wins at equal render time. The figures are in [tests/PERFORMANCE.md](tests/PERFORMANCE.md).
- 🧪 **Tested on the GPU.** The verification suite runs the production shaders and render path on Metal (216 checks passed for 0.4.0, Apple M4).
- 🎬 **Production formats.** OpenPBR surfaces, MaterialX graphs, OpenUSD, glTF 2.0 and Mitsuba scenes, OBJ/MTL, and OpenEXR export.
- 🏛️ **Production-scale scenes.** San Miguel (10 M triangles, 287 materials) and the Amazon Lumberyard Bistro import and render, with alpha cutouts, glass and anisotropic texture filtering.
- ✅ **Validated against Mitsuba 3.** Built-in scenes agree within 0.1% of mean radiance, and Bitterli's ten scenes, imported natively, have mean radiance ratios to Mitsuba 3.9.1 between about 0.97 and 1.04; every difference is measured and traced to a documented cause (see [Validation](#validation)).

## Production scenes

<table>
  <tr>
    <td width="50%"><img src="docs/images/sponza-noon.jpg" alt="Crytek Sponza at noon, seen through an arch, with coloured drapes and sunlight on the floor"></td>
    <td width="50%"><img src="docs/images/san-miguel-golden.jpg" alt="San Miguel courtyard at golden hour, with arcades, a fountain, a tree and set tables"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Crytek Sponza</b> at noon. 262 k triangles, 25 materials.</sub></td>
    <td align="center"><sub><b>San Miguel</b> at golden hour. 10.0 M triangles, 287 materials, imported from OBJ in 12 s; glassware rendered as glass.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/bistro-exterior-golden.jpg" alt="Amazon Lumberyard Bistro street with the Le Petit Coin restaurant, string lights and glass windows"></td>
    <td width="50%"><img src="docs/images/bistro-interior.jpg" alt="Bistro interior dining room with hanging lamps, a bar and wooden chairs"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Bistro exterior.</b> 2.8 M triangles, 132 materials, 940 Mpixel of textures fitted to the GPU budget, thin-walled glass windows.</sub></td>
    <td align="center"><sub><b>Bistro interior</b> in the evening. 1.0 M triangles, lit by its own lamps with an incandescent (CIE A) spectrum, glass bottles and cabinets.</sub></td>
  </tr>
</table>

<p align="center"><sub>Imported from Morgan McGuire's Computer Graphics Archive (OBJ with MTL materials translated to OpenPBR MaterialX), 1600×900, 128 spp, denoised with Open Image Denoise, on a 16 GB Apple M4. The daylight Bistro exterior has the scene's lamps and emissive signs switched off; the evening interior brightens its lamps 60×.</sub></p>

To open these scenes in the app, choose them in the scene browser (the **Downloads** filter lists them), in its own **Scenes** window, which **Browse Scenes…** on the main menu, **File › Browse Scenes…** or the inspector's **Browse…** button opens. They are not bundled. A scene is downloaded once from the archive when you click **Download** in its details pane, which states the size and source above the button (Sponza 80 MB, San Miguel 536 MB, Bistro 1.4 GB), with the license beside it. The download is checked against a pinned SHA-256 digest, extracted into Application Support and opened with the camera and lighting shown above. The browser offers six smaller models from the archive: the **Bedroom** photogrammetry scan (34 MB, CC BY-SA 4.0), the **Breakfast Room** (6 MB), **Fireplace Room** (9 MB) and **Living Room** (15 MB) interiors (CC BY 3.0; the last two open with Benedikt Bitterli's reference cameras), and Stanford's **Happy Buddha** (23 MB) and **Chinese Dragon** (18 MB) scans, which are for research and non-commercial use. The browser also offers ten of Benedikt Bitterli's Mitsuba scenes (3.6 to 26.6 MB each): **Veach, Bidir Room**, **Veach, Ajar**, **Glass of Water**, **Contemporary Bathroom**, **Water Caustic** and **Little Lamp** (CC0), and the **Country Kitchen**, **The White Room**, **The Grey & White Room** and **Modern Hall** (CC BY 3.0). They are downloaded the same way and open through the Mitsuba importer with their own cameras, render sizes, path depths, lights and materials. Every card shows a preview render (none yet for the two Stanford scans). **Credits and licenses…** (in the browser and on the main menu; **Help › Credits and Licenses…**) lists the attributions.

## Gallery

<table>
  <tr>
    <td width="50%"><img src="docs/images/cornell-glass-mirror.jpg" alt="Cornell box with a mirror sphere and a glass sphere casting a caustic"></td>
    <td width="50%"><img src="docs/images/shaderball-loft.jpg" alt="ASWF Standard Shader Ball imported from OpenUSD, side view, lit by an HDRI"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Caustics and interreflection.</b> A glass sphere focuses the area light onto the floor.</sub></td>
    <td align="center"><sub><b>OpenUSD import.</b> The ASWF Standard Shader Ball, with its materials mapped to OpenPBR.</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td width="33%"><img src="docs/images/spectral-incandescent-a.jpg" alt="Cornell box under incandescent light"></td>
    <td width="33%"><img src="docs/images/spectral-fluorescent-fl11.jpg" alt="Cornell box under narrow-band fluorescent light"></td>
    <td width="33%"><img src="docs/images/spectral-sodium-hp1.jpg" alt="Cornell box under sodium light, with a near-black green wall"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Incandescent</b> (CIE A)</sub></td>
    <td align="center"><sub><b>Fluorescent</b> (CIE FL11)</sub></td>
    <td align="center"><sub><b>Sodium</b> (CIE HP1)</sub></td>
  </tr>
</table>

<p align="center"><sub><b>Spectral illuminants.</b> The same box under three <b>Light spectrum</b> presets. Sodium light has almost no green in its spectrum, so the green wall goes nearly black. RGB transport ignores these presets.</sub></p>

<table>
  <tr>
    <td width="50%"><img src="docs/images/spectral-newton-series.jpg" alt="Two rows of glossy spheres: soap-film colours on black spheres behind, anodized-titanium colours on metal spheres in front"></td>
    <td width="50%"><img src="docs/images/spectral-abbe-row.jpg" alt="Four glass prisms on a black mirror floor, each showing a white slit spread into a spectrum of a different width"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Thin-film interference.</b> Soap films 100–800 nm thick (back) and titanium oxide films 30–150 nm thick (front).</sub></td>
    <td align="center"><sub><b>Dispersion.</b> A white slit seen through N-SF11, F2, N-BK7 and N-FK51A prisms: lower Abbe numbers spread it wider.</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/images/spectral-tyndall-tank.jpg" alt="A white beam crossing a block of milky medium: blue near its entry, orange as it leaves, and an orange spot on a card"></td>
    <td width="50%"><img src="docs/images/spectral-lamp-spectra.jpg" alt="Five spot lamps in haze over the same red, green and blue spheres"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Rayleigh scattering.</b> Short wavelengths scatter out of the beam to the side; what gets through is orange.</sub></td>
    <td align="center"><sub><b>Lamp spectra.</b> 2700 K blackbody, D65, FL11, sodium and LED spots in haze; sodium light collapses the colours.</sub></td>
  </tr>
</table>

<p align="center"><sub><b>Spectral examples</b>, included with the app (<b>File › Browse Scenes…</b>, <b>Included</b> filter). These effects need spectral transport.</sub></p>

<table>
  <tr>
    <td width="50%"><img src="docs/images/pavilion-depth-of-field.jpg" alt="Pavilion close-up focused on the copper sphere, with the foreground cylinder out of focus"></td>
    <td width="50%"><img src="docs/images/pavilion-twilight.jpg" alt="Low view of the Pavilion with the roof beams against the purple twilight sky"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Thin-lens depth of field.</b> Focus on the copper sphere, with the gold cylinder in front out of focus.</sub></td>
    <td align="center"><sub><b>Procedural sky.</b> The roof beams against the Twilight preset, casting shadows on the orange wall.</sub></td>
  </tr>
</table>

<sub>Every image was rendered through the app's own export path with `python3 scripts/render_showcase.py` (shots in [`scripts/showcase.json`](scripts/showcase.json)). The environments are Poly Haven HDRIs (CC0). The Shader Ball render is an adapted work of the [ASWF Standard Shader Ball](https://github.com/usd-wg/assets/tree/3b75c2dad6a494897557dcca0098257bcf42a8c6/full_assets/StandardShaderBall) by the ASWF USD Working Group (geometry and textures by Chris Rydalch), [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/). The changes are listed in [docs/images/README.md](docs/images/README.md). The production scenes are from Morgan McGuire's [Computer Graphics Archive](https://casual-effects.com/data/): Crytek Sponza © 2010 Frank Meinl, Crytek ([CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)); San Miguel © Guillermo M. Leal Llaguno ([CC BY 3.0](https://creativecommons.org/licenses/by/3.0/)); Amazon Lumberyard Bistro © 2017 Amazon Lumberyard ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). The Contemporary Bathroom is by Mareck, from Benedikt Bitterli's [rendering resources](https://benedikt-bitterli.me/resources/) (CC0).</sub>

## Validation

Every reference scene is rendered by both Metal Vibe Tracer and [Mitsuba 3](https://github.com/mitsuba-renderer/mitsuba3) from the same description, and the mean radiance is compared (`scripts/compare_mitsuba.py`, `scripts/compare_scene.py`).

<p align="center"><img src="docs/images/validation-veach-mis.jpg" alt="Veach MIS scene: Metal Vibe Tracer, Mitsuba 3 and their relative difference"></p>
<p align="center"><sub><b>Veach MIS</b>, Metal Vibe Tracer | Mitsuba 3 | relative difference. Mean radiance agrees within 0.11%, the Cornell box within 0.02%.</sub></p>

<p align="center"><img src="docs/images/validation-bathroom.jpg" alt="Contemporary Bathroom: Metal Vibe Tracer, Mitsuba 3 and their relative difference"></p>
<p align="center"><sub><b>Contemporary Bathroom</b> (Bitterli's rendering resources), Metal Vibe Tracer | Mitsuba 3 | relative difference: within 0.1%, rendered on 2026-10-21 through the development converter that preceded the native Mitsuba importer. Bitterli's ten scenes, imported natively, have mean radiance ratios to Mitsuba 3.9.1 between about 0.97 and 1.04; every difference is measured and traced to a documented cause: OpenPBR's rough-metal energy compensation and Mitsuba's ray offset on a two-layer blind are among the causes (<a href="REFERENCES.md">REFERENCES.md</a>, <code>BITTERLI2016</code>).</sub></p>

## Features

| | |
| --- | --- |
| **Path tracing** | ReSTIR DI with first-bounce ReSTIR GI on procedural scenes, and ReSTIR PT for imported scenes. Standard MIS, light-only and BSDF-only modes for comparison. |
| **Light sampling** | A light BVH chooses among an imported scene's emitters by their likely contribution at each point, so scenes with many lights converge faster. |
| **Caustics** | Optional light tracing renders the caustics seen directly (light focused through glass or off polished metal) from an imported scene's emitters, sky and sun, unbiased; progressive photons add the caustics seen through glass and water, such as the pool floor of Bitterli's Water Caustic, their interreflection and light focused into fog, at each photon's own wavelengths in spectral transport. Optional emission guiding aims light paths where the visible caustics come from. |
| **Light transport** | Spectral (default) or RGB. CIE illuminant presets, per-light spectra (blackbody, presets, laser lines), dispersion, and thin film. |
| **Participating media** | Homogeneous haze and object interiors (OpenPBR `transmission_*`), Henyey-Greenstein scattering, an optional Rayleigh λ⁻⁴ law, and spot and beam lights (UsdLux `ShapingAPI`). |
| **Materials** | OpenPBR surfaces, image textures with area-averaged mip levels and anisotropic filtering, normal and bump maps, alpha cutouts, thin-walled glass and translucency, and a subset of MaterialX graphs. |
| **Scenes** | Six procedural test scenes, five bundled spectral examples, OBJ import with MTL materials, OpenUSD import with hierarchy, instances, materials, lights and cameras, glTF 2.0 / GLB import with its PBR material extensions (transmission, volume, anisotropy, iridescence, clearcoat and more), and Mitsuba 3 and 0.6 scene import (shapes, BSDFs as OpenPBR, area emitters, environment maps, the camera, render size and path depth). Scene size is limited by the Mac's GPU memory, not fixed caps. |
| **Acceleration** | Two-level instancing on Metal hardware ray tracing, with an exact software 4-wide BVH as a fallback. |
| **Camera and lighting** | Thin-lens depth of field, procedural skies, HDRI environments, and editable area lights. |
| **Denoising** | MetalFX for the interactive preview (off by default), and Open Image Denoise for snapshots and exports. |
| **Viewport** | Beauty, albedo, world normals, depth, and material/roughness views. |
| **Projects** | Portable `.vtrace` files with embedded assets, saved camera views, undo/redo, and autosave recovery. |
| **Export** | sRGB PNG and linear HDR OpenEXR (32-bit float) at independent resolutions and sample counts. |

<details>
<summary><b>Technical details</b></summary>

- **Path tracing:** ReSTIR with Standard MIS, light-only, and BSDF-only comparison modes. Imported scenes use ReSTIR PT, which reuses whole paths, including glossy, mirror and glass paths, with the improvements of ReSTIR PT Enhanced (Lin et al., SIGGRAPH 2022 and I3D 2026; `RESTIRPT2022`, `RESTIRPTE2026` in [REFERENCES.md](REFERENCES.md)). The procedural scenes use ReSTIR direct lighting with first-bounce diffuse ReSTIR GI, which is faster there; its spatial reuse can pick neighbours by compatibility-guided selection (Junkins et al., HPG 2026; `COMPATRESTIR2026`). An opt-in stochastic pairwise MIS spatial reuse (Hedstrom et al., Eurographics 2026; `SPMIS2026`) reuses DI, GI or PT samples from 64-pixel reuse cells without bias. ReSTIR PT shades pixels with spatio-temporal control variates (Shi et al., SIGGRAPH 2026; `RESTCV2026`): colour estimates accumulated over neighbouring pixels and frames, corrected by the reservoirs' own difference estimates, which lowers colour noise without bias.
- **Light sampling:** imported emitter triangles are chosen through a light BVH (Conty Estevez and Kulla, HPG 2018, as formulated in pbrt-v4; `CONTY2018`, `PBRT2023`): each node bounds its emitters' positions, power and normals, and each light sample walks the tree choosing children by their importance at the shaded point. **Power** keeps the earlier selection by area × luminance. See [docs/LIGHT_TREE_DESIGN.md](docs/LIGHT_TREE_DESIGN.md).
- **Light transport:** RGB or spectral. Spectral transport traces four wavelengths per path, after Christoph Peters' spectral rendering series (bounded-MESE reflectance spectra from sRGB, wavelengths importance-sampled by illuminant and colour-matching functions; `PETERS2019`, `FOURIERSRGB2019`, `PETERSBLOG2025`), with CIE illuminant presets for lights and the sun, dispersion and thin film (`HERO2014` for dispersive glass), through every ReSTIR mode. Automatic, the default since October 3, 2026, uses it for every scene.
- **Scenes:** imported meshes are traced as instances through a two-level acceleration structure: Metal hardware ray tracing where a launch-time check finds it watertight (Apple M4 does), otherwise an exact software 4-wide SAH hierarchy. Meshes are stored indexed (32 bytes per triangle in the document, about 150 bytes on the GPU with hardware traversal), with 1,024 material slots and 65,535 scene nodes. Scene size is bounded by the GPU memory budgets, which scale with the Mac (stored and rendered triangle counts are limited only by 32-bit addressing); textures that exceed the budget are decoded at reduced size (see [docs/SCENE_STORAGE_DESIGN.md](docs/SCENE_STORAGE_DESIGN.md)).
- **Thin lens:** a uniform circular aperture and a focus plane perpendicular to the camera's forward axis (`PBRT2023`). The G-buffer, shading and MetalFX guide passes share each pixel's lens sample. It is a thin-lens approximation, not a multi-element optical model.

</details>

## Getting started

### Download

Ready-to-run builds for Apple silicon Macs with macOS 26 or later are on the [latest release](https://github.com/gabinfor/metal-vibe-tracer/releases/latest). Download `MetalVibeTracer-<version>-macos-arm64-unsigned.zip` and its `.sha256` file, check the archive with `shasum -a 256 -c MetalVibeTracer-<version>-macos-arm64-unsigned.zip.sha256` in the folder that holds both, unzip it and open the app. The app is not signed or notarized, so macOS blocks the first launch: open it once, then choose **Open Anyway** in **System Settings › Privacy & Security**. [CHANGELOG.md](CHANGELOG.md) lists what each release changed.

### Build from source

**Requirements:** macOS 26 or later, a Metal-capable GPU (tested on Apple M4), Xcode 27 command-line tools (Swift 6.4), and internet access for the first build.

```sh
git clone https://github.com/gabinfor/metal-vibe-tracer.git
cd metal-vibe-tracer
./build.sh
open build/MetalVibeTracer.app
```

The first build downloads pinned OpenUSD 26.8 and Open Image Denoise 2.5.0 runtimes, and solves the spectral colour grid from the vendored CIE data (about 100 s on an M4; cached afterwards).

<details>
<summary><b>Build details</b></summary>

The app, the GPU test suite and the benchmark compile in the Swift 6 language mode (`-swift-version 6`), so a Swift 6 toolchain is required. MetalFX preview requires a supported GPU. OpenUSD import uses the command-line tools’ `/usr/bin/python3` (CPython 3.9); the import helper refuses other Python versions with a message.

The spectral colour grid is solved by `scripts/generate_spectral_tables.py`. Later builds reuse the cache after checking it. The OIDN cache records every file's SHA-256 and the target architecture, so a cache made by an older build is prepared once more. A cached OpenUSD wheel that fails its checksum is moved to `build/usd-wheel/rejected/` and downloaded again. OpenPBR shader sources are vendored, and Metal shaders compile at runtime; the separate Metal command-line toolchain is not required.

`build.sh` compiles first and then assembles a staging bundle. `scripts/check_bundle.py` runs the bundled helpers from `/` with a minimal environment, and the staged bundle replaces `build/MetalVibeTracer.app` only if that check passes. The app loads its shaders, USD helper and OIDN runtime from its bundle only, never from the launch directory.

If the checkout is inside iCloud Drive (for example `~/Documents`), the build marks `build/` with `com.apple.fileprovider.ignore#P` so that the roughly 1 GB tree stays local. Older builds may have left conflict copies such as `build/OpenUSD 2` or duplicate `.app` bundles. They are unused and can be deleted by hand. A checkout outside iCloud-synced folders avoids the issue.

</details>

## Usage

The app opens instantly on a main menu: start a new project, open a project or a recent one (also in **File › Open Recent**), open a scene file (USD, glTF, Mitsuba or OBJ), browse the scenes, or restore the last autosaved session; it also links the user guide and the scenes' credits. **Browse Scenes…** opens the scene browser in its own **Scenes** window: the built-in, included and downloadable scenes, with filters, search and each scene's details. Shaders compile in the background with a progress bar on the main menu (about half a minute on the first launch of a new build on an Apple M4, well under a second afterwards), and long operations (imports, opens, saves, acceleration-structure builds, exports, OIDN) show their progress at the bottom of the window. Opening a scene closes the Scenes window; **File › Browse Scenes…** (⇧⌘O) or the inspector's **Browse…** button shows it while the loaded scene keeps rendering. Then adjust the scene with the inspector's six tabs (**Render**, **Camera**, **Lighting**, **Materials**, **Objects** and **Export**, ⌘1 to ⌘6). **Render** holds the quality limits, the sampling strategy, light transport, caustics, denoising and, under **Advanced**, the ReSTIR reuse modes (indirect reuse, spatial neighbours, temporal reuse, path shading); the view mode is in the toolbar and the **View** menu, and exposure, white balance and tone map are on **Camera**. Dropping a project, scene, `.hdr`/`.exr` environment or `.mtlx` file on the window opens it like the matching **File** command.

| Action | Control |
| --- | --- |
| Orbit / pan / zoom | Drag / Shift-drag / scroll |
| Select a surface | Click in the viewport |
| New project / open / save / save as | ⌘N / ⌘O / ⌘S / ⇧⌘S |
| Undo / redo | ⌘Z / ⇧⌘Z |
| Pause or resume / restart | ⌘P / ⌘R |
| Export tab | ⌘E |
| Inspector tabs: Render, Camera, Lighting, Materials, Objects, Export | ⌘1 to ⌘6 |
| Show or hide inspector | ⌘I |
| Frame selection / all | ⌘F / ⇧⌘F |
| Close window / minimize / hide | ⌘W / ⌘M / ⌘H |

For a final image, open the **Export** tab, choose a size and sample count, select OIDN, raw, or MetalFX output and a format, and click **Render and Export…**; the viewport shows the export as it renders. See the [user guide](docs/USER_GUIDE.md) for material controls, project behavior, import coverage, and export details.

<details>
<summary><b>Export and project details</b></summary>

The **Window** menu provides Minimize, Zoom and Bring All to Front. ⌘E, the tab shortcuts and the toolbar's **Export…** button reveal the inspector if it is hidden.

Use **Denoise Current Frame** (**Render** tab, **Denoising**) to denoise the current accumulation inside the app. PNG includes display adjustments and is sRGB-encoded. OpenEXR stores linear HDR radiance as 32-bit float RGB without an alpha channel, so values above 65504 are kept. MetalFX output, in the preview or in an export, is a display estimate, not radiometric data. The suite measured MetalFX/raw region-mean ratios of 1.03 on diffuse Cornell surfaces, 0.87 on diffuse Pavilion surfaces, 0.69 on reflective regions and 0.77 on the grazing gold cylinder. For linear radiance, export the raw or OIDN source as OpenEXR.

Projects embed imported assets and can be reopened without the original files. Each distinct image, environment or mesh is stored once per file, and autosaves write only assets that changed, as separate sidecar files. Projects are saved in format 4 (indexed meshes); older projects open and are saved as format 4, and 0.1.0 cannot open format-4 projects. Open, New and Open Scene File ask Save / Don't Save / Cancel when the document has unsaved changes; a replaced unsaved document is also kept as `Autosave-previous.vtrace`. The main menu offers to restore the latest autosave, together with its project file association and edited state; choosing anything else keeps it as `Autosave-previous.vtrace`. An autosave that cannot be restored is moved aside as `Autosave-unrestorable-<date>.vtrace` and never overwritten. Quit waits for pending saves.

</details>

### Example assets

- [MaterialX examples](Examples/MaterialX/README.md)
- [OpenUSD examples and reference scenes](Examples/OpenUSD/README.md)
- [Spectral example scenes](Examples/Spectral/README.md): thin-film interference (Newton's colour series), dispersion (the Abbe row), Rayleigh scattering (the Tyndall tank) and lamp spectra in haze, included with the app, in the scene browser (**File › Browse Scenes…**).
- McGuire's Sponza, San Miguel, Bistro, Bedroom, Breakfast Room, Fireplace Room, Living Room, Happy Buddha and Chinese Dragon, and Bitterli's ten Mitsuba scenes: the scene browser (**File › Browse Scenes…**) downloads them on request (see [Production scenes](#production-scenes)).
- [Poly Haven HDRI test selection](Examples/HDRI/README.md). Download it with `python3 scripts/fetch_test_hdris.py`. `scripts/render_showcase.py` needs it to render the README images.

## Development

The renderer and embedded Metal kernels live in `main.swift`. App controls, project handling, importers, and export code are in `Sources/`.

```sh
./build.sh                                # build the app bundle
python3 tests/verify.py                   # run the GPU verification suite
python3 tests/verify.py --only Fix_lights.swift  # run only the named test files
MTL_DEBUG_LAYER=1 python3 tests/verify.py # with Metal API validation
python3 tests/benchmark.py                # time the production render path
python3 scripts/render_showcase.py        # re-render the README images
```

The verification suite runs the production shaders on Metal and checks rendering, materials, denoising, imports, project persistence, and UI construction. GPU checks go through the production `PathTracerRenderer.renderFrame` path. Native file dialogs and mouse interactions require manual checks.

<details>
<summary><b>Test harness and benchmark details</b></summary>

`python3 tests/verify.py [--studio-only | --usd-only | --only FILE ...] [--require-reference]` runs the full suite, the Studio subset, the OpenUSD subset, or only the named test files (with the shared helpers and fixtures their suite needs, and their full-suite checks; the quick check while working on a change). `--require-reference` makes a missing ASWF Shader Ball download fail instead of being skipped with a message. Unknown flags are rejected.

`tests/harness.py` assembles the test program from `main.swift`, `Sources/*.swift` and an explicit, ordered list of test files. Every cut uses a marker that must occur exactly once, so a moved marker fails the build instead of dropping code. The harness compiles with `-swift-version 6 -D VIBE_TESTING` and passes the repository root through `VIBE_TRACER_REPOSITORY`. Only such test builds may load resources from the repository; release builds use the bundle. The suite also runs `tests/USDChecks.py` and, except with `--only`, `tests/Fix_build.py`, `tests/Fix_tests.py` and `tests/SpectralTables.py` (which compiles `tests/SpectralGPU.swift`). `build/verify.lock` allows one suite run per checkout at a time; a second run waits.

Each run writes diagnostic images and fixtures to its own `build/checks/runs/verify-<time>-<pid>/` directory, and `build/checks/latest` points to the newest run. The last three runs are kept. On GPUs without MetalFX's temporal denoised scaler, the MetalFX checks print `SKIP` and the suite exercises the raw fallback path instead.

`python3 tests/benchmark.py [--baseline /path/to/previous/main.swift] [--report FILE] [--frames 12] [--rounds 2] [--output-tolerance 0.05]` times the production `renderFrame` path on fixed scenes: the procedural Pavilion and Cornell box, an imported sphere, an instanced scene graph, MaterialX cutout leaves over `Examples/MaterialX/Paint.mtlx`, and the ASWF Standard Shader Ball when `scripts/fetch_reference_scene.py` has downloaded it. A baseline's shaders are compared only when their Uniforms layout, argument-buffer length and kernel bindings match the current host code, and each scenario's mean raw radiance agrees within `--output-tolerance`. Otherwise no timings are printed. Current measurements, from September 28, 2026 at `84db5e3`, are in [tests/PERFORMANCE.md](tests/PERFORMANCE.md), with the unedited report in [tests/PERFORMANCE-raw.txt](tests/PERFORMANCE-raw.txt). The file is ordered newest first; the November 25 equal-time re-measurement of Z++ against PCG (which made Z++ the default sampler) comes first, with its raw report in [tests/PERFORMANCE-sampler-raw.txt](tests/PERFORMANCE-sampler-raw.txt); the October 2 Z++ sampler figures (static, moving-camera and MetalFX error, bias and time against PCG) are under "Z++ sampler", with their raw measurements in [tests/PERFORMANCE-zsampling-raw.txt](tests/PERFORMANCE-zsampling-raw.txt); the September 29 figures for spatio-temporal control variates (per-frame, MetalFX and static error, bias, time and memory against resampled shading) follow, with their raw measurements in [tests/PERFORMANCE-restcv-raw.txt](tests/PERFORMANCE-restcv-raw.txt); the stochastic pairwise MIS figures follow, with theirs in [tests/PERFORMANCE-spmis-raw.txt](tests/PERFORMANCE-spmis-raw.txt). The September 29 reservoir-splatting figures (moving-camera error in disoccluded pixels, time, memory and bias against reprojection) follow, with their raw measurements in [tests/PERFORMANCE-splatting-raw.txt](tests/PERFORMANCE-splatting-raw.txt); the September 29 ReSTIR PT figures (error, bias, time and memory against ReSTIR GI) follow, with their reports in [tests/PERFORMANCE-restir-pt-raw.txt](tests/PERFORMANCE-restir-pt-raw.txt); the September 29 spatial neighbour selection figures follow, with their report in [tests/PERFORMANCE-neighbors-raw.txt](tests/PERFORMANCE-neighbors-raw.txt). Earlier speedup figures, which predate ReSTIR GI and could not be reproduced, have been withdrawn.

`scripts/render_showcase.py` renders the shots in `scripts/showcase.json` through `StudioController.startExport`, as Export does in the app, from the raw accumulation unless a shot sets `"denoise": true`. A normal run needs every shot's scene files unpacked under `build/scenes` (the McGuire scenes from the archive URLs in `Sources/SceneCatalog.swift`, and Bitterli's archives as `build/scenes/<stem>/<stem>/scene_v3.xml`, `scene_v0.6.xml` for Water Caustic, for the ten `bitterli-*` shots) and stops before rendering, naming the shot and the missing file, when one is absent; `--only` or `--thumbnails` (which skips scenes that are not installed) avoids that. `--scale` and `--samples` override every shot for quick framing previews.

</details>

Release notes are in [CHANGELOG.md](CHANGELOG.md). The September 2026 audit, its remediation and the 2026-10-04 validation are archived in [docs/archive/](docs/archive/README.md). The application was distributed as an unsigned local build; signing, notarization and clean-machine installation are not done yet. See [REFERENCES.md](REFERENCES.md) for algorithm sources, dependency versions, and implementation adaptations.

## Known limitations

- **ReSTIR PT costs 1.3–2.3× the frame time**, so it is the default only for imported scenes, where it wins at equal time. Procedural scenes use first-bounce ReSTIR GI.
- **Some spectral features are experimental.** Spectral MIS for rough dispersive glass measured about 4× the default's error (an open issue), and the sky models are not spectral.
- **Import coverage is partial.** OpenUSD import is a snapshot (no animation, subdivision, volumes, curves or USD export), glTF import takes the rest pose without skins, morph targets, point/spot lights or KTX2 textures, Mitsuba import skips point, spot and directional emitters, scattering media and shape instancing, and MaterialX support is a bounded importer.
- **Participating media are homogeneous and render with Standard MIS**, not ReSTIR. Glass still blocks shadow rays, so light reaches media behind glass only through sampled paths (only index-matched boundaries pass light), and narrow beams in thin haze are noisy until accumulated.
- **The indirect clamp** (**Render** tab, off by default) removes fireflies by capping each sample's indirect light, which biases bright indirect effects. Images rendered with it say so.
- **The fog preview and the ring-caustic boost** are approximate preview effects. The Atmosphere popup's *Participating medium* is the physically based alternative.

<details>
<summary><b>All limitations, with measurements</b></summary>

- On the procedural scenes, ReSTIR GI reuses only the first diffuse indirect vertex; deeper and glossy transport use ordinary path tracing, and its practical reuse is biased by up to +0.25% of mean radiance. ReSTIR PT reuses every path and agreed with MIS within ±0.1%, but its shifts cost 1.3–2.3× the frame time: on the procedural scenes it lowers error by 0–20% at equal sample count but raises it by 22–105% at equal time, so the default (`IndirectReuse.automatic`) uses it only for imported scenes, where it wins at equal time (8–25% lower error). While the camera moves it lowers per-frame error by 37–75% in most scenes, at 1.7–3.6× the frame time. The **Indirect reuse** popup (**Render › Advanced**) overrides the default per project. Test builds (`-D VIBE_TESTING`) change the default everywhere with `VIBE_INDIRECT_REUSE=gi|pt|unified`. Use Standard MIS with fog and ring boost disabled for reference comparisons: at equal time it beats both ReSTIR modes for converged images on most scenes.
- ReSTIR PT reuses temporally only while the view changes; its duplication-map decorrelation (biased) is off, and replay stream compaction, light tiles and dual motion vectors are not implemented.
- Temporal reuse reprojects each pixel into the previous frame. Multi-layer reservoir splatting (Hong et al., SIGGRAPH 2026, on reservoir splatting by Liu et al., SIGGRAPH 2025; `HONG2026`, `LIU2025`) is implemented as an alternative for ReSTIR DI, GI and PT: while the camera moves it keeps reservoirs of recently hidden surfaces in a deep layer, so that disoccluded pixels regain their history. With unified ReSTIR PT it lowered the per-frame error of newly disoccluded pixels by up to 9–39% per scene (little with ReSTIR GI), but whole-image and MetalFX errors changed by only a few percent at 5–26% more frame time, so it is off by default (`TemporalReuse.automatic`). Its domains are point sampled rather than area reservoirs, it uses one deep layer, and it is disabled with a thin lens. Select it with the **Temporal reuse** popup (**Render › Advanced**, stored in the project); test builds make it the default with `VIBE_TEMPORAL_REUSE=splatting`.
- Compatibility-guided neighbour selection costs 3–26% more frame time than the earlier uniform selection. On imported meshes it lowers ReSTIR GI's error substantially (40–61% at equal sample count in the measured fixtures). On the procedural scenes it is within about ±1%, or 7% lower on Cornell, which is 2–12% worse at equal time, so its default (`SpatialNeighborSelection.automatic`) uses it only for imported scene graphs, which default to ReSTIR PT and its own paired neighbours. The **Spatial neighbours** popup (**Render › Advanced**) chooses either selection per project; test builds make uniform the default with `VIBE_SPATIAL_NEIGHBORS=uniform`.
- **Stochastic pairwise MIS** (the fourth **Spatial neighbours** choice) removes the spatial-reuse bias of ReSTIR DI and GI, including the GI Jacobian-bound rejection, and replaces ReSTIR PT's paired reuse. With unified ReSTIR PT it lowers equal-sample error by 6–33% and raw per-frame error while moving by 10–20% (disocclusions 11–49%), but costs 13–55% more frame time. At equal time it wins only on the imported fixtures (4–13%), and the MetalFX preview does not improve. With ReSTIR GI it costs 5–21% more time without lowering error. It therefore stays opt-in (`VIBE_SPATIAL_NEIGHBORS=stochastic` in test builds); see `tests/PERFORMANCE.md`.
- **Sampler:** the Z++ sampler (`ZPP2026`, **Sampler → Z++**) replaces per-pixel random numbers with Owen-scrambled 1D/2D Sobol' and 3D O2m3 samples indexed along a shuffled Z curve, with temporal indexing, for every strategy. It lowered still-view error at equal sample count by 2–87% (MIS), and less under ReSTIR resampling, for 0.4–5% more frame time; while the camera moves, per-frame and MetalFX error stay within about ±1% or improve (up to −12%). Resampling decisions stay random. Those figures predate the 2026-10-04 key-layout fix of still-accumulation block noise. Measured again with the fix on 2026-11-25 (`scripts/measure_sampler.py`: 8 scenes, four strategies, RGB and spectral), Z++ matched or beat PCG at equal time in 45 of 48 cases at 256 frames, for a median 2.5% more frame time and without block-correlated error, so **Sampler → Automatic** resolves to **Z++**; **Independent (PCG)** (or `VIBE_SAMPLER=pcg` in test builds) selects the earlier per-pixel PCG streams. NILE (`NILE2026`) was evaluated and not implemented.
- **Spatio-temporal control variates** (ReSTCV, the **Path shading** popup's default) apply to ReSTIR PT with paired spatial reuse, not to ReSTIR GI or stochastic pairwise MIS. With unified ReSTIR PT they lowered the per-frame error of a moving camera by 5–47% and the MetalFX display error by 5–21%, and still-view error by 1–14% at equal sample count, for 0–3% more frame time and 16 B more GPU memory per pixel. The direct-lighting variant for ReSTIR DI (the paper's supplemental Sec. 2) is not implemented, so ReSTIR PT with ReSTIR DI gains less (Cornell −16% per frame, elsewhere 0–6%). A single frame can hold a few negative estimates, which show black without the denoiser; the accumulation keeps them so that it converges without bias, and presentation, exports and OIDN clamp them. **Path shading → Resampled** (or `VIBE_CONTROL_VARIATES=off` in test builds) restores the earlier shading.
- **The light tree** is the default (**Light sampling → Automatic**). At equal time it lowered error by 60–87% in Lamp Spectra, 8–17% in the Bistro interior (37,436 emitters), 15% in the Tyndall Tank and 5–9% on the Shader Ball, tied where emitters are few or absent, and cost about 5% in San Miguel, whose 4,032 emitters gain nothing from the tree's extra traversal (+5% frame time) ([tests/PERFORMANCE.md](tests/PERFORMANCE.md), "Light tree"). **Power** remains selectable.
- **Spectral light transport** is the default (**Light transport → Automatic**). It costs 25–35% more frame time than RGB on the M4 (1.3–1.5× the time to equal error in RGB-defined scenes) and renders RGB-lit scenes like RGB apart from RGB's interreflection error; choose **RGB** for speed. Projects saved before the choice existed, or with Automatic, open in spectral mode (a visible change: saturated interreflections shift by up to about 2% in one channel). `VIBE_LIGHT_TRANSPORT=rgb|spectral` overrides the default in test builds. Dispersive glass continues at one wavelength per path by default; spectral MIS for rough dispersive glass (`HERO2014`) is implemented but experimental and off by default (it measured about 4× the default's error in the test suite's rough-glass fixture, an open issue) (lane splitting at smooth glass is opt-in and experimental — its gain is not reproduced in the test suite yet — `VIBE_DISPERSION=split` in test builds; equal-time measurements of both are pending), the sky models and measured conductor spectra are not spectral, and single frames show colour noise and can hold negative values, which presentation, exports and OIDN clamp. See `tests/PERFORMANCE.md` and `docs/SPECTRAL_DESIGN.md`.
- HDRI sampling uses a luminance-weighted lat-long distribution; very small or high-contrast features can still require additional samples.
- OpenUSD import is a scene snapshot, with partial material and light support. Animation, subdivision evaluation, volumes, curves, and USD export are unsupported.
- MaterialX support is a bounded importer, with no node editor or graph export. OCIO/ACES color management, UDIMs, displacement, and several advanced material features are unsupported.
- MetalFX can soften detail. OIDN works on the accumulated image; raw output remains available for comparison.
- Fog and the optional ring-caustic boost are approximate preview effects.
- Mitsuba import converts an area emitter inside glass (Little Lamp's filament) to the app's radiance convention once, when the file is opened; editing the glass in the app afterwards does not update it. Scene files beyond fixed safety limits (nesting, includes, variable expansion, mesh size) are refused with an error; see the [user guide](docs/USER_GUIDE.md#mitsuba-scenes).

</details>

## Acknowledgments

Built with Apple Metal and MetalFX, Adobe OpenPBR, OpenUSD, and Intel Open Image Denoise. HDRI environments are from Poly Haven under CC0. Third-party licenses and attribution are retained with the vendored dependencies and bundled resources. Full citations and implementation notes are in [REFERENCES.md](REFERENCES.md).

## License

Metal Vibe Tracer's own code is released under the [MIT License](LICENSE). Vendored and downloaded components, and the generated spectral tables, keep their own licenses. These are listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Contributions are accepted under the MIT License; see [CONTRIBUTING.md](CONTRIBUTING.md).
