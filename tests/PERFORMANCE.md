# Z++ sampler re-measured at equal time — November 25, 2026

The October 2 Z++ figures (see "Z++ sampler — October 2, 2026" below) predate the 2026-10-04 key-layout fix, and **Sampler → Automatic** resolved to PCG until Z++ was measured again. `scripts/measure_sampler.py` (an extension of `scripts/measure_light_sampling.py`; unlike the October scratch drivers it is in the repository) repeats the measurement through the production `renderFrame` path: Apple M4 (10-core GPU, 16 GB), macOS 27, source `866c176` plus the script, 320×180, path depth 16, MetalFX and OIDN off, one sample per pixel per frame. For every scene, strategy (Standard MIS, ReSTIR GI, ReSTIR PT, unified ReSTIR PT) and transport (RGB, spectral) it renders a reference of 512 frames per sampler (PCG and Z++ averaged; Shader Ball 256), then 2 independent accumulations of 256 frames per sampler (Shader Ball 3 of 64), alternating the two, and reports the MSE at 16, 64 and 256 frames, the median GPU frame time and the equal-time ratio (Z++ MSE × time) / (PCG MSE × time), below 1 where Z++ wins. Reference noise adds the same amount to both MSEs and pulls the ratios toward 1; other GPU work was serialized with a lock. The unedited report is [`PERFORMANCE-sampler-raw.txt`](PERFORMANCE-sampler-raw.txt). The scenes are the Pavilion (default view and the HDRI showcase view, here with the default sky), Cornell box, Cornell glass & mirror, Veach MIS benchmark, Reflective ring and two imported USD scenes (the ASWF Shader Ball and the Lantern arcade); the downloadable archive scenes were not installed.

Linear MSE change at equal sample count, Z++ against PCG at 256 frames (Shader Ball 64), RGB / spectral:

| Scene | MIS | ReSTIR GI | ReSTIR PT | Unified PT |
| --- | ---: | ---: | ---: | ---: |
| Cornell box | -33% / -37% | -9% / -12% | -10% / -10% | -9% / -14% |
| Pavilion | -20% / -7% | +1% / +3% | -12% / -6% | -12% / -10% |
| Cornell glass & mirror | -13% / -13% | -11% / -13% | -15% / -16% | -16% / -14% |
| Reflective ring | -9% / -15% | -7% / -12% | -11% / -19% | -4% / -5% |
| Lantern arcade (USD) | -11% / -14% | -13% / -12% | -5% / -15% | -11% / -9% |
| Pavilion, showcase view | -27% / -26% | -13% / -15% | -26% / -18% | -20% / -31% |
| Shader ball (USD) | -35% / -44% | -36% / -41% | -36% / -36% | -18% / -22% |

Linear MSE equal-time ratio at the same frame counts, RGB / spectral:

| Scene | MIS | ReSTIR GI | ReSTIR PT | Unified PT |
| --- | ---: | ---: | ---: | ---: |
| Cornell box | 0.69 / 0.61 | 0.99 / 1.06 | 0.91 / 0.93 | 0.92 / 0.91 |
| Pavilion | 0.81 / 0.97 | 1.11 / 1.05 | 0.89 / 0.96 | 0.89 / 0.91 |
| Cornell glass & mirror | 0.90 / 0.83 | 0.93 / 0.90 | 0.89 / 0.87 | 0.93 / 0.93 |
| Reflective ring | 0.97 / 0.91 | 0.96 / 0.91 | 0.97 / 0.87 | 0.98 / 0.96 |
| Lantern arcade (USD) | 0.90 / 0.87 | 0.88 / 0.89 | 0.96 / 0.86 | 0.88 / 0.90 |
| Pavilion, showcase view | 0.75 / 0.76 | 0.94 / 0.88 | 0.76 / 0.84 | 0.81 / 0.71 |
| Shader ball (USD) | 0.66 / 0.58 | 0.66 / 0.61 | 0.66 / 0.65 | 0.84 / 0.79 |

Tone-mapped (x / (1 + x)) MSE equal-time ratio, RGB / spectral:

| Scene | MIS | ReSTIR GI | ReSTIR PT | Unified PT |
| --- | ---: | ---: | ---: | ---: |
| Cornell box | 0.55 / 0.52 | 0.86 / 0.97 | 0.75 / 0.82 | 0.75 / 0.77 |
| Pavilion | 0.91 / 0.96 | 1.08 / 0.98 | 0.99 / 1.02 | 0.97 / 1.01 |
| Cornell glass & mirror | 1.00 / 0.93 | 0.99 / 1.02 | 0.99 / 0.99 | 1.01 / 1.07 |
| Reflective ring | 0.99 / 1.01 | 0.97 / 0.97 | 1.03 / 0.97 | 1.00 / 0.97 |
| Lantern arcade (USD) | 0.95 / 1.23 | 0.91 / 0.29 | 0.94 / 0.71 | 0.94 / 2.46 |
| Pavilion, showcase view | 0.94 / 0.92 | 1.01 / 0.95 | 0.96 / 1.01 | 0.98 / 0.98 |
| Shader ball (USD) | 0.67 / 0.51 | 0.67 / 0.63 | 0.69 / 0.68 | 0.83 / 0.80 |

Across the 56 scene, strategy and transport cases (Veach excluded, below), the linear equal-time ratio at 64 frames was below 1 in 49 and at most 1.05 in 53; at 256 frames it was below 1 in 45 of 48 and at most 1.05 in 46 (range 0.58–1.11). The tone-mapped ratio, which is what the display shows, was below 1 in 43 of 56 at 64 frames and 34 of 48 at 256 (the ones above 1 are 1.01–1.08 in the Pavilion, Cornell glass & mirror and Reflective ring, within the seed-to-seed spread of the earlier tables, plus the Lantern arcade's spectral rows below). Z++ costs a median 2.5% more frame time (−4% to +20% over the 56 cases at 64 frames; single configurations vary with the GPU's clocks). The gain is largest where the first vertices decide the pixel (Cornell box with MIS −33 to −37% MSE at equal samples, the Shader Ball −18 to −44%) and smallest in the Pavilion's ReSTIR GI (+1 to +3% MSE: break-even at equal samples; 1.01–1.21 at equal time in the linear metric, 0.92–1.08 tone-mapped) and in the scenes dominated by specular chains, where it still does not lose beyond noise.

**Caveats.** The Veach scene's linear MSE is dominated by the four lamps' own anti-aliasing, and its frame times varied between 2 and 9 ms for one configuration in both runs (the GPU's clocks at this small size), so its equal-time ratios are not given; its tone-mapped MSE fell at equal samples by 27 / 35% (MIS), 14 / 48% (ReSTIR GI), 30 / 32% (ReSTIR PT) and 25 / 8% (unified PT) at 256 frames (RGB / spectral), while its linear MSE changed by −50% at 16 frames, +20% at 64 and +25% at 256 (first run, RGB; −21% at 64 frames in the second run), which is a few lamp pixels' noise. The Lantern arcade's spectral tone-mapped MSE ratios (0.29 to 2.46 at 256 frames, up to 560 at 64) come from a handful of bright lamp pixels in an otherwise dark image and are not meaningful; its linear equal-time ratios are 0.86–0.96 in all eight cases, and its images show Z++ cleaner than PCG. The Pavilion's tone-mapped ReSTIR PT spectral ratio of 0.35 at 64 frames is one firefly. The two samplers' references agree in mean radiance within 0.26% in every case (Z++ / PCG 0.9983–1.0026; the largest differences are in the Pavilion and Lantern arcade, whose means carry fireflies) and within 0.03% in the Cornell box and Shader Ball.

## Block artefacts

For each case the script computes the tone-mapped luma error after 64 frames and its block statistics: the energy of the mean error of aligned s × s pixel blocks relative to independent noise (1 without block correlation), s = 2, 4, 8, and the correlation of horizontally adjacent pixels' errors. Cornell box (MIS, RGB): PCG 1.00 / 1.04 / 1.03, Z++ 1.07 / 1.10 / 1.06; adjacent correlation −0.001 and 0.014. Shader Ball (unified, RGB): PCG 1.01 / 1.04 / 1.12, Z++ 1.02 / 1.06 / 1.07; −0.00 and 0.00. In the Pavilion, the Lantern arcade and Cornell with ReSTIR GI the excess is large for both samplers (3–9 at 8 pixels) and equal for both (Pavilion MIS 1.16 / 1.62 / 3.21 against 1.17 / 1.68 / 3.42): the error there is the low-frequency structure of the image (sky, specular reflections, ReSTIR's spatial reuse), not a property of the sampler. Over all 64 cases the difference of Z++'s excess from PCG's is −0.21 to +0.07 at 2 pixels, −0.81 to +0.27 at 4 and −2.48 to +0.84 at 8 (the extremes are in the Lantern arcade's spectral cases, where Z++ is lower, and in the Pavilion's ReSTIR PT spectral case, where it is higher), so Z++ is not systematically above PCG; in the Cornell box with MIS, ReSTIR PT and unified PT it is +0.02 to +0.17, which agrees with the 2026-10-04 check of `tests/Fix_zsampler-blocks.swift` (1.03 / 1.10 / 1.24 against 1.01 / 1.05 / 1.19). Error images of the Cornell box and Lantern arcade (written by `--dump`) show fine-grained noise without square tiles.

## Default

**Sampler → Automatic** resolves to Z++ (`SamplerMode.resolved`). Z++ matched or beat PCG at equal time in every strategy and in both transports, except for noise-level losses (Pavilion with ReSTIR GI in RGB, up to 1.21 in the linear metric), with no block-correlated error beyond the 2026-10-04 level. `VIBE_SAMPLER=pcg|z` still selects either sampler in `-D VIBE_TESTING` builds. Moving-camera and MetalFX figures were not repeated; the October 2 results below (within about ±1%, up to −12%) still describe the temporal behaviour, which the key-layout fix changed only for still accumulations.

# MIS compensation of environment sampling — November 25, 2026

`MaterialLibrary.environmentImportance` builds a second, compensated environment table from max(0, L − L̄), the dilated luminance less its solid-angle mean (`KARLIK2019`, Eq. 14 with half the samples from each strategy), used by next-event estimates whose BSDF or phase continuation covers the texels it leaves at zero; sole-strategy estimates keep the original table (`ENV_COMPENSATED` in main.swift). Apple M4, 320×180, the Architectural Pavilion at the `pavilion-hdri` view, undenoised, path depth 16. Reference: 4,096 samples per pixel with the uncompensated distribution, separate from the runs scored against it. Error: mean linear and tone-mapped (x / (1 + x)) MSE of four independent 64-sample accumulations per setting (two of 256 for the synthetic sky), from a temporary switch in a copy of `scripts/measure_light_sampling.py` (not in the tree). Only the host-built table changes, so GPU time per frame is unchanged (medians agree within run-to-run spread, ±1 ms); equal samples are equal time. Mean: the runs' mean luminance over the reference's.

The prototype measured applied one table to every estimate: compensated with α = 0.5 or 1 (the subtracted constant α L̄), alone (ε = 0) or mixed with a share ε = 0.1 of the original. α = 1, ε = 0 is what the tree uses, except that the last vertex and the other sole-strategy estimates now read the original table, which at depth 16 carries little light.

| Scene | Strategy | Linear MSE, α = 0 | α = 0.5, ε = 0.1 | α = 1, ε = 0.1 | α = 1, ε = 0 | Tone-mapped, α = 1, ε = 0 | Mean, α = 1, ε = 0 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Art Studio | Standard MIS, RGB | 0.0162 | −25% | −31% | −28% | −29% | 1.0001 |
| Art Studio | Standard MIS, spectral | 0.01629 | −16% | −23% | −23% | −29% | 1.0004 |
| Art Studio | ReSTIR GI, RGB | 0.01298 | −2% | −7% | −16% | −26% | 0.9875 |
| Art Studio | ReSTIR GI, spectral | 0.0147 | −6% | −9% | −17% | −25% | 0.9865 |
| Art Studio | ReSTIR PT, spectral | 0.01185 | −3% | −7% | −12% | −21% | 0.9994 |
| Studio Small 01 | Standard MIS, RGB | 0.3439 | −8% | −5% | −8% | −1% | 1.0011 |
| Studio Small 01 | Standard MIS, spectral | 0.3276 | +7% | +12% | +6% | +0% | 1.0033 |
| Studio Small 01 | ReSTIR GI, RGB | 0.3355 | −6% | −6% | −13% | −3% | 0.9967 |
| Studio Small 01 | ReSTIR GI, spectral | 0.3672 | +2% | −8% | +1% | −2% | 1.0002 |
| Studio Small 01 | ReSTIR PT, spectral | 0.3062 | +2% | −6% | +2% | −1% | 0.9953 |
| Photo Studio Loft Hall | Standard MIS, RGB | 0.02224 | −7% | −3% | −7% | −10% | 0.9992 |
| Photo Studio Loft Hall | Standard MIS, spectral | 0.0241 | −5% | −5% | −7% | −8% | 0.9993 |
| Synthetic dim sky and 4° sun (below) | Standard MIS, RGB | 0.2185 | −14% | −4% | −18% | −8% | 0.9987 |
| Synthetic sky | Light sampling only | 0.316 | +278% | +87% | −20% | −44% | 1.0035 |
| Synthetic sky | ReSTIR GI, RGB | 0.2472 | −27% | −14% | −28% | −20% | 1.0015 |
| Synthetic sky | ReSTIR PT (indirect), spectral | 0.2264 | +27% | +58% | −6% | −26% | 0.9997 |
| Lantern Arcade (416 lamps) + Studio Small 01 | Standard MIS, spectral | 6.585 | −5% | −9% | +5% | not usable | 1.0005 |
| Lantern Arcade + Studio Small 01 | ReSTIR PT (unified), spectral | 6.149 | −8% | −9% | +6% | not usable | 1.0011 |

- The mean column is the α = 1, ε = 0 runs' mean over the α = 0 runs' mean (both against the same reference). Under ReSTIR GI the 64-sample runs are brighter than the 4,096-sample reference already without compensation (3–4%: its accumulation converges from above), and compensation reduces that; the synthetic sky's 512-sample runs agree within 0.4%. All other means agree within 0.5%.
- The gain is largest for a map with a dominant bright region over a dim remainder (Art Studio's lamps, the synthetic sun): 21–29% lower tone-mapped error in every strategy. Studio Small 01, whose error is dominated by fireflies from its small bright softboxes, does not change beyond the spread (about ±10% here). The Loft Hall's ReSTIR runs were not completed (a frame timed out while another process used the GPU).
- Synthetic sky: a 1024×512 map with a sky of luminance 0.59 over the upper hemisphere, ground 0.07 and a 4°-wide sun (82% of a horizontal floor's irradiance; the map's mean luminance is 1.51, so the compensated table leaves the whole sky to BSDF sampling). Compensation does not lose the sky light in any strategy, including light sampling alone: at every vertex with a continuation, a BSDF sample that finds the environment where the table is zero takes full weight (`emission_weight`).
- The defensive mixture (ε = 0.1) is worse than either table alone wherever the light sample is not MIS-weighted (light sampling only: +190% tone-mapped; ReSTIR PT: +1,186% in one run): it gives the sky a tenth of its original density while BSDF hits there get no weight.
- Lantern Arcade at night under Studio Small 01 (emitters and environment, `imported_light_probability` 0.5): the linear error changes within the spread. Its tone-mapped error is not usable (it exceeds 1, from pixels whose spectral-to-RGB value is negative), so it is not compared.
- The prototype's single table was biased at the last vertex, which has no continuation; the tree samples the original table there (`tests/Fix_lights.swift` checks a furnace at path depth 1, where the last vertex is the only one).


# Dilated environment sampling — November 25, 2026

`MaterialLibrary.environmentImportance` builds the sampling weights from a separable 3×3 maximum of the texels' luminance (`MUTRACER2026`), because radiance is read bilinearly but the PDF is constant per texel. Only the host-built CDF changes, so the GPU time per frame is the same (the table below agrees within 0.1 ms). Apple M4, 320×180, the Architectural Pavilion lit by an environment image at the `pavilion-hdri` view, undenoised. Reference: 512 samples per pixel, the mean of a build with the dilation and one without (4,096 samples per build for the one-texel-sun Standard MIS case, below). Error: MSE of three independent 64-sample accumulations per setting against the reference, measured by a temporary switch (not in the tree) in a copy of `scripts/measure_light_sampling.py`. Equal sample count is equal time here. Fireflies: pixel channels whose tone-mapped value is off the reference by more than 0.1, over the three accumulations; at 64 samples this counts general noise as well.

| Environment image | Strategy | MSE without | MSE with | Change | Fireflies without / with | Mean with / without |
| --- | --- | --- | --- | --- | --- | --- |
| Art Studio (Poly Haven, 4K) | ReSTIR | 0.01564 | 0.01467 | −6% | 11,996 / 11,773 | 0.9998 |
| Art Studio | Standard MIS | 0.01615 | 0.01623 | +0% | 13,569 / 13,525 | 1.0005 |
| Studio Small 01 | ReSTIR | 0.3806 | 0.3528 | −7% | 36,507 / 36,572 | 0.9976 |
| Studio Small 01 | Standard MIS | 0.3637 | 0.3703 | +2% | 47,973 / 48,054 | 1.0029 |
| Photo Studio Loft Hall | ReSTIR | 0.02245 | 0.02216 | −1% | 24,784 / 24,831 | 0.9999 |
| Photo Studio Loft Hall | Standard MIS | 0.02422 | 0.02447 | +1% | 30,203 / 30,720 | 1.0002 |
| Synthetic sky, Gaussian sun (σ 0.26°, peak 60,000, 2048×1024) | ReSTIR | 0.005134 | 0.005117 | −0% | 4,519 / 4,764 | 1.0003 |
| Synthetic sky, Gaussian sun | Standard MIS | 0.003113 | 0.003028 | −3% | 335 / 332 | 1.0000 |
| Synthetic sky, one-texel sun (60,000) | ReSTIR | 0.1658 | 0.1585 | −4% | 2,075 / 2,122 | 1.0015 |
| Synthetic sky, one-texel sun, 4,096-spp reference per build (below) | Standard MIS | 0.4089 | 0.3531 | −14% | 2,070 / 2,012 | 1.0003 |

- The three Poly Haven studio maps have no sharp sun, and the dilation does not change the error beyond the run-to-run spread (about ±7%). A sun a few texels wide gives no change either: its own texels already carry the weight.
- Only a sun one texel wide, the case the dilation targets, changes the error, and only the linear error, modestly. A first run (512-spp reference, the mean of both builds) showed the linear MSE falling by 55% and the tone-mapped MSE rising by 1,233%; that was an artefact of the small shared reference, whose own noise dominated the small tone-mapped error. Re-measured with a separate 4,096-spp reference per build (Standard MIS, three 64-sample runs each), against each build's own reference and against the other's:

  | Build | Reference | Linear MSE | Tone-mapped MSE | Outlier channels |
  | --- | --- | --- | --- | --- |
  | raw | raw | 0.4089 | 0.000645 | 2,070 |
  | raw | dilated | 0.4095 | 0.000651 | 2,032 |
  | dilated | raw | 0.3525 | 0.000644 | 2,079 |
  | dilated | dilated | 0.3531 | 0.000650 | 2,012 |

  The result does not depend on which reference is used: the dilation lowers the linear MSE by 14% (the bright outliers it spreads out) and leaves the tone-mapped MSE and the outlier count unchanged (±1%). The reference means differ by 0.03%. Under ReSTIR the one-texel-sun change is −4%, inside the spread.
- The two builds' reference means agree within 0.3%, as the unbiased estimate requires .
- The Poly Haven maps are local (`Examples/HDRI`, not in the repository); the synthetic maps were generated for the measurement and are not kept.

# Emitter and environment light selection — November 25, 2026 (not adopted)

Imported scenes with both emitter triangles and an environment or sun send half their light samples to each (`imported_light_probability`). A branch replaced the half by the emitters' estimated share of the light (`MUTRACER2026`): their flux, π × Σ area × selection weight, against the environment's flux through the scene's bounding sphere, πR² × (brightness × the luminance integral over the sphere + the sun's irradiance), clamped to [0.1, 0.9], passed in a new `Uniforms` field that every pdf of both strategies read. Apple M4, 16 GB, macOS 27; every imported README shot with emitters and a sky, plus Bistro exterior with its lamps on (emission × 1 and × 60, the twilight sky); 320×180, preview scale 1, each shot's own strategy and transport (ReSTIR PT, spectral); linear and tone-mapped (x / (1 + x)) MSE of 32 accumulated frames against a 512-frame reference at 0.5, mean of 3 sequences, times the median GPU frame time, as a ratio to 0.5 (below 1 is better). Mean radiance agreed with 0.5 within 1% everywhere (spectral fireflies), as any share in (0, 1) must.

| Scene | Power estimate | 0.1 | 0.25 | 0.75 | 0.9 | At the estimate |
| --- | --- | --- | --- | --- | --- | --- |
| Newton Series | 0.10 | 1.27 / 1.44 | 1.06 / 1.15 | 0.95 / 0.91 | 0.96 / 0.89 | 1.26 / 1.44 |
| Lamp Spectra | 0.10 | 4.92 / 2.82 | 2.21 / 1.62 | 0.79 / 0.72 | 2.20 / 0.61 | 11.2 / 2.78 |
| Lantern Arcade | 0.90 | 1.16 / 0.70 | 1.27 / 1.70 | 1.01 / 0.11 | 0.98 / 0.07 | 0.96 / 3.95 |
| Abbe Row | 0.10 | 0.96 / 8.10 | 1.00 / 29.7 | 1.01 / 1.17 | 1.03 / 1.45 | 0.95 / 65.4 |
| San Miguel | 0.10 | 1.06 / 1.06 | 1.01 / 1.02 | 1.07 / 1.08 | 1.40 / 1.39 | 1.15 / 1.15 |
| Bistro interior | 0.35 | 0.91 / 1.47 | 0.81 / 1.14 | 0.99 / 0.94 | 1.23 / 0.91 | 0.92 / 1.10 |
| Bedroom | 0.56 | 0.69 / 0.68 | 0.73 / 0.75 | 1.44 / 1.39 | 1.75 / 1.62 | 1.06 / 1.05 |
| Fireplace Room | 0.17 | 1.03 / 1.18 | 1.01 / 1.10 | 0.97 / 0.97 | 0.95 / 0.94 | 1.03 / 1.13 |
| Living Room | 0.14 | 1.37 / 1.42 | 1.14 / 1.17 | 0.92 / 0.91 | 0.92 / 0.87 | 1.34 / 1.33 |
| Bistro exterior, lamps × 1 | 0.10 | 1.17 / 0.89 | 1.59 / 0.98 | 1.52 / 1.20 | 2.01 / 1.49 | 0.98 / 0.89 |
| Bistro exterior, lamps × 60 | 0.13 | 1.08 / 1.62 | 0.94 / 1.17 | 0.81 / 0.92 | 1.03 / 0.96 | 0.94 / 1.45 |

Equal-time ratio to 0.5, linear / tone-mapped. The power estimate is the share the branch computed; its column repeats the run at that share.

- At the estimate, tone-mapped error was higher than with the even split in 10 of 11 scenes (lower only in Bistro exterior with its lamps × 1, 0.89); linear error was higher in 6, up to 11× (Lamp Spectra), and at most 8% lower in the other 5. It points the wrong way in most rooms and studio scenes: πR² counts sky that walls and large ground planes keep from the receivers, and the sky's light is also found by BSDF sampling, while small emitters are found almost only by light samples. The best fixed share differs by scene (0.1 in the Bedroom, 0.75–0.9 in Lamp Spectra, Living Room and Newton Series, 0.25–0.5 in San Miguel) and no power ratio, with or without the scene's area, ranks them correctly; MuTracer's own units (the environment's luminance integral against luminance × π × area) would give 0.9 in the Bedroom and Bistro exterior, the two scenes where 0.9 is worst.
- Single tone-mapped entries such as Abbe Row's 29.7 and Lantern Arcade's 0.07 against 3.95 at the same share come from a few spectral fireflies in 32 frames; the conclusion rests on the consistent rows.
- `imported_light_probability` keeps 0.5, and the sun keeps its 0.60 share of the environment's samples (not measured). An estimate from the image itself, like `caustic_source_share`'s count of what each source has added, would need the light each strategy contributes in every shading pass and was not tried.
- Scripts: a variant of `scripts/measure_light_sampling.py` that overrides the share (not in the repository).
# MaterialX interpreter register file — November 25, 2026 (not adopted)

The GPU MaterialX interpreter (`resolve_materialx`, and `material_cut` in the cutout traversal) keeps one `float4` per instruction in `float4 values[64]` (plus `float2 densities[64]`), indexed at run time. MuTracer allocates its graph registers by liveness from a budget of 16 (MuTracer's `docs/technical/material-graph-codegen.md`), so the plan (item 2.1 of the MuTracer comparison) was to do the same and shrink these arrays. Measured on the Apple M4 (16 GB), macOS 27.2.1, Swift 6.4, against `866c176`; raw reports in [`PERFORMANCE-materialx-registers-raw.txt`](PERFORMANCE-materialx-registers-raw.txt).

**Slots needed.** A liveness allocation over the 337 MaterialX programs of the examples and the downloaded reference scenes (ASWF Standard Shader Ball, the Bistro exterior, nine Bitterli scenes) needs at most 15 slots, 11 or more because the surface outputs stay live to the end; reading constant outputs from their instruction instead brings it to 1–6.

**Cost of smaller arrays.** `tests/benchmark.py` gained two MaterialX scenarios: *MaterialX cutout leaves over Paint.mtlx* (400 leaf quads with an image colour and an image `geometry_opacity`, over a floor of `Examples/MaterialX/Paint.mtlx`) and *ASWF Standard Shader Ball* (when `scripts/fetch_reference_scene.py` has downloaded it). Every program in them has at most 16 instructions, so `main` with the two arrays cut to 16 entries (indices masked with `& 15`) renders the same images and has the access pattern of a 16-slot register file. `VIBE_LIGHT_TRANSPORT=rgb VIBE_ACCELERATION=flat python3 tests/benchmark.py --baseline <that main.swift> --rounds 3 --frames 12 --output-tolerance 0.005`, median GPU ms per frame, 640×480 (mean radiance within 1e-5 relative on the MaterialX scenarios and the procedural scenes, 0.15% on the imported sphere):

| Scenario | MetalFX | 64 entries (`main`) | 16 entries | Change |
| --- | --- | ---: | ---: | ---: |
| ASWF Standard Shader Ball | off | 234.03 | 400.94 | +71% |
| ASWF Standard Shader Ball | on | 267.11 | 355.93 | +33% |
| MaterialX cutout leaves over Paint.mtlx | off | 101.34 | 116.45 | +15% |
| MaterialX cutout leaves over Paint.mtlx | on | 106.59 | 122.21 | +15% |
| Default Pavilion | off | 39.60 | 47.81 | +21% |
| Cornell box | off | 14.41 | 21.16 | +47% |
| Imported mesh (8,130 triangles) | off | 30.02 | 41.26 | +37% |
| Instanced scene graph | off | 72.34 | 89.34 | +24% |

Every scenario got slower, including those without any MaterialX material, so the cost is not the interpreter's work: with 16 entries the compiler apparently keeps the arrays in registers, which raises the register footprint of the whole shading kernel, while the 64-entry arrays stay in stack memory, where the interpreter's few live values are cheap. Neither Xcode's GPU counters nor the Metal compiler's register statistics were collected to confirm this.

**Compiler failures.** The full change (liveness slots chosen at upload, opcode and destination slot packed in `code.x`, constant outputs read from their instruction, `MATERIALX_REGISTERS` 16) also made the Metal compiler fail with an internal compiler error (`AGXMetalG16G_B0` code 3) on the mesh `shading_kernel`, RGB or spectral depending on small details, for array sizes 8, 16 and 32, with `material_cut` or `resolve_materialx` inlined or not; the masked 16-entry `main` above also fails in the spectral mesh library, which is why its timings are RGB only. `main` with 64 entries compiles.

**Result:** the arrays stay at 64 entries. Earlier evidence agrees: replacing the whole interpreter with constants took 34.0 s against 34.8 s (−2%) for the Fireplace and Living Rooms ("Where a bounce's time goes", Mitsuba 3 at equal settings, November 5). Any further work on the interpreter's cost should start from a GPU counter profile of the shading kernel's register use rather than from the arrays' size.

# GPU load limit — November 15, 2026

**Render › Limit GPU Load** (`PathTracerRenderer.gpuLoadLimit`, 0.9 when on) leaves a tenth of the GPU's time free. `scripts/measure_gpu_load.py` on the Apple M4 (16 GB, macOS 27): a second command queue copies a 2560×1600 texture 60 times a second, a stand-in for another GPU client such as the window server, and its commit-to-completion latency is recorded while the app renders (idle: 2–5 ms median). Viewport: a simulated 60 Hz display on a 1280×800 drawable, camera still, 6 s. Export: raw 1920×1080 through `StudioController.startExport`.

| Case | GPU time per frame | Limit off | Limit on | Other client's wait, off (median / max) | on (median / max) |
| --- | --- | --- | --- | --- | --- |
| Cornell Box, Standard MIS, viewport 640×400 | 14 ms | 60.0 samples/s | 60.0 samples/s | 14 / 15 ms | 14 / 15 ms |
| Cornell Box, Standard MIS, viewport 1280×800 | 40 ms | 21.8 samples/s | 19.8 samples/s | 22 / 44 ms | 13 / 31 ms |
| Cornell Box, Standard MIS, export, 96 samples | 93 ms per sample | 8.2 s | 9.0 s | 34 / 66 ms | 33 / 67 ms |
| Architectural Pavilion, ReSTIR, viewport 640×400 | 40 ms | 25.8 samples/s | 22.5 samples/s | 18 / 38 ms | 13 / 38 ms |
| Architectural Pavilion, ReSTIR, viewport 1280×800 | 148 ms | 4.3 samples/s | 6.0 samples/s | 887 / 1,602 ms | 50 / 132 ms |
| Architectural Pavilion, ReSTIR, export, 32 samples | 0.3 s per sample | 9.7 s | 10.7 s | 1,002 / 1,379 ms | 96 / 228 ms |

- Frames submitted back to back starve the other client once a frame takes a few display refreshes: it waited about a second behind the Pavilion's 0.15–0.3 s frames, three or more of them. With a tenth of the time left free after each frame it waits one frame at most.
- The cost is the idle share: GPU-bound renders take about a tenth longer (exports 10%, viewports 9–13%). A view that already finishes its frame within a display refresh (Cornell at 640×400) is unchanged. The Pavilion's full-resolution viewport was faster with the limit in this run (6.0 against 4.3 samples/s), which is not explained.
- What remains is the frame in progress: the other client still waits up to one sample (0.1–0.2 s for the Pavilion at 1920×1080). A larger idle share does not shorten that: in a first experiment (not in the script: the export loop with one batch in flight and a pause after each), a pause of 20% of the batch gave the same waits as 10% (Pavilion 80 / 227 ms against 95 / 228 ms), and one batch in flight without a pause was as slow as two (932 / 1,227 ms). Shorter units of GPU work would shorten it: a 640×360 Cornell export, 9 ms per sample, kept the other client's wait under 11 ms even with eleven samples in one command buffer, so the GPU appears to switch clients between a command buffer's passes.

# Caustic light tracing — November 9, 2026 (re-measured November 10)

Cornell Box 2026 (`CORNELLBOX2026`), its `camera_caustics` view at 480×270 (the showcase driver, `--scale 0.25`), spectral transport, Standard MIS, the mirrored environment; Apple M4, 16 GB, macOS 27; raw OpenEXR exports. Reference: light tracing at 4,096 spp (710 s, unbiased like both estimators compared; `tests/Fix_caustics.swift`). Relative MSE of luminance, (x − r)² / (r² + 0.01), at 256 spp; efficiency is the inverse of MSE × time.

| Region | Path tracing (38 s) | + light tracing, 2²⁰ paths per sample (55 s) | Equal-time efficiency |
| --- | --- | --- | --- |
| Whole image | 0.365 | 0.181 | 1.39× |
| Lower 60% (the floor and its caustics) | 0.498 | 0.216 | 1.59× |
| Upper 40% (glass block, ribbon, wall) | 0.164 | 0.127 | 0.89× |

- November 10: light paths also start from the environment, in a share that follows each source's contribution (`caustic_source_share`). Light tracing now costs 45% more time per sample than path tracing (29% on November 9, at 45 s against 35 s, before the environment paths, the guide and the photon features were added to the light-path kernel); the floor's equal-time gain fell from 1.82× to 1.59×. With lamp paths only the same build took 61 s and the floor's error was 0.229, so the environment paths are cheaper than the lamp's and help. Starting each source's paths in a non-inlined function did not help (59 s).
- Most lamp paths end on the pendant's fins before reaching the glass; emission guiding does not change that here (below).
- Counting rougher glossy surfaces as caustic-forming (`CAUSTIC_ROUGHNESS` 0.4 instead of 0.1, which adds the anodized ribbon) left the floor's error unchanged (0.210 against 0.213), so the cutoff stays at 0.1.
- The floor keeps a fine sparkle even in the 4,096-spp reference, light the path tracer still reaches only by chance; the ceramic glaze's sharp reflection of the 12 mm emitter (a dielectric, so not caustic-forming under the material-level rule) is the likely source, not yet isolated.

# Emission guiding — November 10, 2026

Light tracing's noise alone, from two renders that differ only in the light paths' random numbers (the camera paths repeat theirs, so their noise cancels in the difference): relative MSE between the pair, spectral, Standard MIS, 2²⁰ light paths per sample, guided against unguided light tracing (docs/CAUSTICS_DESIGN.md §5). Training on 1 path or photon in 16 rather than all of them did not change the time (98 s against 82 s with every path training, on a weaker guide), so the cost is the guided paths' own work, not the atomic adds.

| Scene | Unguided | Guided | Observation |
| --- | --- | --- | --- |
| Glass of Water (`BITTERLI2016`), 640×360, 128 spp | lower 60%: 0.098, 27 s | 0.0225, 98 s | 4.4× less noise per sample; guided paths reach the glass and bounce through it where unguided ones mostly end after one ray, so each sample takes 3.6 times as long. |
| Cornell Box 2026 `camera_caustics`, 480×270, 256 spp | lower 60%: 0.0277, 55 s | 0.0276, 88 s | No change: the slats between the emitter and the glass are finer than the guide's 3.5° cells. |

At equal time guiding does not win in either scene with a fixed path count, so it is a choice (*guided*) rather than the default.

# Spectral safe math — November 10, 2026

Compiling both spectral libraries with `MTLMathMode.safe` instead of `.relaxed` (the only modes besides `.fast` with which `volume_path` can record caustic photon requests without crashing the Metal backend compiler): Cornell Box 2026 `camera_front` 960×540, 96 spp, 22 s → 25 s; Water Caustic 512×512, 128 spp, 28 s → 32 s (12–14%). Only the spectral `shading_kernel` used for photons in scenes with media is therefore compiled with safe math (docs/CAUSTICS_DESIGN.md §6). Cornell Box 2026 `camera_front` at 960×540 and 512 spp: light tracing 168 s, light tracing and photons through its absorbing glass 209 s.

## Bitterli caustic scenes at equal time — November 9, 2026

Four `BITTERLI2016` scenes converted with `scripts/mitsuba_to_usd.py` (the converter, removed on 2026-11-12), half resolution, each scene's Mitsuba path depth, Standard MIS on every side, spectral transport, no denoiser; visual comparison at about equal time (the light-traced side had the shorter time where they differ).

| Scene | Path tracing | + light tracing | + light tracing and photons | Observation |
| --- | --- | --- | --- | --- |
| Water Caustic (5 mm light, water volume) | 256 spp, 62 s | 170 spp, 69 s | 128 spp, 68 s | Path tracing and light tracing leave the region seen through the water nearly black (light tracing adds the ceiling's reflected caustics); photons, gathered at up to two receivers per pixel, render the caustic web on the walls and boxes and its interreflection. At 1,024 spp (449 s, spectral photons at shared wavelengths, November 10) the mean luminance of each tenth of the image height is 0.89 to 1.10 times that of Bitterli's Tungsten EXR (0.99 on average, leaving out the top tenth, which holds the lamp). |
| Veach Bidir Room (light in a glass egg) | 256 spp, 31 s | 205 spp, 30 s | — | Walls and ceiling visibly less grainy with light tracing. |
| Glass of Water (large area light) | 256 spp, 35 s | 170 spp, 30 s | — | Little difference. |
| Little Lamp | 256 spp, 21 s | 170 spp, 16 s | — | No visible difference: the converter skipped its emitting sphere, and its caustics are slight. |

# Mitsuba 3 at equal settings — November 5, 2026

Apple M4, 16 GB, macOS 27. Bitterli's Mitsuba 3 versions (`BITTERLI2016`) of the Grey & White Room (the Fireplace Room, sky map `Sky 19.exr` turned 90°) and the White Room (the Living Room, four area lights), each rendered as the same scene by both renderers: Mitsuba 3.9.1 (`metal_ad_rgb`) from the XML, the app from `scripts/mitsuba_to_usd.py`'s USD (the converter, removed on 2026-11-12) through `scripts/render_showcase.py` (raw EXR export, Standard MIS, RGB transport, no denoiser). 640×360, 256 spp, path depth 64 and 32 (Mitsuba `max_depth` 65 and 33, the scenes' own). Mitsuba times are the median of three `mi.render` calls after a 1-spp warm-up (kernels compiled, scene loaded); the app's are its export wall time in whole seconds (scene restored, export set-up included). Noise is the luminance MSE weighted by 1/(L_ref² + 0.01), against each renderer's own reference (Mitsuba 16,384 spp `volpath`; the app 2,048 spp, corrected by 8/7 for its 256 samples being the reference's first 256: repeated renders are bit-identical). Bias is the app's 2,048-spp image against Mitsuba's reference.

| Scene | Mitsuba `volpath` | Mitsuba `path` | App | Noise at 256 spp, Mitsuba tent / box / app | Mitsuba time to the app's noise, tent (box) | Mean ratio | 8×8-block ratio, 5–50–95th percentile |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Fireplace Room (sky) | 4.7 s (12.4 M samples/s) | 4.0 s | 29 s (2.0 M/s) | 1.40e-2 / 3.04e-2 / 3.09e-2 | 2.2 s (about 4.7 s, 6× less than the app) | 1.000 | 0.963–1.000–1.033 |
| Living Room (area lights) | 10.1 s (5.8 M/s) | 4.2 s | 31–36 s (1.6–1.9 M/s) | 5.81e-3 / 1.32e-2 / 1.27e-2 | 4.6 s (about 10 s, 3× less) | 0.993 | 0.948–0.991–1.010 |

- The noise gap is the pixel filter, not the estimator. Bitterli's films use Mitsuba's `tent` reconstruction filter (radius 1 pixel), which spreads each sample over 2×2 pixels: (Σw)²/Σw² = 4 × (3/4)² = 2.25 effective samples per pixel per sample, at the cost of sharpness. With a `box` filter like the app's, Mitsuba's noise at 256 spp is 3.04e-2 and 1.32e-2 (two-seed estimate; the tent estimate 1.36e-2 matches its reference-based 1.40e-2), equal to the app's 3.09e-2 and 1.27e-2. Compare with the box filter, or the tent's 2.25× noise reduction as its own advantage.
- Throughput is 3–6× lower than `volpath` (6–7× lower than `path`, which renders `mask` reflections at opacity², see `MITSUBA3`). The app's imported-scene defaults (ReSTIR PT, spectral) took 72 and 76 s for the same 256 spp. Path depth 1, 2, 4, 8 and full took 2, 7, 18, 26, 31 s in the Fireplace Room (Mitsuba 0.68, 1.42, 3.22, 4.55, 4.86 s), so the gap is per bounce (about 6×), not per frame; 1280×720 at 64 spp was 16% faster per sample than 640×360, so dispatch tails are minor.
- Where a bounce's time goes, from shader variants built only for this measurement (depth 2, where roulette never ends a path, 1,024 spp, both scenes, two rounds; other GPU work was running, so times vary by about ±15%): baseline 34.8 s; the Adobe OpenPBR BSDF replaced by Lambert 25.0 s (−28%); the MaterialX graph interpreter replaced by constants 34.0 s (no change alone), 19.8 s (−43%) together with Lambert; cutout traversal off as well (every ray otherwise takes the `intersection_query` path, because the Fireplace Room's leaves and the Living Room's lampshade and blinds are cutouts) 16.5 s against 33 s for that run's baseline; no next-event estimation 18.8 s (−46%). Mitsuba renders the same depth and samples in about 6.2 s. Costs that vanish alone but add up together point at the shading kernel's size and register footprint rather than its arithmetic; the cutout-off variant with the full OpenPBR BSDF crashed the Metal compiler (internal compiler error). Mitsuba compiles one kernel for this scene's own BSDFs (Dr.Jit) and traces masks as BSDF events with closest-hit rays.
- Bias: the sky is placed as in Mitsuba (dome rotation, `OPENUSD`), and the Living Room agrees to within 5% outside noise once its `specular_transmittance 0` TV screen converts as a black reflector. In the Fireplace Room the plants left and right of the fireplace, with the wall and floor behind them, were 22–44% brighter in the app at 256 and 2,048 spp alike (the room has no window glass: its `dielectric` is the bottle and glasses on the table). Bisected with variants of the XML (`BITTERLI2016`): without the four `Leaves` shapes the boxes measured 0.991 and 1.004; with only the leaves flattened to grey they matched. Bounce rays read the leaves' colour map at coarse mips, which average in the white that `leaf.png` holds outside `leaf_mask.png`, while the mask is read at mip 0; cutout materials now read their images at mip 0 too (`RAYCONES2021`; `tests/Fix_accel.swift`, cutout colour). Fireplace Room, app at 2,048 spp against Mitsuba's reference, before → after:

  | Region (640×360 pixels) | Before | After |
  | --- | --- | --- |
  | Left plant, wall and floor (y 200–280, x 48–136) | 1.317 | 0.996 |
  | Right plant (y 208–248, x 224–256) | 1.219 | 0.996 |
  | Ceiling (y 0–48, x 184–296) | 1.031 | 0.998 |
  | 8×8 blocks more than 10% bright | 152 of 2,919 | 9 |

  At 256 spp the two plant boxes measure 0.998 and 1.004 (the app's defaults, ReSTIR PT and spectral: 0.991 and 0.975, from 1.311 and 1.196); the app's noise (2.96e-2 → 2.93e-2 by the same measure on both images) and its time (26 s) are unchanged. The fix uncovers a residual at the left window's reveal (y 120–184, x 120–136; `roughplastic` panelling): 0.967 at 2,048 spp and 0.961 at 256, where the plants' excess light had made it 1.02. It is within the rough-plastic difference recorded in `BITTERLI2016` (2026-10-21 probes at alpha 0.1–0.3: 0.955–0.997).

# Light tree — November 4, 2026

`python3 scripts/measure_light_sampling.py --sequences 4` (Apple M4, 16 GB, macOS 27; `LightSampling`, [docs/LIGHT_TREE_DESIGN.md](../docs/LIGHT_TREE_DESIGN.md)). Every imported README shot at 320×180, preview scale 1, its own strategy and render modes (ReSTIR PT, spectral): linear MSE of 64 accumulated frames against the average of a 1,024-frame power reference and a 1,024-frame light-tree reference, mean of 4 sequences per selection, alternating; median GPU frame time; equal time = tree MSE × time / (power MSE × time). Emitters counts the emitter triangles; tree nodes 0 is power sampling (no emitters, or the build keeps them all in one leaf).

| Scene | Emitters | Tree nodes | MSE power | MSE tree | Tone-mapped | Power ms | Tree ms | Equal time |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Newton's Colour Series | 2 | 0 | 1.584e-4 | 1.577e-4 (−0%) | +1% | 47.36 | 48.22 | 1.01 |
| Tyndall Tank | 8 | 15 | 2.329e-3 | 2.069e-3 (−11%) | +103%* | 32.06 | 30.67 | 0.85 |
| Lamp Spectra | 40 | 79 | 3.015e-3 | 9.891e-4 (−67%) | −63% | 30.89 | 30.41 | 0.32 |
| Abbe Row | 1,520 | 655 | 0.3132 | 0.3195 (+2%) | +1007%* | 56.72 | 56.79 | 1.02 |
| Shader Ball loft | 10 | 9 | 1.614e-3 | 1.475e-3 (−9%) | −8% | 59.07 | 60.05 | 0.93 |
| Bistro exterior | 0 | 0 | 1.307e-4 | 1.459e-4 (+12%)† | +3% | 93.26 | 92.70 | 1.11† |
| Sponza | 0 | 0 | 8.583e-5 | 8.426e-5 (−2%) | +1% | 44.19 | 44.16 | 0.98 |
| San Miguel | 4,032 | 3,751 | 4.045e-5 | 4.032e-5 (−0%) | −0% | 86.25 | 90.92 | 1.05 |
| Bistro interior | 37,436 | 41,339 | 2.267e-3 | 1.941e-3 (−14%) | −35% | 68.99 | 74.49 | 0.92 |

\* Rare fireflies dominate the tone-mapped MSE of these scenes and land in either selection. Over 12 sequences (`--only spectral-tyndall-tank spectral-abbe-row --sequences 12`) the tree has fewer pixel channels more than 0.1 off the reference in tone-mapped value (Tyndall Tank 20,097 against 21,164; Abbe Row 188,937 against 194,555), its tone-mapped MSE is −8% and −42%, and its equal time 0.84 and 0.97.
† No emitters: both selections run the same code, so ±12% is this measurement's sequence noise; differences of that size elsewhere are not significant.

**Lantern Arcade** (`Examples/Spectral/LanternArcade.usda`, made for this comparison: 416 lamps, 832 emitter triangles, 831 tree nodes; `--only spectral-lantern-arcade --sequences 4`, and `--strategy 1` for Standard MIS). The lamps are in view at radiance up to 1,400, so their anti-aliasing noise, the same with either selection, dominates the linear MSE; the tone-mapped MSE and the outlier count (pixel channels more than 0.1 off the reference in tone-mapped value, over all sequences) show the lit surfaces.

| Strategy | MSE power | MSE tree | Tone-mapped | Power ms | Tree ms | Tone-mapped equal time | Outliers power / tree | Mean tree / power |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ReSTIR (default) | 5.597 | 5.847 (+4%) | −46% | 23.41 | 21.56 | 0.50 | 145,090 / 68,165 | 1.0004 |
| Standard MIS | 6.414 | 6.371 (−1%) | −69% | 13.92 | 13.54 | 0.30 | 220,634 / 100,714 | 1.0000 |

The tree is also faster here, because it never chooses a lamp facing away from the point and so traces fewer shadow rays; exports measured 17 s for 59 spp with power sampling and 13 s for 64 spp with the tree at 960×540 (docs/images/light-tree-before-after.jpg). ReSTIR's resampling already recovers part of what a poor candidate distribution loses, so Standard MIS shows the tree's own effect.

**Bias:** the two 1,024-frame references' mean radiance agrees within 0.5% in every scene (Bistro interior 1.0047; Lamp Spectra 0.9955 with one earlier run's references, 0.9998 with 4,096-frame references, power's reference being the noisy one). `tests/Fix_light-tree.swift` checks both selections against a quadrature reference.

**Layout and leaves.** The first version stored 64-byte nodes with one emitter per leaf (always splitting, as pbrt does). Against it, the 32-byte nodes with leaves of up to eight emitters that gain nothing from splitting (`LightTree.maxLeaf`, `leafRatio` 0.75) and the walk's once-per-walk header lowered the tree's frame-time cost in San Miguel from +8% to +5% and in the Bistro interior from +10–11% to +8%, and halved its memory (Bistro interior: 4.7 to 1.7 MiB). Equal time with the first version, same setup with 3 sequences: Lamp Spectra 0.29, Bistro interior 0.83, Tyndall Tank 0.84, Shader Ball 0.95, San Miguel 1.10, Abbe Row 1.03. Run-to-run differences of 5–10% in the Bistro interior's equal time (0.83–0.92 over three runs) are within the noise noted above.

**Default:** `LightSampling.automatic` resolves to the light tree. It wins at equal time where lights are spread through the scene (Lamp Spectra 0.13–0.40 over four runs, Bistro interior 0.83–0.92, Tyndall Tank 0.84–0.85, Shader Ball 0.91–0.95), ties where there are few or no emitters and in Abbe Row (0.96–1.03), and loses about 5% in San Miguel, whose emitters gain nothing at the shaded points for +5% traversal time. The tree takes 32 B per node and 12 B per emitter for the leaf table (1.7 MiB for the Bistro interior) and a host build when the emitter list changes.

# Launch time — October 23, 2026

`xcrun swiftc -O -swift-version 6 scripts/measure_launch.swift -o build/measure_launch && build/measure_launch build/MetalVibeTracer.app [--cold]` (Apple M4, 16 GB, macOS 27.0.1). *Window* is the time from process launch until the app's window is on screen (CGWindowList); *ready* is when the renderer exists and a scene can be chosen (the `VIBE_LAUNCH shaders-ready` trace; 0.2.0 has no trace, its window appears only after every pipeline is compiled). *Cold* runs a bundle copy under a new bundle identifier, so the Metal compiler service has no cached library or pipeline (the first launch of a new build); the copy and its caches are deleted afterwards.

| Build | Caches | Window | Ready | Main thread while compiling |
| --- | --- | --- | --- | --- |
| 0.2.0 (`0293ffa`) | cold | 174 s, 293 s (two runs) | same | blocked ("not responding") |
| 0.2.0 | warm | 0.21–0.22 s (runs 2–3) | same | — |
| this change | cold | 0.97 s | 36.8 s | responsive, progress bar |
| this change | warm | 0.17–0.32 s (three runs) | 0.20–0.40 s | — |

0.2.0 compiled both scene libraries and all 41 pipelines one after another on the main thread before creating the window, then restored the autosave. This change opens the window on the empty start screen at once, compiles the two libraries and then the nine core pipelines concurrently on a background queue, and compiles the 32 optional ReSTIR PT, reservoir-splatting and stochastic-pairwise-MIS pipelines only when a mode needs them (ReSTIR PT is requested right after launch, in the background). The 0.2.0 cold runs varied with concurrent GPU and compiler load from other processes; the comment-only `OpenPBR.metal` change that misses only the library cache took 3.8 s to the window on 0.2.0. Raw output: `build/launch-baseline-cold.txt`, `build/launch-new-cold.txt` (not committed).

# Indexed documents and 10 M-triangle publishes — October 20, 2026

`python3 scripts/measure_mesh_memory.py 999698 9999392` (one welded grid asset built as `MeshGeometry`, 0.50 vertices per triangle; Apple M4, macOS 27.0.1):

| Triangles | Traversal | Document | GPU faces + vertices + BLAS | Hardware BLAS | GPU total | Publish |
| --- | --- | --- | --- | --- | --- | --- |
| 999,698 | software | 32.0 B | 16.0 + 16.0 + 32.2 | — | 64.2 B (61 MiB) | 0.11 s |
| 999,698 | hardware | 32.0 B | 16.0 + 16.0 + 32.2 | 86.1 | 150.3 B (143 MiB) | 0.19 s |
| 9,999,392 | software | 32.0 B | 16.0 + 16.0 + 28.3 | — | 60.3 B (575 MiB) | 1.07 s |
| 9,999,392 | hardware | 32.0 B | 16.0 + 16.0 + 28.3 | 86.1 | 146.4 B (1,396 MiB) | 2.31 s |

Publishing no longer welds (the document is already indexed), so 1 M-triangle publishes take 0.11 / 0.19 s instead of 0.28 / 0.36 s.

# 1,024-slot material table — October 20, 2026

Phase 2 of `docs/SCENE_STORAGE_DESIGN.md` against `main` (`ec31256`), Apple M4, export path, raw EXR, two alternating rounds: ASWF Shader Ball (960×720, 256 spp, ReSTIR PT and spectral defaults) 195 / 191 s on `main` and 193 / 189 s with the larger argument buffer and the settings buffer; built-in Pavilion (960×540, 256 spp) 16 / 15 s and 15 / 15 s. Both images are byte-identical to `main`.

# Indexed mesh storage — October 20, 2026

`python3 scripts/measure_mesh_memory.py 999698` (production `MaterialLibrary.setMesh` of one 999,698-triangle welded grid asset, 501,264 vertices; Apple M4, macOS 27.0.1). Resident `meshBytes` per triangle:

| Traversal | Faces | Vertices | BLAS nodes | Hardware BLAS | Total | Publish |
| --- | --- | --- | --- | --- | --- | --- |
| Software two-level | 16.0 | 16.0 | 32.2 | — | 64.2 B (61 MiB) | 0.28 s |
| Hardware | 16.0 | 16.0 | 32.2 | 86.1 | 150.3 B (143 MiB) | 0.36 s |

The previous layout stored 128 B per triangle plus the BLAS nodes in the same buffer (about 160 B in software, 246 B with hardware traversal). Renders are byte-identical to the previous layout (Shader Ball raw EXR, MIS/RGB and ReSTIR PT/spectral).

# Hardware acceleration-structure layouts — October 20, 2026

Apple M4, macOS 27.0.1. `xcrun swiftc -O -swift-version 6 scripts/measure_acceleration.swift -o build/measure_acceleration && build/measure_acceleration 1000000 10000000`. The fixture is a welded displaced grid; each case builds and compacts one primitive structure. Throughput is closest-hit rays with random origins and directions inside the grid's box (4 M rays, best of three passes).

| BLAS input | Shared-edge leaks | B/triangle (compacted) | 10 M build + compaction | 10 M Mrays/s |
| --- | --- | --- | --- | --- |
| `MeshTriangle` records (production) | 0 | 86.1 | 0.92 s | 379 |
| Unwelded `float3` + identity indices | 0 | 86.1 | 0.90 s | 378 |
| Unwelded `float3`, no indices | 25 / 29,196 | 45.0 (44.2 with `MinimizeMemory`) | 0.46 s | 449 |
| Welded `float3` + indices | 25 / 29,196 | 45.0 | 0.40 s | 446 |

`PreferFastIntersection` and `MinimizeMemory` change neither leaks nor watertight sizes. The 1 M-triangle throughput runs were disturbed by another GPU job (282–1,151 Mrays/s across repeats) and are not reported. Leak counts are identical across all three usage flags.

# Dispersion sampling — October 4, 2026

`DispersionSampling` (`REFERENCES.md` "October 4 dispersion sampling", `HERO2014`, `CMIS2020`; [docs/SPECTRAL_DESIGN.md](../docs/SPECTRAL_DESIGN.md) §13) against the earlier hero-wavelength termination. Setup: Apple M4, spectral transport, Cornell glass & mirror (scene 3) with the glass sphere (slot 5) as smooth legacy dielectric or rough OpenPBR glass (IOR 1.52), OpenPBR dispersion 1 (Abbe 20) or 0.5 (Abbe 40), and a prism (imported mesh, scene 6). 240×180, MIS strategy, 64 frames with the Z++ sampler, against a 2,048-frame reference rendered with PCG (independent numbers) by spectral MIS with splitting. Linear MSE over the image (and over the glass and mirror pixels). Scratch drivers through the production `renderFrame` path; the shaders measured equal the committed ones except the spectral MIS overlap gate, which the sweep varied (the committed gate, 0.25, disables spectral MIS exactly where the sweep found no gain: the roughness 0.03–0.05 rows).

## Equal sample count (MSE relative to the hero termination)

| Glass | Spectral MIS | Splitting | Both |
| --- | ---: | ---: | ---: |
| Smooth, Abbe 20 | 1.000 | 0.966 (glass 0.76) | 0.966 |
| Smooth, Abbe 40 | 1.000 | 0.970 (glass 0.79) | 0.970 |
| Rough 0.05, Abbe 20 | 0.859 (glass 0.63) | 1.000 | 0.859 |
| Rough 0.05, Abbe 40 | 0.796 (glass 0.61) | 1.000 | 0.796 |
| Rough 0.1, Abbe 20 | 0.707 (glass 0.58) | 1.000 | 0.707 |
| Rough 0.1, Abbe 40 | 0.635 (glass 0.42) | 1.000 | 0.635 |
| Rough 0.2, Abbe 20 | 0.583 (glass 0.41) | 1.000 | 0.583 |
| Rough 0.2, Abbe 40 | 0.539 (glass 0.39) | 1.000 | 0.539 |
| Rough 0.4, Abbe 20 | 0.514 (glass 0.30) | 1.000 | 0.514 |
| Rough 0.4, Abbe 40 | 0.509 (glass 0.29) | 1.000 | 0.509 |
| Prism, roughness 0.15 | 0.430 (glass 0.44) | 1.000 | 0.430 |
| Prism, roughness 0.03 | 0.999 | 1.000 | 0.999 |

With the PCG sampler, splitting lowered the smooth Abbe 20 image error by 15% (glass pixels 66%); bounded splitting (one lane continued past the next scattering vertex) by 10%. Comparison strips (equal samples: hero, spectral MIS, gated variants, splitting, both, then the reference) were written to `build/checks/spectral-mis/` (scratch, not committed): spectral MIS visibly removes most of the coloured speckle on rough spheres and the prism while keeping their fringes; on smooth glass splitting mainly cleans the sphere itself.

## Mean radiance (bias)

Every mode's 64-frame mean agreed with the reference within about 2 tile-clustered standard errors per channel (±0.4–0.8%), and the hero-termination reference (1,024 frames, PCG) agreed with the spectral MIS + splitting reference within 0.13% (≤ 2.2 SE) in every configuration.

## Frame time and equal time — pending

Interleaved timing runs on the shared GPU were too noisy to rank the modes (per-round medians varied by up to 2× while other jobs ran), and the paired-ratio runs were stopped before completion. The full suite passed on the GPU on 2026-10-04 (179 PASS, `REFERENCES.md` "October 4 validation"), including spectral MIS weight balance (|sum − 1| ≤ 2.4e-7) and splitting on smooth glass (1.01× the hero error at 32×24, no gain reproduced). Still pending: frame-time cost of spectral MIS at rough dispersive vertices (four lobe preparations per vertex) and of splitting (up to four camera continuations), and equal-time MSE. Scenes without dispersion run the earlier code path (every mode renders identically, `tests/Fix_spectral-mis.swift`).

## Default

`DispersionSampling.automatic` resolves to hero termination (2026-10-04): the GPU suite's rough-glass fixture measured spectral MIS at about 4.1× the hero error (open issue; the development-time gains above are not reproduced), so spectral MIS and splitting are experimental and opt-in.

# Acceleration structure builds — October 4, 2026

Batched per-asset builds and instance-structure refits (`REFERENCES.md` `METALRT`, "Builds, compaction and refits"). Full suite on Apple M4 16 GB, macOS 27, `a4bce56`, without the Metal debug layer: 179 PASS, 0 FAIL. `tests/Fix_accel.swift` 6b: a publish built 3 structures in 3 command buffers (asset builds, compaction, instance structure). Instanced scene (7,988,480 rendered triangles from 199,712 stored, 320×240, MIS, depth 8): hardware traversal 4.25 ms per frame, build 47 ms, 46.8 MiB; software 7.41 ms, build 28 ms, 30.4 MiB; mean radiance 0.55424 against 0.55426. Refit time against a rebuild was not measured.

Spectral frame times in the same run (320×240, RGB/spectral): Cornell GI 20.1/18.1 ms, Pavilion GI 27.1/28.2 ms (+4%), Pavilion MIS 23.0/24.0 ms (+4%); the smaller relative cost than the 640×480 figures below is consistent with low-resolution runs, not a new measurement of the default.

# Spectral transport cost — October 3, 2026

Cost reductions of spectral light transport and the switch of **Light transport → Automatic** to spectral (`REFERENCES.md` "October 3 spectral transport cost", `SMITS1999`; [docs/SPECTRAL_DESIGN.md](../docs/SPECTRAL_DESIGN.md) §12). Setup as in the section below: Apple M4 (10-core GPU, 16 GB), macOS 27.0, scratch drivers through the production `renderFrame` path, 640×480, depth 16, Z++ sampler, medians of frames 5–12 over interleaved rounds. Each step was measured A/B: both shader versions compiled into one process under the same host code and interleaved with RGB, so that the ratio of one run is robust to other GPU work on the machine. The unedited figures are in [`PERFORMANCE-spectral-cost-raw.txt`](PERFORMANCE-spectral-cost-raw.txt).

## Where the time went

Per-pass GPU timestamps at `e4c9108` put the overhead in the path loops: pass 2 (+4.3 ms of +5.0 ms in the Cornell box, +10.8 of +12.7 ms in the Pavilion) and, on the imported sphere with unified ReSTIR PT, the initial paths (+60%) and paired shifts (+135%) in a grey scene that converts no colour. Ablations that only remove work (a cheaper atan, constant phases, no conversion) changed frame time within noise, while keeping anything more per path made frames slower. The cost was live per-path state, not arithmetic.

## Steps (change in spectral frame time, B against A)

| Step | Cornell GI | Cornell glass | Pavilion MIS | Pavilion GI | Coated floor | UV sphere, unified PT |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| 1. Wavelength data read back from u (λ, 1/(4p), CMFs) | −3.8% | −1.7% | −3.8% | −5.2% | 0.0% | −13.7% |
| … and the phase per 1 nm bin, hero derived (commit 1) | −4.2% | −3.6% | +0.2% | +0.3% | −1.2% | −5.1% |
| 2. Linear emission basis (commit 2) | +1.8% | −1.2% | −4.6% | −10.4% | −7.7% | −5.4% |
| Steps 1 + 2 against `e4c9108` | −7.7% | −11.7% | −2.5% | −15.5% | −7.3% | −22.2% |

Tried and not kept (B/A in the same order): the albedo converted once per vertex into `Material`, +1 to +9%; a host-solved palette of the scene's constant colours, +0 to +9% (with the grid fallback not even compiled, −6 to +3%); one out-of-line conversion, within noise; an out-of-line OpenPBR preparation, 1.3–4× slower. Per-texel moment textures were not built, since conversion work is not where the time goes. A single OpenPBR evaluation for all four lanes cannot be exact with the unmodified upstream BSDF (§12 of the design); its upper bound, skipping the lane-3 preparation with incorrect output, is −7% to −10% in the three Pavilion scenarios and none elsewhere. Separate spectral kernels already existed (`VIBE_SPECTRAL` libraries).

## Result

| Scene, strategy | RGB | Spectral | Change | At `e4c9108` |
| --- | ---: | ---: | ---: | ---: |
| Cornell, ReSTIR GI | 13.14 ms | 16.89 ms | +28.5% | +42.3% |
| Cornell glass & mirror, ReSTIR GI | 13.83 ms | 17.67 ms | +27.8% | +43.9% |
| Pavilion, MIS | 23.75 ms | 30.08 ms | +26.6% | +39.6% |
| Pavilion, ReSTIR GI | 28.36 ms | 38.38 ms | +35.3% | +55.3% |
| Pavilion, coated floor, ReSTIR GI | 35.78 ms | 48.15 ms | +34.6% | +61.4% |
| Imported UV sphere, unified ReSTIR PT | 14.16 ms | 17.81 ms | +25.8% | +68.8% |

The last column is the same driver run on `e4c9108` earlier the same day (the October 3 integration table below measured +34% to +71% in another run). Per pass: Cornell +0.4 ms (pass 1) and +2.8 ms (pass 2); Pavilion +1.4 and +8.2 ms; the imported sphere's ReSTIR PT initial paths +2.0 ms and paired shifts +1.5 ms (were +3.3 and +5.6 ms).

Linear MSE of 64 frames at 160×120 against a 2,048-frame MIS reference of the same transport, mean of 3 sequences; equal-time ratio = spectral MSE × time / (RGB MSE × time):

| Scene | MSE RGB | MSE spectral | Equal samples | Frame time | Equal time |
| --- | ---: | ---: | ---: | ---: | ---: |
| Cornell | 3.630e-4 | 3.894e-4 | ×1.07 | +26% | ×1.35 |
| Cornell glass & mirror | 4.876e-3 | 5.132e-3 | ×1.05 | +28% | ×1.34 |
| Pavilion | 0.2436 | 0.2764 | ×1.13 | +35% | ×1.53 |
| Pavilion, coated floor | 0.3225 | 0.3436 | ×1.07 | +32% | ×1.41 |
| Imported UV sphere | 5.275e-4 | 6.485e-4 | ×1.23 | +25% | ×1.54 |

Spectral transport now costs 25–35% more frame time, within Peters' 2–36% on an RTX 5070 Ti, and 1.34–1.54 times RGB's time to equal error in these RGB-defined scenes (1.15–1.71 before). `tests/Fix_spectral.swift` prints its own 320×240 frame times.

## Default and visual checks

Automatic now resolves to spectral for every scene: at this cost it renders presets, dispersion and thin film, and saturated interreflections without RGB's error, and RGB-lit scenes look the same. Converged side-by-side renders (240×180, 1,024 frames, default strategy; the shader ball 512) of the six built-in scenes, the imported sphere, the ASWF Standard Shader Ball, saturated sRGB texture stripes (direct light and full paths), MetalFX output (8 frames) and single 1-spp frames, the five light presets in the Cornell box, an A sun in the Pavilion, dispersion (Abbe 20) and a 450 nm thin film were inspected; the PNGs are scratch output in `build/checks/spectral-default/` (RGB, spectral, |difference| × 8). Mean spectral / RGB − 1 (R, G, B): Pavilion −2.2%, −0.2%, −1.4% (the terracotta wall and gold cylinder's interreflections, as the October 3 references found); Cornell 0.0%, −0.5%, −0.9%; Cornell glass & mirror +0.1%, −0.6%, −0.8%; fog study +0.1%, −0.4%, −0.5%; ring −0.2%, 0.0%, −0.2%; Veach MIS (grey) and the grey sphere within 0.04%; the shader ball −0.3%, +0.1%, −0.3%; saturated stripes on direct light within 0.04% (at most 6/255 per pixel). No pixel is non-finite; presentation clamps the expected out-of-gamut (negative) single samples. Sodium light renders near-monochrome orange, A warm, FL11 and LED-B3 tinted, E slightly warm; MetalFX output differs from RGB only by the same interreflection shift. Every check found nothing that needed RGB as the default.

The integration's grey-world offset (up to 0.3% per channel at 512 frames, 2–4 tile-clustered standard errors) is the Z++ sampler's correlated wavelength numbers, not bias: with PCG the transports agree within 0.03% at 512 and 2,048 frames, and with Z++ the offset falls to 0.04% at 2,048 frames. A single frame's image-wide chroma shift against RGB is 0.12% RMS with Z++ (0.31% with PCG), so the view does not flicker in colour.

## Equivalence against `main`

With `VIBE_LIGHT_TRANSPORT=rgb`, `tests/benchmark.py --baseline` (main at `6ed36c2`) `--output-tolerance 0` renders every procedural scenario with mean radiance identical to `main`; the scene-6 scenarios differ by the same amounts as at `e4c9108`, because the benchmark forces the baseline onto the flat BVH (see the Z++ section).

# Spectral light transport — October 3, 2026

Spectral transport (`REFERENCES.md` `PETERSBLOG2025`, `PETERS2019`, `FOURIERSRGB2019`, `HERO2014`, `CIEDATA`; `LightTransport.spectral`, **Light transport → Spectral**; [docs/SPECTRAL_DESIGN.md](../docs/SPECTRAL_DESIGN.md)) against RGB transport. Setup: Apple M4 (10-core GPU, 16 GB), macOS 27.0, source `6ed36c2` plus this change (uncommitted at measurement; the shaders measured equal the committed ones up to the near-grey shortcut of `spectral_lagrange`, which changed the grey-world means by less than 0.01%). Scratch drivers render through the production `renderFrame` path, path depth 16, the default Z++ sampler. The unedited figures are in [`PERFORMANCE-spectral-raw.txt`](PERFORMANCE-spectral-raw.txt).

## Frame time

Median GPU frame time at 640×480 (frames 5–12):

| Scene, strategy | RGB | Spectral | Change |
| --- | ---: | ---: | ---: |
| Cornell, ReSTIR GI | 12.56 ms | 17.96 ms | +43% |
| Cornell glass & mirror, ReSTIR GI | 13.41 ms | 18.95 ms | +41% |
| Pavilion, MIS | 23.27 ms | 31.21 ms | +34% |
| Pavilion, ReSTIR GI | 27.68 ms | 41.49 ms | +50% |
| Pavilion, coated floor, ReSTIR GI | 35.06 ms | 53.20 ms | +52% |
| Imported UV sphere, unified ReSTIR PT | 13.70 ms | 23.47 ms | +71% |

A second run (the equal-time table below) measured +6% to +48% for the same scenes, and `tests/Fix_spectral.swift` +13% to +44% at 320×240: the overhead is large everywhere, against Peters' 2–36% (≤ 0.3 ms) on an RTX 5070 Ti. Disabling parts in turn attributed it roughly to colour conversions at every vertex (≈ 30 points: the grid's eight loads and the bounded MESE per base colour, specular colour and emitter) and register pressure from float4 throughput and the second OpenPBR preparation (≈ 10 points). Caching the conversions per vertex or per kernel made frames 5–30% slower (more registers in the path loops) and was reverted; the host solves the area light's multipliers once per frame instead.

## Error at equal sample count and equal time

Linear MSE of 64 accumulated frames at 160×120 (default strategy: ReSTIR, the scene's default indirect reuse) against a 2,048-frame MIS reference of the same transport, mean of 3 independent sequences; equal-time ratio = spectral MSE × time / (RGB MSE × time):

| Scene | MSE RGB | MSE spectral | Equal samples | Frame time | Equal time |
| --- | ---: | ---: | ---: | ---: | ---: |
| Cornell | 2.461e-4 | 2.675e-4 | ×1.09 | +6% | ×1.15 |
| Cornell glass & mirror | 4.975e-3 | 5.358e-3 | ×1.08 | +32% | ×1.42 |
| Pavilion | 0.2289 | 0.2529 | ×1.10 | +48% | ×1.64 |
| Pavilion, coated floor | 0.3299 | 0.3346 | ×1.01 | +43% | ×1.45 |
| Imported UV sphere | 5.298e-4 | 6.550e-4 | ×1.24 | +38% | ×1.71 |

Four stratified, importance-sampled wavelengths add 1–24% colour noise per sample; with the frame time, spectral transport needs 1.15–1.71 times RGB's time for the same error in these RGB-defined scenes.

## Converged RGB against spectral

The two transports' 2,048-frame MIS references differ by what RGB gets wrong in interreflections of coloured surfaces (relative mean, RGB / spectral − 1, R, G, B): Cornell +1.2%, +0.3%, +1.0%; Cornell glass & mirror +1.8%, +0.2%, +0.7%; Pavilion +3.0%, −0.4%, +1.5% (coated floor the same); imported UV sphere (grey) −0.1%, +0.1%, 0.0%. In a grey world (grey OpenPBR room, white light) the transports agree within 0.3% of the mean, 2–4 tile-clustered standard errors (`tests/Fix_spectral.swift`), and six test colours rendered on a wall round-trip within 0.05 8-bit steps beyond three standard errors. The light and sun presets render their 1 nm reference colours within 1.3 standard errors per channel.

Spectral ReSTIR keeps RGB ReSTIR's bias against MIS of the same transport (relative, R, G, B, coloured Cornell box, ± standard error ≈ 0.15%): ReSTIR GI +1.43, +1.78, +1.18% (RGB +1.38, +1.71, +1.28%); ReSTIR PT +0.51, +0.10, +0.12% (RGB +0.60, +0.07, +0.24%); unified ReSTIR PT +0.71, +0.03, +0.27% (RGB +0.70, +0.05, +0.37%); with ReSTCV +0.57, +0.12, +0.05% (RGB +0.67, +0.08, +0.18%); with stochastic pairwise MIS +0.76, −0.05, +0.19% (RGB +0.73, −0.03, +0.30%); ReSTIR GI with stochastic pairwise MIS +0.41, +0.68, +0.41% (RGB +0.39, +0.59, +0.46%). Paths shifted back into their own pixel reproduce F in 99.6–100% of cases, as in RGB.

## Colour conversion

Round trip of every 8-bit sRGB code (16,777,216) through the renderer's float32 conversion with relaxed math (`tests/Fix_spectral.swift`): max 0.459 8-bit steps, mean 0.012; 22 codes above 0.4, none above 0.5. Without the refinement the coarse grid's trilinear interpolation reached 0.787 steps at the gamut boundary (also in double precision); the 5,189 cells (of 614,125) worse than 0.35 steps are solved exactly at load in 369 ms. Monochromatic 500 nm light reproduces its CMF colour within 2e-5.

## Memory and build

Spectral transport allocates 18.6 MB per device (the 86³ float4 moment grid, 10.2 MB, plus room for 8,192 refined 4×4×4 blocks, 8.4 MB) and a 15 KB sampling buffer per renderer, all on first use; `renderMemoryError` counts them. No reservoir grows. The app bundles `FourierSRGB86.bin` (7.6 MB) and `SpectralTables.metal` (154 KB); the 256³ table (101 MB) is no longer generated by `build.sh` or bundled. The first build solves the grid in about 100 s (10 processes) instead of about 470 s for the grid and the 256³ table. The two spectral libraries compile concurrently in 2.9 s cold (in the background in the application).

## Equivalence against `main`

With **Light transport → RGB** (and Automatic in RGB scenes) every procedural `tests/benchmark.py` scenario renders mean radiance identical to `6ed36c2` at zero tolerance (Pavilion default, MIS, coated floor and orbiting, Cornell; MetalFX on and off). The scene-6 scenarios differ by up to 0.09% because the benchmark forces the baseline onto the flat BVH, as in the Z++ section above. RGB frame times are within −2% to +0% of `6ed36c2` on the procedural scenarios (for example Pavilion 28.04 → 27.81 ms, Cornell 12.60 → 12.53 ms); the scene-6 baseline times use the flat BVH and are not comparable.

## Default

(Superseded by "Spectral transport cost — October 3, 2026" above: Automatic is now spectral everywhere.) `LightTransport.automatic` resolved to spectral only where the scene needs wavelengths: a light or sun preset other than D65, or dispersion or thin film on a material. Everywhere else it traces RGB, because spectral transport costs 6–71% more frame time and 1.15–1.71 times the time to equal error, for differences that are RGB's interreflection error (up to 3% in one channel in the Pavilion) rather than visible effects. `VIBE_LIGHT_TRANSPORT=rgb|spectral` selects the transport in `-D VIBE_TESTING` builds.

# Z++ sampler — October 2, 2026

**Update, October 4:** the key-layout fix passed its GPU block check on 2026-10-04 (`tests/Fix_zsampler-blocks.swift`, Pavilion ReSTIR GI, 16 frames: luma block-error excess at 2/4/8 px 1.03/1.10/1.24 for Z++ against 1.01/1.05/1.19 for PCG; adjacent-pixel correlation 0.0047 against 0.0039). The measurements in this section predate the key-layout fix (`REFERENCES.md` `ZPP2026`, "One key per pixel and frame"). Before the fix, still accumulations shared sample sets across aligned pixel blocks and showed square tiles. The static equal-time comparison was repeated with the fixed layout on November 25, 2026 (section above); the static, moving-camera, bias and timing tables below are the October figures, and `tests/Fix_zsampler-blocks.swift` checks the absence of block-correlated error against PCG. **Sampler → Automatic** resolved to PCG until that re-measurement.

The Z++ sampler (`REFERENCES.md` `ZPP2026`; `SamplerMode.zSampling`, **Sampler → Z++**) against the earlier per-pixel PCG streams (`SamplerMode.pcg`). Setup: Apple M4 (10-core GPU, 16 GB), macOS 27.0, source `1124b00` plus this change (uncommitted at measurement; the shaders measured equal the committed ones except that the static and timing runs used the PerPixel temporal model, which renders still views statistically identically to the default ReShuffle-like model; and, before the last change, every accumulation shared one Owen scramble, which leaves error magnitudes unchanged; the bias runs below use the final shaders). Scratch drivers render through the production `renderFrame` path at 320×240 (errors) and 640×480 (times), path depth 16; other GPU work shared the machine. The unedited figures are in [`PERFORMANCE-zsampling-raw.txt`](PERFORMANCE-zsampling-raw.txt).

## Static accumulation (equal sample count)

Change of linear MSE against an 8,192-frame MIS (PCG) reference at 16 / 64 / 256 accumulated frames, mean of 3 seed sequences (Shader Ball 2), and frame time at 640×480 (median of 3 interleaved rounds):

| Scene | MIS | ReSTIR GI | Unified ReSTIR PT | Frame time MIS / GI / PT |
| --- | ---: | ---: | ---: | ---: |
| Pavilion | −38% / +2% / −13% | −30% / +5% / −12% | −2% / 0% / −12% | +3.2% / +3.6% / +3.1% |
| Pavilion close-up | −38% / −24% / −40% | −37% / −24% / −39% | −11% / −6% / −26% | +3.2% / +2.9% / +2.0% |
| Pavilion, coated floor | −21% / −16% / −8% | −20% / −15% / −9% | +6% / +8% / −7% | +2.1% / +3.0% / +2.9% |
| Cornell box | −23% / −31% / −44% | −9% / −11% / −16% | −8% / −9% / −12% | +2.6% / +1.2% / +2.9% |
| Cornell glass & mirror | −9% / −4% / −1% | −4% / −4% / 0% | +8% / −1% / −3% | +3.8% / +3.6% / +4.9% |
| Imported UV sphere | −79% / −86% / −87% | −28% / −27% / −26% | −35% / −36% / −28% | +3.4% / +2.1% / +2.7% |
| Instanced bumpy patches | −62% / −70% / −71% | −10% / −8% / −9% | −29% / −30% / −28% | +2.6% / +1.1% / +0.4% |
| ASWF Shader Ball | −35% / −43% / −48% | (ran as MIS) | −15% / −15% / −6% | +4.2% / — / +4.8% |

The Pavilion views' linear MSE is dominated by caustic fireflies through the chrome sphere (seed-to-seed spread up to ±15%); their tone-mapped MSE at 256 frames fell by 3–10%. Gains are largest where the first vertices decide the pixel (sky and sun light on matte imported surfaces, area-lit Cornell walls) and under MIS, whose per-pixel samples stay intact; ReSTIR resampling mixes neighbours' samples, which keeps part of the gain. Cornell glass & mirror, dominated by long specular chains, is the break-even case: within ±3% at equal time. Everywhere else the gain exceeds the 0.4–4.9% time cost. The Shader Ball fixture restores its document's strategy, so its ReSTIR GI rows repeat MIS and are omitted.

## Moving camera (per-frame and MetalFX error)

Orbit and back-and-forth paths of "Multi-layer reservoir splatting" below, frames 24 and 40, 2 seed sequences, 384-frame MIS references. The raw frame's whole-image tone-mapped error is unchanged (−4% to +1%) with every temporal model: one sample per pixel cannot be stratified. Its error at the 4 × 4-pixel scale, which MetalFX and the eye average, fell by 12–36% with MIS, 2–10% with ReSTIR GI and up to 7% with unified ReSTIR PT (the screen-space dithering of Z sampling). MetalFX display error, change against PCG (orbit / back-and-forth):

| Scene | ReSTIR GI, PerPixel / TZ / ReShuffle | Unified PT, PerPixel / TZ / ReShuffle |
| --- | ---: | ---: |
| Cornell | +1.2 / +0.8 / −0.4%, +2.5 / +1.6 / 0.0% | +1.0 / +1.0 / −0.6%, +1.5 / +0.5 / +0.8% |
| Pavilion | −2.7 / −2.5 / −4.9%, −4.2 / −4.5 / −5.1% | −1.2 / −1.8 / −1.9%, +1.5 / −1.1 / −6.1% |
| Instanced patches | −2.4 / −2.1 / −3.5%, −0.4 / −1.1 / −0.3% | +1.8 / 0.0 / −2.3%, +0.8 / −1.1 / −3.4% |
| Imported UV sphere | −8.9 / −9.5 / −11.5%, +0.2 / −0.8 / −4.5% | +2.9 / +1.3 / −4.4%, +1.8 / −2.1 / −6.7% |

PerPixel and TZ hand a pixel's neighbours' samples to it in the next frames (Z++ Sec. 4.1), which MetalFX's reprojection partly re-averages; the ReShuffle-like model gives each moving frame a fresh block and was best or tied in every case, so it is the default `ZTemporal`. Still views accumulate aligned nets in all models. STZ, checked only in an earlier Cornell orbit run (an earlier shader revision with a quadrant shuffle per dimension), was within 1% of TZ.

## Mean radiance (bias)

Relative mean-radiance difference against the 8,192-frame MIS (PCG) reference, mean ± standard error over 6 independent 256-frame accumulations at 320×240 (PCG / Z++ with the default ReShuffle-like model; each Z++ accumulation is its own scramble, so the standard error is taken across accumulations rather than tiles):

| Scene | MIS | ReSTIR GI | Unified ReSTIR PT |
| --- | ---: | ---: | ---: |
| Cornell | −0.002 ± 0.005% / −0.030 ± 0.029% | +0.383 ± 0.004% / +0.345 ± 0.030% | −0.002 ± 0.004% / +0.034 ± 0.027% |
| Cornell glass & mirror | −0.036 ± 0.040% / −0.30 ± 0.27% | +0.221 ± 0.035% / −0.11 ± 0.27% | 0.000 ± 0.038% / +0.03 ± 0.25% |
| Imported UV sphere | +0.004 ± 0.007% / +0.029 ± 0.007% | +0.129 ± 0.006% / +0.126 ± 0.011% | 0.000 ± 0.004% / +0.037 ± 0.033% |
| Instanced patches | −0.011 ± 0.006% / +0.003 ± 0.005% | −0.052 ± 0.014% / −0.058 ± 0.014% | −0.003 ± 0.004% / +0.028 ± 0.027% |
| Pavilion | −0.030 ± 0.024% / −0.04 ± 0.11% | +0.320 ± 0.054% / +0.27 ± 0.11% | −0.047 ± 0.026% / −0.11 ± 0.09% |

ReSTIR GI keeps its own bias (`RESTIRGI2021`) under either sampler. The Z++ means agree with MIS within 1–2 standard errors except the UV sphere under MIS (+0.029 ± 0.007%, 4 SE from six accumulations; 0.03% of mean radiance). The standard error of one accumulation's image mean is larger with Z++ than with PCG, because all pixels of an accumulation share one Owen randomization: its integration error is correlated across pixels, while its per-pixel error is lower. A first run that fixed one scramble for every accumulation showed apparent offsets of up to −0.11% (patches, unified PT) with tile-clustered errors that did not account for that correlation; scrambles now also depend on the key's top bits (one of 256 per accumulation), which is what makes accumulations independent.

## Memory and equivalence

No GPU memory is added: the sampler state lives in registers, and ReSTIR PT keeps its 64-byte reservoirs, whose seed now holds the 32-bit Z key. With **Sampler → Independent (PCG)** every procedural `tests/benchmark.py` scenario renders mean radiance identical to `1124b00` at zero tolerance (all strategies, MetalFX on and off). The scene-6 scenarios differ from the baseline by up to 0.7% because the benchmark forces the baseline onto the flat BVH: `1124b00` benchmarked against itself shows exactly the same differences. The PCG mode costs 1–3% over `1124b00` on the Pavilion scenarios (Cornell −3%), from the runtime sampler branch.

## Default

`SamplerMode.automatic` resolved to Z++ until October 3, 2026, to PCG until November 25, 2026, and to Z++ again since the re-measurement above: it lowered static equal-sample MSE in 22 of 23 measured scene/strategy pairs (Cornell glass & mirror with ReSTIR GI: +0.3%) at 256 frames, for 0.4–4.9% more frame time, and kept moving-camera errors within about +1% (MetalFX −12% to +1%). `VIBE_SAMPLER=pcg|z` and `VIBE_Z_TEMPORAL=perpixel|tz|stz|reshuffle` select the variants in `-D VIBE_TESTING` builds.

# Spatio-temporal control variates (ReSTCV) — September 29, 2026

ReSTCV shading of ReSTIR PT (`REFERENCES.md` `RESTCV2026`; `ControlVariates.restcv`, **Path shading → Control variates**) compared with the resampled shading it replaces ("Resampled", the vector-valued resampling weights of `RESTIRPTE2026` Sec. 6.3). Both use paired spatial reuse and reprojection unless noted. Parameters: centre weight 1.6, equal weights for the partners' estimators, α = min(ρ_i / ρ_j, 2), temporal confidence cap 20.

Setup: Apple M4 (10-core GPU, 16 GB), macOS 27.0 (26A428), Swift 6.4, source `428d383` plus this change (uncommitted at measurement; the committed shaders differ only by comments and, for the splatting runs, the deep-domain estimates, measured separately below). The scratch drivers of the earlier sections render through the production `renderFrame` path at 320×240 and path depth 16; they are not part of the suite. Other GPU work shared the machine, so frame times are medians of three interleaved rounds, and a repeat run is given where the two differed. Errors of single frames are display-referred: negative values, which a ReSTCV frame can hold, are clamped to zero before tone mapping, as the display does. The unedited results are in [`PERFORMANCE-restcv-raw.txt`](PERFORMANCE-restcv-raw.txt).

## Moving camera (per-frame error, the paper's target)

The orbit and back-and-forth paths of "Multi-layer reservoir splatting" below: tone-mapped MSE of the raw single frame and of the MetalFX output at frames 32 and 48, against 512-frame MIS references (384 for the Shader Ball), for all pixels and for pixels hidden in the previous frame ("new"), averaged over 3 seed sequences (2 for the Shader Ball). Each value is the change with ReSTCV.

| Scene, path | Reuse | All | New | MetalFX all | MetalFX recent | Frame time |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Cornell, orbit / back-and-forth | unified PT | −25% / −25% | −6% / −11% | −8% / −7% | −1% / −3% | −2% / +1% |
| UV sphere, orbit / back-and-forth | unified PT | −47% / −46% | −8% / −8% | −18% / −21% | −1% / −7% | −3% / −5% |
| Instanced patches, orbit / back-and-forth | unified PT | −11% / −10% | −3% / −3% | −6% / −5% | −3% / −2% | 0% / −1% |
| Pavilion, orbit / back-and-forth | unified PT | −8% / −9% | −2% / −2% | −5% / −6% | −9% / −9% | 0% / +1% |
| Shader Ball, orbit | unified PT | −5% | +1% | −8% | −2% | 0% |
| Cornell, orbit / back-and-forth | ReSTIR PT | −16% / −16% | −1% / −2% | −5% / −3% | −4% / +2% | +1% / +1% |
| UV sphere, orbit / back-and-forth | ReSTIR PT | −0.2% / −0.1% | 0% / 0% | −1% / −0.4% | 0% / +1% | +2% / 0% |
| Instanced patches, orbit / back-and-forth | ReSTIR PT | −0.5% / −0.5% | 0% / 0% | −1% / −1% | −1% / −1% | +2% / +1% |
| Pavilion, orbit / back-and-forth | ReSTIR PT | −2% / −3% | +1% / 0% | −4% / −6% | −4% / −9% | +1% / +1% |

The whole-image error falls most where one resampled path decides a pixel's colour: coloured walls (Cornell) and the imported fixtures lit by the sky and the sun. ReSTIR PT (non-unified) lights diffuse primaries with ReSTIR DI, which ReSTCV does not change, so its gain is small except on Cornell. Newly disoccluded pixels gain little with reprojection: they have no history and borrow their partners' estimates. 0.05–2.1% of the pixels of a single frame have a negative channel (UV sphere 0.05%, Cornell 0.4–0.6%, patches 0.7–0.8%, Pavilion 1.2–1.3%, Shader Ball 2.1%); they show black without the denoiser and are counted in the display-referred figures above.

With reservoir splatting (`HONG2026`; back-and-forth path), ReSTCV changed the error by −47% / −10% / −9% (all pixels) and −44% / −4% / −5% (new pixels) on the UV sphere, the patches and Pavilion, and the MetalFX error by −19% / −6% / −6%. Newly disoccluded pixels then had 64%, 8% and 26% less error than with reprojection and ReSTCV, since deep domains carry their estimates. Before deep domains carried them, `tests/Fix_splatting.swift` measured no disocclusion gain for splatting under ReSTCV (ratios 0.99–1.02 against 0.85–0.91).

## Static accumulation (64 frames, 4 seed sequences, against a 1,024-frame MIS reference)

MSE (linear RGB, all pixels), change with ReSTCV, tone-mapped (x/(1+x)) change, and frame time at 640×480. Equal time assumes MSE ∝ 1/frames and uses the repeat run's times where one exists.

Unified ReSTIR PT:

| Scene | Resampled MSE | ReSTCV | Tone-mapped | Resampled ms | ReSTCV ms | Equal time |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Pavilion | 0.2611 | −1.3% | −2.7% | 54.4 (repeat 54.6) | 55.4 (55.3) | 0% |
| Pavilion close-up | 0.3628 | −1.2% | −1.9% | 66.9 | 66.8 | −1% |
| Pavilion, coated OpenPBR floor | 0.3249 | −1.4% | −2.8% | 68.4 | 69.2 | 0% |
| Cornell box | 1.636e-4 | −12% | −19% | 18.0 (19.1) | 19.2 (19.3) | **−11%** |
| Cornell glass & mirror | 4.169e-3 | −3% | −2% | 25.6 | 26.2 | −1% |
| Imported UV sphere | 9.207e-4 | −14% | −17% | 12.9 (12.9) | 13.1 (13.3) | **−12%** |
| Instanced bumpy patches | 2.028e-3 | −8% | −10% | 21.8 (21.7) | 22.2 (21.8) | **−7%** |
| ASWF Standard Shader Ball | 1.786e-3 | −5% | −6% | 128.6 | 129.8 | **−4%** |

ReSTIR PT: −1.2% (Pavilion), −1.1% (close-up), −1.3% (coated floor), −5% (Cornell), −3% (glass), −0.7% (UV sphere), −0.2% (patches) and −3% (Shader Ball) at equal sample count, for 0.4–3.8% more frame time: −4% (Cornell) to +3% (UV sphere) at equal time.

Static views accumulate without temporal reuse (`restir_pt_temporal`), so these frames use spatial control variates only. With temporal reuse on every frame (`ptTemporalWhileAccumulating`, the papers' real-time setting), ReSTCV lowered the 64-frame MSE by 35% (Cornell, 2.91e-4 → 1.90e-4), 47% (UV sphere, 1.42e-3 → 7.53e-4) and 16% (patches, 9.62e-3 → 8.09e-3). Only the UV sphere accumulates better that way than with the static policy (7.53e-4 against 7.88e-4; Cornell 1.90e-4 against 1.44e-4, patches 8.09e-3 against 1.87e-3), because temporal reuse correlates successive frames, so the policy is unchanged.

## Parameters

Moving camera, orbit, 2 seed sequences, 384-frame references, unified ReSTIR PT, all pixels (raw / MetalFX):

- **Spatial compositing:** the paper's confidence weights (q_j = M_j, with the centre at 1.6 M_c) against equal weights (3 seed sequences, 512-frame references): new pixels +22% (Pavilion 2.74e-2 against 2.23e-2) and +15% (patches), where the partners' long histories outweigh a disoccluded pixel's own estimate; the patches' MetalFX error was +2.5% against resampled shading rather than −6%. Equal weights are used, as in the authors' code.
- **Centre weight:** 1 instead of 1.6 raised the error by 8% (Cornell), 10% (UV sphere), 12% (Pavilion) and 12% (Shader Ball), and the MetalFX error by 0.6–1.6%.
- **α:** fixing α = 1 changed the error by −0.2% to +0.4% and the MetalFX error by −0.7% to +0.1%; paired pixels of the measured fixtures share materials. The paper's reflectance ratio is kept.
- **Clamping:** clamping each frame before accumulation biased mean radiance by up to +0.09% (patches with temporal reuse on every frame: +0.077 ± 0.022% against −0.010 ± 0.022%). The accumulation is therefore left unclamped.

## Mean radiance (bias)

512 accumulated frames at 320×240 against the 1,024-frame MIS reference, relative ± tile-clustered SE, resampled / ReSTCV. "Every frame" keeps temporal reuse on while accumulating, so the temporal control variates run on every frame.

| Mode | Cornell | Cornell glass | UV sphere | Patches | Pavilion |
| --- | ---: | ---: | ---: | ---: | ---: |
| Unified PT | +0.005 / +0.004 ± 0.010% | +0.078 / +0.079 ± 0.072% | +0.012 / +0.012 ± 0.008% | −0.002 / −0.001 ± 0.010% | −0.074 / −0.073 ± 0.061% |
| Unified PT, every frame | −0.011 / −0.021 ± 0.017% | −0.002 / +0.045 ± 0.097% | −0.033 / −0.020 ± 0.012% | −0.001 / −0.010 ± 0.022% | |
| ReSTIR PT | +0.007 / +0.006 ± 0.010% | +0.074 / +0.077 ± 0.072% | −0.023 / −0.023 ± 0.010% | −0.063 / −0.062 ± 0.017% | |
| ReSTIR PT, every frame | −0.001 / +0.025 ± 0.013% | −0.008 / +0.020 ± 0.092% | −0.025 / −0.033 ± 0.011% | −0.075 / −0.071 ± 0.018% | |

Every difference between the two shadings is within twice the listed standard error. ReSTIR PT's patches bias comes from its ReSTIR DI pass (`RESTIR2020`).

## Memory

The estimate takes 16 B per pixel (`PTControl`), allocated with the ReSTIR PT resources: unified ReSTIR PT 338 B instead of 322 B per pixel (+5%), ReSTIR PT 434 B instead of 418 B, 31.6 MiB at 1920×1080. With splatting, the two deep-domain pools add 16 B per slot each: 182 B instead of 174 B per pixel (unified), 206 B instead of 198 B (ReSTIR PT).

## Equivalence and cost against `main`

`VIBE_CONTROL_VARIATES=off VIBE_ACCELERATION=flat python3 tests/benchmark.py --baseline <main.swift of 428d383> --rounds 1 --frames 8 --output-tolerance 0` rendered all ten scenarios with mean raw radiance identical to the baseline. With the defaults (ReSTCV on the imported scenes) and `--rounds 3 --frames 12`, the procedural (ReSTIR GI) scenarios were within ±1% of the baseline; the imported mesh took +0.3% (MetalFX off) and +5.5% (on), the orbiting mesh +3.3% and +1.2%, and the instanced scene graph +1.0% and +2.1%.

## Default

`ControlVariates.automatic` resolves to ReSTCV wherever it applies (ReSTIR PT and unified ReSTIR PT with paired reuse), which covers the imported scenes by default. While the camera moves, which is when the preview shows single low-sample frames, it lowered every measured whole-image error and the MetalFX display error by 5–21%, at unchanged frame time. In still accumulations it wins or ties at equal time (−12% to 0% with unified ReSTIR PT). **Resampled** remains selectable: for comparisons, and because raw single frames without the denoiser can show a few black pixels.

# Stochastic pairwise MIS — September 29, 2026

Stochastic pairwise MIS spatial reuse (`REFERENCES.md` `SPMIS2026`; `SpatialNeighborSelection.stochasticPairwise`) compared with the existing spatial reuse. With ReSTIR GI the baseline is the procedural default (uniform taps, "u"), plus compatibility-guided selection ("c") on imported meshes. With unified ReSTIR PT (the imported-scene default) the baseline is paired reuse ("p"). Parameters: 8 × 8 tiles, Ñ = 3, Ñc = 1, 12 search taps from max(1, height/120) pixels with 25% growth. The radius, Ñ for ReSTIR PT and the kernel split were chosen by the sweeps under "Parameters".

Setup: Apple M4 (10-core GPU, 16 GB), macOS 27.0 (26A428), Swift 6.4, source `cc88e24` plus this change (uncommitted at measurement; the committed shaders differ only by comments and the GI geometric-normal support test). The scratch drivers render through the production `renderFrame` path at 320×240 and path depth 16, and are not part of the suite. Other GPU work shared the machine, so the frame times are medians of three interleaved rounds. The unedited results are in [`PERFORMANCE-spmis-raw.txt`](PERFORMANCE-spmis-raw.txt).

## Static accumulation (64 frames, 4 seed sequences, against a 1,024-frame MIS reference)

MSE (linear RGB, all pixels), change with SPMIS, tone-mapped (x/(1+x)) change, and the frame-time change at 640×480. Equal time assumes MSE ∝ 1/frames.

Unified ReSTIR PT:

| Scene | Paired MSE | SPMIS | Tone-mapped | Paired ms | SPMIS ms | Equal time |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Pavilion | 0.2611 | −6% | −11% | 48.0 | 70.6 | +38% |
| Pavilion close-up | 0.3628 | −5% | −10% | 59.7 | 92.5 | +46% |
| Pavilion, coated OpenPBR floor | 0.3249 | −7% | −12% | 62.3 | 91.4 | +37% |
| Cornell box | 1.636e-4 | −17% | −35% | 16.9 | 22.6 | +10% |
| Cornell glass & mirror | 4.169e-3 | −13% | −15% | 23.5 | 33.9 | +26% |
| Imported UV sphere | 9.207e-4 | −33% | −35% | 12.0 | 16.1 | **−11%** |
| Instanced bumpy patches | 2.028e-3 | −28% | −31% | 20.7 | 27.4 | **−4%** |
| ASWF Standard Shader Ball | 1.786e-3 | −23% | −22% | 116.9 | 132.1 | **−13%** |

ReSTIR GI (DI and GI spatial reuse):

| Scene | Uniform MSE | SPMIS | Tone-mapped | Uniform ms | SPMIS ms |
| --- | ---: | ---: | ---: | ---: | ---: |
| Pavilion | 0.2875 | +2% | +7% | 25.7 | 28.0 |
| Pavilion close-up | 0.4130 | −2% | +2% | 28.0 | 29.7 |
| Coated floor | 0.3620 | +3% | +7% | 32.5 | 34.1 |
| Cornell box | 1.781e-4 | +1% | 0% | 11.9 | 13.6 |
| Cornell glass & mirror | 5.238e-3 | 0% | +1% | 12.5 | 14.0 |
| Imported UV sphere | 1.966e-3 | +4% (compatibility −37%) | −4% | 7.8 | 9.5 (compatibility 9.2) |
| Instanced patches | 6.806e-3 | −41% (compatibility −62%) | −37% | 14.6 | 17.2 (compatibility 18.2) |

ReSTIR GI's reservoirs already carry up to 20 frames of temporal history, and its uniform normalization is biased toward lower variance. Unbiased stochastic weights therefore gain nothing there. The Shader Ball has no diffuse primary hits, so ReSTIR GI does no spatial reuse on it.

## Moving camera (per-frame error)

These use the orbit and back-and-forth paths of "Multi-layer reservoir splatting" below: tone-mapped MSE of the raw single frame and of the MetalFX output at frames 32 and 48, against 512-frame MIS references (384 for the Shader Ball), for all pixels and for pixels hidden in the previous frame ("new"). Each value is the change with SPMIS.

| Scene, path | Reuse | All | New | MetalFX all | MetalFX recent | Frame time |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Pavilion, orbit | unified PT | −13% | −20% | +0.1% | +8% | +33% |
| Cornell, orbit | unified PT | −10% | −15% | −1.3% | −0.3% | +19% |
| UV sphere, orbit | unified PT | −20% | −38% | +15% | +16% | +19% |
| UV sphere, back-and-forth | unified PT | −20% | −49% | +4% | +12% | +19% |
| Instanced patches, orbit | unified PT | −10% | −11% | +23% | +12% | +23% |
| Instanced patches, back-and-forth | unified PT | −10% | −10% | +21% | +14% | +21% |
| Shader Ball, orbit | unified PT | −10% | −25% | +1.3% | +4% | +9% |
| Pavilion, orbit | ReSTIR GI | −1.4% | −9% | −1.1% | −2% | +6% |
| Cornell, orbit | ReSTIR GI | −7% | −5% | +0.3% | +0.3% | +6% |
| UV sphere, orbit / back-and-forth | ReSTIR GI | −9% / −8% | −10% / −19% | −2% / −5% | −4% / −14% | ≈ +10% |
| Instanced patches, orbit / back-and-forth | ReSTIR GI | −7% / −6% | −5% / −2% | −2% / −3% | +3% / +2% | +7% / +12% |

The raw per-frame error falls, most in disocclusions: the paper's case. Within each reuse cell, however, many pixels pick the same few contributing samples, and the MetalFX denoiser keeps that structure. Its output therefore gets no better, and 4–23% worse on the mesh scenes with ReSTIR PT.

## Mean radiance (bias)

Spatial-only runs clear reservoir history every frame, so spatial reuse is the only reuse. They average 256–512 frames, and each difference is relative to MIS ± tile-clustered SE.

| Mode | Cornell | Cornell glass | UV sphere | Patches | Pavilion |
| --- | ---: | ---: | ---: | ---: | ---: |
| ReSTIR GI, uniform | +6.12 ± 0.17% | +3.33 ± 0.13% | +1.05 ± 0.06% | | |
| ReSTIR GI, compatibility | −0.205 ± 0.012% | | +0.009 ± 0.008% | | |
| ReSTIR GI, SPMIS | +0.026 ± 0.010% | +0.03 ± 0.07% | +0.015 ± 0.010% | −0.000 ± 0.015% | −0.05 ± 0.07% |
| Unified PT, paired | −0.007 ± 0.009% | +0.006 ± 0.074% | +0.012 ± 0.009% | +0.021 ± 0.012% | −0.09 ± 0.08% |
| Unified PT, SPMIS | −0.006 ± 0.009% | +0.017 ± 0.072% | +0.012 ± 0.008% | +0.023 ± 0.012% | −0.06 ± 0.08% |

Before the support tests (x2 visible from, and above the geometric normal of, the neighbour whose domain the canonical weight counts), SPMIS GI measured −0.078 ± 0.010% on Cornell.

In full accumulation (temporal reuse included), ReSTIR GI with SPMIS measured +0.27 ± 0.02% on Cornell, +0.11 ± 0.01% on the UV sphere, +0.26 ± 0.08% on glass and +0.16 ± 0.02% on the patches. Uniform mode measured +0.25%, +0.09% and +0.23% on the first three. The remaining bias comes from the temporal merge, and compatibility mode's darkening happens to offset it (Cornell +0.07%). Unified ReSTIR PT with SPMIS agrees with MIS within noise: Cornell +0.006 ± 0.010%, UV sphere +0.011 ± 0.008%, patches +0.005 ± 0.012%, glass +0.12 ± 0.08%.

## Parameters

Unified ReSTIR PT, 64-frame MSE at 320×240:

- **Search radius** (first tap), sweeping 16 → 8 → 4 → 2 → 1 pixels: Cornell 1.54, 1.46, 1.40, 1.36, 1.33e-4; UV sphere 7.04, 6.69, 6.36, 6.13, 5.97e-4; Pavilion 0.255, 0.252, 0.250, 0.246, 0.242.
- **Own cell only:** lowest raw error, but MetalFX error while orbiting rose from 1.57e-4 (paired) to 2.86e-4 on the UV sphere and by 18% on Pavilion. At 1 pixel the rise was 22% and 3%; at 2 pixels, 15% and 0%. 2 pixels (height/120) is used.
- **Ñ for ReSTIR PT** (1 + Ñ shifts per pixel against paired reuse's three): Ñ = 1 is worse than paired everywhere. Ñ = 2 cost +18–43% for −3% to −15% MSE, and did not win at equal time. Ñ = 3 is used.
- **Kernel structure:** one shift per thread in a separate pass took 22.6 / 16.1 ms (Cornell / UV sphere) against 26.3 / 23.0 ms for four shifts per thread in the resampling kernel. Moving the cell search out of `shading_kernel` saved 0.7–0.9 ms per frame with ReSTIR GI.
- **Why SPMIS costs more than its shift count suggests:** it draws neighbours that hold contributing paths, so almost every shift is a full shift. Paired reuse skips pixels without a path and incompatible pairs, and on Pavilion the drawn paths are often long caustic chains.

## Memory

The reuse cells take 44 B per pixel: a 16 B `SPMISPixel` and a 16 B `SPMISChoice` per pixel and a 12 B `SPMISSlot` per tile slot. With ReSTIR PT, `ptShifts` also grows from 48 to 96 B (four 24 B records), for 92 B per pixel in all. At 1920×1080 that is 87 MiB (ReSTIR GI) or 182 MiB (ReSTIR PT), allocated only in this mode.

## Equivalence and cost against `main`

`VIBE_ACCELERATION=flat python3 tests/benchmark.py --baseline <main.swift of cc88e24> --rounds 1 --frames 8 --output-tolerance 0` rendered all six scenarios with mean raw radiance identical to the baseline in the default modes, with timings within ±2% (Pavilion 25.71 vs 25.73 ms, Cornell 11.9 vs 12.0 ms). With `VIBE_SPATIAL_NEIGHBORS=stochastic`, the procedural ReSTIR GI scenarios took +16% (Cornell), +8% (Pavilion) and +4% (coated floor).

## Default

`SpatialNeighborSelection.automatic` is unchanged: uniform for the procedural scenes, compatibility-guided for imported scene graphs, and paired reuse for ReSTIR PT. SPMIS never wins with ReSTIR GI. With ReSTIR PT it wins at equal time only in static accumulations of the imported fixtures (4–13%). The interactive MetalFX preview, which those scenes show while the camera moves, gets no better. The mode is therefore listed under **Render › Advanced** for final renders and for raw per-frame noise in disocclusions.

# Multi-layer reservoir splatting — September 29, 2026

Temporal reuse by multi-layer reservoir splatting (`REFERENCES.md` `HONG2026`, `LIU2025`;
`TemporalReuse.splatting`) against the existing reprojection (`TemporalReuse.reprojection`, the
default), on an Apple M4 (10-core GPU, 16 GB), macOS 27.0 (26A428), Swift 6.4. Source: `bd7134b`
plus this change (uncommitted at measurement; the committed shaders are identical apart from
comments). One deep layer, hole-filling radius 1, pool of one domain per four pixels.

Splatting runs only on frames where the view changed, so every figure below comes from a moving
camera. The scratch driver (not part of the suite) renders through the production `renderFrame`
path at 320×240, path depth 16, along four 48-frame camera paths from the default view: **orbit**
(yaw +0.015 rad per frame), **pan** (the target slides sideways by 0.6% of the orbit distance per
frame), **dolly** (distance ×0.985 per frame) and **back-and-forth** (the orbit reversing every 16
frames, so that recently hidden surfaces reappear). At frames 32 and 48 it compares the raw
single frame and the MetalFX output with a 512-frame MIS reference of that view (384 for the
Shader Ball), tone-mapped x/(1+x) (MetalFX: the display curve), averaged over 3 seed sequences (2
for the Shader Ball). **New** pixels are those whose primary hit was behind a nearer surface in the
previous frame (a depth test against that frame's G-buffer); **recent** ones were hidden in any of
the last 8 frames. Pixels entering the frame at the image border are not counted as disoccluded.

## Per-frame error with unified ReSTIR PT (the imported-scene default)

Reprojection's error, and the change with splatting:

| Scene | Path | New px | New | Splat | Recent | Splat | All | Splat | MetalFX all | Deep domains |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Pavilion | orbit | 236–453 | 2.28e-2 | −15% | 1.47e-2 | −7% | 8.89e-3 | −0.9% | −0.2% | 13,391 |
| Pavilion | pan | 151–200 | 3.09e-2 | 0% | 2.03e-2 | 0% | 9.81e-3 | +0.2% | −1.0% | 2,829 |
| Pavilion | dolly | 292–445 | 3.03e-2 | −3% | 2.17e-2 | +2% | 1.41e-2 | −0.2% | +1.9% | 3,543 |
| Pavilion | back-and-forth | 349–414 | 2.55e-2 | −25% | 1.64e-2 | −9% | 1.01e-2 | −1.1% | −0.3% | 6,093 |
| Cornell box | orbit | 62–119 | 7.99e-3 | 0% | 6.52e-3 | −2% | 1.16e-3 | 0.0% | 0.0% | 3,539 |
| Cornell box | pan | 127–305 | 6.42e-3 | +3% | 4.40e-3 | +3% | 1.01e-3 | −0.2% | −1.0% | 2,053 |
| Cornell box | dolly | 255–433 | 6.92e-3 | +4% | 2.65e-3 | −2% | 8.03e-4 | +3.4% | −1.6% | 2,765 |
| Cornell box | back-and-forth | 115–151 | 6.62e-3 | −5% | 5.86e-3 | −3% | 1.13e-3 | +1.1% | +1.5% | 2,022 |
| Imported UV sphere | orbit | 152–179 | 1.09e-2 | −16% | 6.01e-3 | −7% | 2.53e-3 | −0.1% | −2.4% | 6,317 |
| Imported UV sphere | pan | 105–117 | 1.29e-2 | −10% | 6.41e-3 | −2% | 2.56e-3 | −0.4% | −0.3% | 3,672 |
| Imported UV sphere | dolly | 6–9 | (1.14e-2) | (−6%) | (1.41e-2) | (+48%) | 1.87e-3 | +1.2% | −3.8% | 11,010 |
| Imported UV sphere | back-and-forth | 180–222 | 1.06e-2 | −39% | 5.80e-3 | −20% | 2.54e-3 | −0.3% | −4.7% | 3,045 |
| Instanced patches | orbit | 702–1,076 | 2.58e-2 | −9% | 1.68e-2 | −4% | 6.99e-3 | −0.6% | +1.3% | 5,123 |
| Instanced patches | pan | 677–1,984 | 3.33e-2 | −4% | 2.08e-2 | −1% | 8.00e-3 | +0.1% | +1.7% | 4,031 |
| Instanced patches | dolly | 749–1,727 | 3.08e-2 | −3% | 2.06e-2 | −1% | 8.07e-3 | −1.0% | +1.2% | 2,279 |
| Instanced patches | back-and-forth | 1,210–1,224 | 2.65e-2 | −7% | 1.67e-2 | −4% | 7.51e-3 | −0.7% | +1.9% | 5,000 |
| ASWF Shader Ball | orbit | 309–332 | 1.17e-2 | −12% | 5.17e-3 | −8% | 4.15e-3 | +0.6% | +1.3% | 6,394 |
| ASWF Shader Ball | back-and-forth | 266–415 | 1.06e-2 | −17% | 5.27e-3 | −7% | 4.79e-3 | +0.8% | −1.3% | 5,294 |

"Deep domains" is the largest pool of the sequence (capacity 19,200; no overflow). The UV-sphere
dolly disoccludes fewer than 10 pixels, so its masked figures are noise. MetalFX display error of
recently disoccluded pixels changed by −14% to +8% (no consistent sign): MetalFX's own history
dominates the displayed image.

ReSTIR PT (with ReSTIR DI) on Pavilion: new-pixel error −10% (orbit), −9% (pan), −7% (dolly), −27%
(back-and-forth); whole image within ±0.7%.

ReSTIR GI (the procedural default): new-pixel error −5 to −3% on Pavilion, −13% to +2% on the UV
sphere, within ±2% on the patches and −3% to +6% on Cornell; whole image within ±1% except −3.1%
on the UV-sphere orbit. Its temporal reuse carries little of the per-frame error: dropping temporal
reuse entirely (history cleared every frame) raised whole-image error by only 7% on Pavilion and
31% on Cornell (unified ReSTIR PT: 73% and 83%), which bounds what any temporal reuse can recover.

Why the gain is modest: splatting finds temporal history for most disoccluded pixels (on the
Pavilion back-and-forth, about 85% of them took a deep-domain splat in a diagnostic run, with a
mean DI confidence of 21 against 4 without history), but deep domains get no spatial reuse, and this renderer's paired spatial reuse
(three neighbours) already lifts history-less pixels; on monotonic paths many revealed surfaces
were never visible before (the paper's stated limitation).

## Frame time and memory

Median GPU time of moving frames (orbit, frames 9–32 of three interleaved rounds), 640×480:

| Scene | GI | GI splat | Change | Unified | Unified splat | Change |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Pavilion | 25.99 | 28.64 | +10% | 68.29 | 73.71 | +8% |
| Cornell box | 12.20 | 14.19 | +16% | 22.38 | 24.13 | +8% |
| Imported UV sphere | 9.14 | 11.49 | +26% | 15.88 | 17.66 | +11% |
| Instanced patches | 22.60 | 25.29 | +12% | 31.63 | 35.64 | +13% |
| ASWF Shader Ball | — | — | — | 152.32 | 159.87 | +5% |

(The UV-sphere unified pair is from a repeat run; the first gave 19.68 / 27.66 ms under an
interfering load.) Ablations on the UV sphere and Cornell put 35–60% of the overhead in
the per-pixel passes (activation, reservoir splats, the DI/GI merge) and the rest in proportion
to the deep domains (their layers, canonical samples and temporal shifts). A second deep layer
doubled the pool on the instanced patches (+30% instead of +13%) without lowering the error. Static
frames (every accumulated frame after the first) run no splat pass.

Splat resources (`FrameResourcePlan.splatBytesPerPixel`, allocated only with
`TemporalReuse.splatting`): ReSTIR GI and ReSTIR PT 198 B per pixel, unified ReSTIR PT 174 B: 58 /
51 MiB at 640×480 and 392 / 344 MiB at 1920×1080.

`tests/benchmark.py --rounds 2 --frames 12` (default hardware traversal, 640×480; the two new
"orbiting" scenarios move the camera every frame and use each scene's default indirect reuse, ReSTIR
GI for Pavilion and unified ReSTIR PT for the mesh), default against `VIBE_TEMPORAL_REUSE=splatting`,
median GPU ms (reports in [`PERFORMANCE-splatting-raw.txt`](PERFORMANCE-splatting-raw.txt)):

| Scenario | MetalFX | Reprojection | Splatting | Change |
| --- | --- | ---: | ---: | ---: |
| Default Pavilion, orbiting | off | 25.51 | 27.89 | +9% |
| Default Pavilion, orbiting | on | 29.94 | 32.02 | +7% |
| Imported mesh, orbiting | off | 15.66 | 16.66 | +6% |
| Imported mesh, orbiting | on | 19.17 | 20.23 | +6% |

The static scenarios run no splat pass (only an 8-byte counter clear per frame) and matched within
±1%, except the static imported mesh (+4% and +7%, from a noisy splatting run whose frames ranged
up to 19 ms).

## Mean radiance (bias)

Mean radiance of moving frames against MIS stays as with reprojection: over the scenes above,
the mean of the measured single frames differed from the references by the same amounts in both
modes (ReSTIR GI +0.1% to +1.4% on Pavilion and Cornell in either mode, unified ReSTIR PT
within ±0.9%). The suite's alternating-view check (`tests/Fix_splatting.swift`, 192 frames per
view at 128×96) gives unified ReSTIR PT −0.7 ± 0.5% / +0.1 ± 0.4% with splatting against −0.7 /
+0.0% with reprojection, and ReSTIR GI −0.5 ± 0.6% / +0.9 ± 0.4% against +0.0 / +1.3%.

## Default

At equal time the whole image favours reprojection in every mode: its error is within ±3% either
way while splatting costs 5–26% more frame time. Splatting's gain is local to disoccluded pixels
(up to −39% with ReSTIR PT) and does not carry through MetalFX. `TemporalReuse.automatic`
therefore resolves to reprojection; `PathTracerRenderer.temporalReuse = .splatting` (or
`VIBE_TEMPORAL_REUSE=splatting` in test builds) trades that time for less noise behind moving
occluders with ReSTIR PT.

## Equivalence against `main`

`VIBE_ACCELERATION=flat python3 tests/benchmark.py --baseline <main.swift of bd7134b> --rounds 1
--frames 8 --output-tolerance 0` (reprojection, the default): all six static scenarios rendered
mean raw radiance identical to `bd7134b`'s shaders, with timings within ±1.2%.

# ReSTIR PT — September 29, 2026

ReSTIR PT (`REFERENCES.md` `RESTIRPT2022`, `RESTIRPTE2026`; `IndirectReuse`) against the
earlier bounded first-bounce ReSTIR GI (`IndirectReuse.restirGI`, `RESTIRGI2021`), on an Apple M4
(10-core GPU, 16 GB), macOS 27.0 (26A428), Swift 6.4. Source: `ba3fd91` plus this change
(uncommitted at measurement; the committed shaders are identical). "PT" is ReSTIR PT for paths
of three or more vertices, with ReSTIR DI or MIS for direct light; "unified" is ReSTIR PT for
every path (`restirPTUnified`, no DI pass). Both reuse temporally only while the view changes,
unless noted ("T": temporal reuse on every frame, as in the papers' real-time renderers).

The scratch driver used for the error figures is not part of the suite. It renders through the
production `renderFrame` path at 320×240 and path depth 16. Each error is the mean over 4
independent seed sequences (`restartSampleSequence(at:)`) of the accumulated image's MSE (linear
RGB, all pixels) against a 1,024-frame MIS reference; "tone-mapped" applies x/(1+x) per channel
first, which limits the weight of caustic fireflies (in Pavilion, 1% of the pixels hold 90% of the
linear error). Frame times are medians of 30 frames over three interleaved rounds at 640×480,
static camera (static accumulation: PT and unified skip temporal reuse there). The GPU was shared
with other work at times, so times vary by up to ±10% between sessions; ratios within one table
come from interleaved runs.

## Equal-sample and equal-time error (64 accumulated frames)

| Scene | GI MSE | PT | Unified | Unified T | GI ms | PT ms | Unified ms | Unified, equal time |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Pavilion | 0.2875 | −8% | −9% | +94% | 27.9 | 57.3 | 57.5 | +87% |
| Pavilion close-up | 0.4130 | −9% | −12% | +99% | 30.9 | 69.0 | 72.0 | +105% |
| Pavilion, coated OpenPBR floor | 0.3620 | −10% | −10% | +58% | 40.1 | 76.5 | 73.5 | +64% |
| Cornell box | 1.781e-4 | −15% | −8% | +63% | 14.9 | 20.6 | 19.7 | +22% |
| Cornell glass & mirror | 5.238e-3 | −21% | −20% | +65% | 14.7 | 29.7 | 29.0 | +57% |
| Ring studio (scene 5) | 1.511e-3 | 0% | 0% | +180% | 12.9 | 24.6 | 22.2 | +72% |
| Veach plates (scene 2) | 2.008e-2 | 0% | 0% | +2% | 6.3 | 12.8 | 12.5 | +99% |
| Imported UV sphere on a floor | 1.966e-3 | −4% | **−53%** | −28% | 8.9 | 13.9 | 16.2 | **−14%** |
| ASWF Standard Shader Ball | 3.130e-3 | −28% | **−43%** | +110% | 76.7 | 126.7 | 123.1 | **−8%** |

Tone-mapped equal-sample changes (PT / unified against GI): Pavilion −4% / −17%, close-up −8% /
−15%, coated floor −4% / −11%, Cornell −24% / −17%, glass & mirror −12% / −11%, ring studio −2% /
−2%, plates +1% / −23%, UV sphere −2% / −57%, Shader Ball −26% / −37%. Equal time assumes MSE ∝
1/frames. At equal time Standard MIS itself beats ReSTIR GI (by 1–49%) and unified ReSTIR PT
(by 24–175%) on every scene except the Shader Ball, where unified ReSTIR PT is 7% below MIS and
ReSTIR GI 1% above: converged accumulations gain little from reuse, whose value is per frame.

Temporal reuse on every frame of a static accumulation ("T") doubles the error because
consecutive frames reuse the same samples: in an ablation on Cornell / glass / Pavilion, capping
the temporal confidence at 1–4 recovered most of the loss, and dropping temporal reuse was within
7% of the best cap while saving two shifts per pixel, so ReSTIR PT reuses temporally only while
the view changes (`restir_pt_temporal`). The papers recommend accumulating without temporal reuse
for converged images.

## Interactive preview (orbiting camera)

The camera orbits every frame, which resets the accumulation and keeps ReSTIR history, so every
frame uses temporal reuse. Tone-mapped MSE of the 16th single frame against a 1,024-frame MIS
reference of that view, mean of 3 seed sequences, 320×240:

| Scene | GI | PT | Unified | Frame ms (640×480) GI / PT / unified |
| --- | ---: | ---: | ---: | --- |
| Pavilion | 3.22e-2 | −37% | −69% | 27.9 / 89.2 / 72.4 |
| Pavilion close-up | 3.32e-2 | −44% | −65% | 30.9 / 120.0 / 110.7 |
| Coated floor | 3.55e-2 | −45% | −68% | 40.1 / 113.3 / 106.1 |
| Cornell box | 1.64e-3 | −49% | −37% | 14.9 / 26.0 / 25.2 |
| Cornell glass & mirror | 2.53e-3 | −18% | −7% | 14.7 / 47.2 / 38.4 |
| Ring studio | 4.11e-4 | 0% | +8% | 12.9 / 43.5 / 30.7 |
| Veach plates | 2.75e-3 | −1% | −58% | 6.3 / 33.2 / 19.5 |
| Imported UV sphere | 7.65e-3 | −9% | −67% | 8.9 / 22.5 / 22.2 |
| Shader Ball | 1.44e-2 | −58% | −75% | 76.7 / 158.3 / 152.1 |

## Mean radiance against MIS (bias check)

512 accumulated frames at 320×240 against the 1,024-frame MIS reference, all pixels, relative
difference ± tile-clustered standard error. ReSTIR GI: Cornell +0.25 ± 0.03%, glass & mirror
+0.22 ± 0.08%, close-up +0.19 ± 0.09%, UV sphere +0.07 ± 0.01%, others within ±0.02%. ReSTIR PT and
unified: every scene within ±0.09% and within 2.3 standard errors (Cornell +0.007 ± 0.010% /
+0.005 ± 0.010%, glass +0.07 ± 0.07% / +0.08 ± 0.07%, Pavilion −0.09 ± 0.06% / −0.07 ± 0.06%,
UV sphere −0.02 ± 0.01% / +0.01 ± 0.01%, Shader Ball −0.01 ± 0.01% / −0.02 ± 0.01%).

## Memory

Reservoir storage per pixel (`FrameResourcePlan.reservoirBytesPerPixel`): ReSTIR GI 208 B (DI 96,
GI 112); ReSTIR PT 418 B (DI 96, then two 64 B path reservoirs, three 16 B paired shifts, the
16 B indirect estimate, a 128 B history `PrimarySurface` and the 2 B duplication map); unified
322 B. The primary-surface cache grew from 120 to 128 B in every mode. At 1920×1080 unified
ReSTIR PT needs 114 B/pixel (225 MiB) more than ReSTIR GI; the pairing textures take 316 KiB once.

## Default

`IndirectReuse.automatic` resolves to unified ReSTIR PT for scene 6 (imported meshes and scene
graphs), where it wins at equal time (UV sphere −14%, Shader Ball −8%), and to ReSTIR GI for the
procedural scenes, where the extra shifts cost 22–105% more error at equal time despite up to 20%
lower error at equal sample count (none on the ring and plates scenes). Interactive (orbiting)
frames have 37–75% lower error with unified ReSTIR PT in seven of nine scenes, but take 1.7–3.6×
longer.

## Equivalence and cost against `main`

`VIBE_INDIRECT_REUSE=gi VIBE_ACCELERATION=flat python3 tests/benchmark.py --baseline <main.swift of
ba3fd91> --rounds 1 --frames 8 --output-tolerance 0`: with ReSTIR GI forced, Cornell and both mesh
scenarios render mean raw radiance identical to `ba3fd91`'s shaders. The three Pavilion scenarios
differ by at most 5e-6 relative, from the renormalized mirror reflections in `sample_bsdf` (see
`PBRT2023`); with that one change reverted all six scenarios were identical at zero tolerance and
timings matched within 2.5% (Pavilion 25.30 vs 25.31 ms, instanced scene graph 44.61 vs 45.71 ms
on the flat BVH). That report is [`PERFORMANCE-restir-pt-raw.txt`](PERFORMANCE-restir-pt-raw.txt),
first section.

## Benchmark (`tests/benchmark.py`)

Default hardware traversal, `--rounds 2 --frames 12`, median GPU ms per frame, 640×480, with
`VIBE_INDIRECT_REUSE` set to each mode (the default, `automatic`, gives the GI column for the
procedural scenes and the unified column for scene 6). Unedited reports are in
[`PERFORMANCE-restir-pt-raw.txt`](PERFORMANCE-restir-pt-raw.txt).

| Scenario | MetalFX | ReSTIR GI | Unified ReSTIR PT | Change |
| --- | --- | ---: | ---: | ---: |
| Default Pavilion | off | 25.14 | 48.03 | +91% |
| Default Pavilion | on | 29.27 | 52.07 | +78% |
| Pavilion with coated OpenPBR floor | off | 31.74 | 61.81 | +95% |
| Pavilion with coated OpenPBR floor | on | 36.00 | 65.84 | +83% |
| Cornell box | off | 11.55 | 16.72 | +45% |
| Cornell box | on | 14.97 | 20.38 | +36% |
| Imported mesh (8,130 triangles) | off | 7.36 | 11.83 | +61% |
| Imported mesh (8,130 triangles) | on | 12.54 | 15.42 | +23% |
| Instanced scene graph | off | 17.20 | 20.09 | +17% |
| Instanced scene graph | on | 20.75 | 23.70 | +14% |
| Default Pavilion, MIS (no ReSTIR) | off | 21.35 | 21.29 | 0% |

With the benchmark's 1.61× on the UV-sphere mesh, unified ReSTIR PT's equal-time error there is
−25% (−14% with the interleaved 1.83× above).

# ReSTIR spatial neighbour selection — September 29, 2026

Compatibility-guided selection (`REFERENCES.md` `COMPATRESTIR2026`; the default for imported scene graphs through `SpatialNeighborSelection.automatic`, while procedural scenes keep uniform selection)
versus the earlier uniform selection (`PathTracerRenderer.spatialNeighbors = .uniform`),
on an Apple M4 (10-core GPU, 16 GB), macOS 27.0 (26A428), Swift 6.4. Source: `d5a449f` plus
this change (uncommitted at measurement; the committed shaders are identical).

## Equivalence and cost against `main`

`python3 tests/benchmark.py --baseline <main.swift of d5a449f> --rounds 2 --frames 12` with
`VIBE_ACCELERATION=flat`, which puts both renderers on the flat BVH (the script forces it
for the baseline). The raw report is [`PERFORMANCE-neighbors-raw.txt`](PERFORMANCE-neighbors-raw.txt).
With `VIBE_SPATIAL_NEIGHBORS=uniform` and `--output-tolerance 0`, all six scenarios gave
mean raw radiance identical to the baseline's, and timings matched within noise
(for example, Pavilion 26.29 vs 26.33 ms). Default (compatibility) mode, median GPU ms per frame, 640×480:

| Scene fixture | MetalFX | Baseline `d5a449f` | Current | Change |
| --- | --- | ---: | ---: | ---: |
| Default Pavilion | off | 26.29 | 27.83 | +5.9% |
| Default Pavilion | on | 30.89 | 32.81 | +6.2% |
| Pavilion with coated OpenPBR floor | off | 32.80 | 34.19 | +4.2% |
| Pavilion with coated OpenPBR floor | on | 38.30 | 39.38 | +2.8% |
| Cornell box | off | 11.85 | 13.51 | +14.0% |
| Cornell box | on | 15.16 | 17.12 | +12.9% |
| Default Pavilion, MIS (no ReSTIR) | off | 22.28 | 22.45 | +0.8% |
| Imported mesh (8,130 triangles), flat BVH | off | 14.94 | 16.43 | +10.0% |
| Imported mesh (8,130 triangles), flat BVH | on | 18.34 | 20.03 | +9.2% |
| Instanced scene graph, flat BVH | off | 44.56 | 48.00 | +7.7% |
| Instanced scene graph, flat BVH | on | 47.94 | 52.49 | +9.5% |

With the default hardware traversal, paired interleaved runs (16 pairs of 10 frames,
median of the per-pair ratios, MetalFX off) measured, at 640×480 and 320×240: Pavilion
+6.0% / +7.3%, Pavilion close-up — / +6.9%, coated floor +3.4% / +4.4%, Cornell +13.2% / +14.5%,
Cornell glass & mirror +10.6% / +10.8%, imported UV sphere +20.1% / +33.6%, instanced
patches +25.7% / +23.8%. Most of the extra time is spatial reuse that the uniform
selection's rejections used to skip; the selection taps and the 1/Z support test add the rest.

## Error at equal sample count and equal time

The scratch driver used for these figures is not part of the suite. It renders through the
production `render()` path at 320×240 and path depth 16. Each figure is the mean over 4
independent seed sequences of the accumulated image's MSE (linear RGB, all pixels) against
a 1,024-frame MIS reference. Equal-time figures scale by the 640×480 cost ratio above,
assuming MSE ∝ 1/frames (the 16- to 64-frame ratios measured 3.7–4.7).

| Scene | Uniform, 64 frames | Compatibility, 64 frames | Equal sample | Equal time |
| --- | ---: | ---: | ---: | ---: |
| Pavilion (default view) | 0.2879 | 0.2883 | +0.1% | +6% |
| Pavilion close-up (copper sphere, floor) | 0.8680 | 0.8708 | +0.3% | +7% |
| Pavilion, coated OpenPBR floor | 0.3457 | 0.3424 | −1.0% | +2% |
| Cornell box | 1.855e-4 | 1.726e-4 | −7.0% | +5% |
| Cornell glass & mirror | 5.283e-3 | 5.329e-3 | +0.9% | +12% |
| Imported UV sphere on a floor | 1.967e-3 | 1.178e-3 | −40% | −28% |
| Instanced bumpy patches (25 × 19,968 triangles) | 6.822e-3 | 2.673e-3 | −61% | −51% |

On the "hard" 10% of diffuse pixels (the fewest uniform-box neighbours passing the binary
test, as in the paper's Section 7), 64-frame MSE fell by 63% (sphere), 43% (patches) and 10%
(Cornell). It rose by 30% on the coated-floor Pavilion. The ASWF Standard Shader Ball has no
diffuse primary hits, so no ReSTIR spatial reuse runs there and both modes are identical.
After 4 frames at 640×480, the MetalFX display error (tone-mapped, against a 1,024-frame MIS
reference) was 6.39e-4 → 3.51e-4 on Cornell and 7.18e-4 → 7.68e-4 on Pavilion (uniform →
compatibility); after 16 frames it was 3.93e-4 → 3.85e-4 and 8.59e-4 → 8.66e-4. Mean-radiance bias against MIS for both modes is listed under `COMPATRESTIR2026` in
`REFERENCES.md`: compatibility mode is closer to MIS in six of seven scenes.

# Renderer performance — September 28, 2026 (acceleration structure)

Measured with `python3 tests/benchmark.py --baseline <main.swift of 192724f> --rounds 3 --frames 12
--report tests/PERFORMANCE-raw.txt` (run through the suite's GPU slot lock, no other GPU suite
running). The unedited report, including every per-run mean radiance, is committed as
[`PERFORMANCE-raw.txt`](PERFORMANCE-raw.txt). "Baseline" is the shaders of `192724f` (the flat
median BVH) compiled against the current host code, which gives the baseline renderer the flat
mesh layout (`MeshAcceleration.flat`); "current" is this change with its default traversal.

## Environment

| | |
| --- | --- |
| Source | `192724f` (`main`) plus the acceleration-structure change (uncommitted at measurement; the committed source is identical) |
| Device | Apple M4 (10-core GPU), 16 GB unified memory |
| System | macOS 27.0 (26A428), Apple Swift 6.4 (`-O`, arm64) |
| Default traversal | hardware (`MaterialLibrary.hardwareWatertight`: 0 leaks on this device) |
| Thermal state | fair (1) at the end of the run |

## Method

- Every frame goes through the production `PathTracerRenderer.renderFrame` path (the
  `render()` helper in `tests/GPUChecks.swift`): pass 1 G-buffer/ReSTIR temporal, pass 2
  shading, MetalFX when enabled, and display tone mapping.
- 640×480, preview scale 1, path depth 16, default sun/sky, default camera of each
  scene. Strategy ReSTIR DI+GI unless marked MIS.
- Each run starts from a reset accumulation and the same jitter/seed sequence, renders 12
  frames and times frames 5–12 (GPU command-buffer start to end, no CPU readback). Three
  rounds, interleaved with the baseline, so each median is over 24 frames.
- The imported-mesh fixture is scene 6 with a generated 8,130-triangle UV sphere on a floor
  quad (a graph-less mesh). The instanced fixture, new with this change, is a scene graph of 25
  rotated, scaled instances of one bumpy 19,968-triangle patch (499,200 rendered triangles, the
  most the flat BVH of `192724f` could render).

## Results (median GPU ms per frame; min–max in the raw report)

| Scene fixture | Strategy | MetalFX | Baseline (flat BVH) | Current | Change |
| --- | --- | --- | ---: | ---: | ---: |
| Default Pavilion (scene 0) | ReSTIR | off | 33.58 | 31.06 | −7.5% |
| Default Pavilion (scene 0) | ReSTIR | on | 38.88 | 36.55 | −6.0% |
| Pavilion with coated OpenPBR floor | ReSTIR | off | 42.79 | 40.76 | −4.7% |
| Pavilion with coated OpenPBR floor | ReSTIR | on | 48.23 | 46.14 | −4.3% |
| Cornell box (scene 1) | ReSTIR | off | 13.51 | 12.98 | −3.9% |
| Cornell box (scene 1) | ReSTIR | on | 18.24 | 17.81 | −2.4% |
| Default Pavilion (scene 0) | MIS | off | 27.12 | 25.33 | −6.6% |
| Imported mesh (scene 6, 8,130 triangles) | ReSTIR | off | 14.71 | 8.20 | −44% |
| Imported mesh (scene 6, 8,130 triangles) | ReSTIR | on | 19.13 | 12.45 | −35% |
| Instanced scene graph (25 × 19,968 triangles) | ReSTIR | off | 49.94 | 15.71 | −69% |
| Instanced scene graph (25 × 19,968 triangles) | ReSTIR | on | 58.74 | 20.01 | −66% |

Every scenario's mean raw radiance agrees with the baseline within the 5% tolerance. Scenes
0–5 run kernels compiled without the mesh code (`VIBE_MESHES=0`, see below), which is why they
are slightly faster than the baseline, whose kernels still carried the flat BVH. Figures
describe these fixtures on this machine; compare figures within one run.

With the software traversal forced (`VIBE_ACCELERATION=twoLevel`, same session, three rounds;
report not committed), the two scene-6 fixtures measured 13.96 vs 14.74 ms (imported mesh) and
46.21 vs 50.92 ms (instanced), MetalFX off: the two-level SAH hierarchy alone is 5–9% faster on
these fixtures, and hardware traversal accounts for the rest.

## Acceleration structure selection

The gate compared three candidates (prototype kernels using the renderer's exact
`intersect_mesh_triangle`, `mesh_box_ray` and `mesh_node_hit` code; 1,600,000 rays per run;
`primary` = camera rays, `diffuse` = random directions from the primary hits). GPU ms:

| Scene (triangles) | Rays | Median BVH (before) | Binned SAH, binary | Binned SAH, 4-wide (adopted) | Metal boxes + software test | Metal triangles |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Curved patch (999,698) | primary | 10.45 | 5.89 | 5.92 | 4.39 | 1.46 |
| Curved patch (999,698) | diffuse | 22.22 | 17.23 | 13.83 | 19.17 | 1.89 |
| Triangle soup (500,000) | primary | 28.63 | 31.77 | 24.28 | 185.90 | 2.25 |
| Triangle soup (500,000) | diffuse | 44.69 | 46.72 | 33.46 | 202.96 | 2.67 |
| Floor + 400 thin pillars (339,200) | primary | 45.50 | 6.57 | 7.21 | 13.65 | 1.25 |
| Floor + 400 thin pillars (339,200) | diffuse | 62.67 | 17.51 | 12.32 | 20.80 | 1.64 |

Leaf size 2 was fastest (leaf size 4: patch 6.55/15.36, soup 25.61/37.93, pillars 7.58/13.69;
leaf size 8 slower still); 32 bins instead of 16 changed nothing. A quantized 80-byte 4-wide node
(`REFERENCES.md` `CWBVH2017`) was 7–12% slower than the 128-byte float node. The
4-wide binned-SAH build of the 1,000,000-triangle patch takes 104 ms on the CPU (the median
build 485 ms). "Metal boxes + software test" (one bounding box per SAH leaf, the watertight test
in an `intersection_query`) is exact but not reliably faster than software.

Metal's triangle intersector was 4–13× faster than the adopted software hierarchy but is gated on watertightness (`METALRT`): rays
aimed at shared edges of a curved patch leaked through packed float3 vertices (20 of 14,598 at
16×16 cells, 71 of 242,694 at 64×64, 309 of 3,919,878 at 256×256; similar for welded indexed
vertices, 1 km offsets and 1 mm scale), and never through the unwelded `MeshTriangle` layout the
renderer now uses (all of those fixtures, compacted or not, `preferFastIntersection` or not,
identity or rotated/scaled instances). With that layout the hardware traversal passed every other
gate check as well (`tests/Fix_accel.swift`, and the whole suite with
`VIBE_ACCELERATION=hardware`), so it is the default where the run-time probe finds no leak.

## Large instanced scene (`tests/Fix_accel.swift`)

40 instances of a 199,712-triangle patch (7,988,480 rendered triangles, 16× the former
500,000-triangle cap), 320×240, MIS, 12 frames (median of frames 5–12), same run:

| | Software two-level | Hardware | Flat BVH |
| --- | ---: | ---: | ---: |
| Mesh GPU memory | 30.4 MiB | 48.5 MiB | refused (975 MiB of flattened triangles alone) |
| Build | 43 ms | 73 ms | — |
| Median frame | 8.04 ms | 3.28 ms | — |

Five instances (998,560 rendered, within the flat BVH's limit): flat 551 ms build, 2.85 ms per
frame, 145.9 MiB; software two-level 36 ms, 2.26 ms, 30.4 MiB; identical mean radiance. Transform,
visibility and binding edits rebuild no asset hierarchy (checked by counters in
`tests/Fix_accel.swift`).

## Kernels without mesh code (scenes 0–5)

With the two-level and hardware traversal inlined into every kernel, scenes 0–5 (which never
trace a mesh) were 13–17% slower than the baseline in paired runs (Pavilion 35.92 vs 31.56 ms).
Compiling the same source a second time with the macro `VIBE_MESHES=0` removes the dead mesh
code; those kernels (`PathTracerRenderer.proceduralKernels`) measured at or below the baseline
(table above). The second library costs about 0.7 s of shader compilation plus about 7.8 s of
pipeline creation on the first launch after a shader change; the Metal shader cache serves later
launches.

## Watertight intersection cost (imported meshes)

Commit `9f80023` replaced the Möller–Trumbore-style mesh test with the watertight algorithm
of Woop, Benthin and Wald (`REFERENCES.md` `WOOP2013`). The new test transforms each vertex
into the ray's sheared frame, evaluates three edge functions without FMA contraction, and
traverses boxes enlarged by a per-ray rounding bound. A paired run with the shaders of
`a0586f2`, the commit before the change, isolates the cost:
`--baseline <a0586f2 main.swift> --rounds 3 --frames 12`, same session, interleaved rounds.
That run's report is not committed.

| Imported mesh (8,130 triangles) | Before (`a0586f2`) | After (`84db5e3`) | Change |
| --- | ---: | ---: | ---: |
| MetalFX off | 12.09 | 13.30 | +1.21 ms (+10%) |
| MetalFX on | 15.82 | 17.37 | +1.55 ms (+10%) |

Only scene 6 traces mesh triangles, and the cost grows with the number of mesh triangles
tested per ray. For the other fixtures, whose code paths differ only in the MetalFX guide
kernel, the paired run measured −0.8 to +0.1 ms between baseline and current. The one
exception is the coated floor with MetalFX off: 33.19 ms vs 35.14 ms, with a current maximum
of 37.73 ms. The main run above measured 33.26 ms for it, so this is run-to-run noise. The imported-mesh
fixture's mean raw radiance changed from 0.6370 to 0.6186 (−2.9%) with the new test; both
variants are deterministic across rounds, and the difference is within the benchmark's
default 5% output tolerance.

## Before/after comparisons

`--baseline previous/main.swift` compiles a previous version's embedded shaders against the
current host code and interleaves both. It is accepted only if the baseline's MSL
`Uniforms` size and every field offset (304 bytes), the material argument-buffer length
and the kernel bindings match what the host binds, and each scenario's mean raw radiance
agrees within `--output-tolerance` (default 5%); otherwise no timings are printed.

The audit base `7a54652` is rejected by that check: its `Uniforms` has a `padding` field
where the host writes `reservoirHistoryReset` and no `reservoirHistory`, so a paired base-versus-remediation
comparison with the current host code is not meaningful, and none is reported here.
