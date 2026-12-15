# merian-plugin-quake

A path tracer for Quake bridging [Quakespasm](https://github.com/LDAP/quakespasm) to [merian](https://github.com/LDAP/merian).

<p align="center">
  <img src="images/demo.avif" width="960" />
  <br />
  <a href="images/demo.mp4">MP4</a>
</p>
<p align="center">
  <img src="images/alk_start.jpg" width="24%" />
  <img src="images/ad_tears.jpg" width="24%" />
  <img src="images/ad_sepulcher.jpg" width="24%" />
  <img src="images/ad_grendel.jpg" width="24%" />
</p>

Credits: start from Alkaline; ad_tears, start, ad_sepulcher, ad_azad, ad_grendel from Arcane Dimensions; start from The Immortal Lock; start from Quake Brutalist Jam III.

Note: Proper volume handling and transparency needs `--denoiser dlss_volume` and a NVIDIA GPU currently.

## Build

The plugin is built as a merian subproject:

```bash
git clone --recursive https://github.com/LDAP/merian
cd merian
git clone --recursive https://github.com/LDAP/merian-plugin-quake subprojects/merian-plugin-quake
meson setup build --buildtype release
meson compile -C build
```

The plugin shares merian's build configuration, so pass `--buildtype` to merian, not to the plugin.
For `--denoiser oidn`, configure merian with `-Doidn=enabled` (downloads the weights of Open Image
Denoise) and add [denox](https://github.com/kistenklaus/denox) to `PATH`.
For `--denoiser dlss`, configure merian with `-Ddlss=enabled` (downloads the NVIDIA NGX SDK).

## Run

You need the Quake game data: a directory containing `id1/pak0.pak` and `id1/pak1.pak`, plus the
directories of any mods (e.g. `ad` for Arcane Dimensions, `alk` for Alkaline).

```bash
python examples/graph_run.py subprojects/merian-plugin-quake/quake.json -basedir <quake dir> +map e1m1
python examples/graph_run.py subprojects/merian-plugin-quake/quake.json --denoiser dlss -basedir <quake dir> -game ad +map ad_tears
```

Everything after the graph that is not an option below is the Quake command line.

### Options

- `--renderer <pt|pt_mcpg|pt_ssmm|restir_di|restir_pt>`: the renderer (default `pt_mcpg`).
- `--denoiser <svgf|oidn|dlss|svgf_volume|oidn_volume|dlss_volume>`: the denoiser (default `svgf`); the `_volume`
  variants also trace the fog.
- `--max-path-length <n>`, `--spp <n>`: path-traced renderers.
- `--quality <ultra_fast|fast|default|quality|ultra_quality>`, for the `dlss` denoisers (which
  default to `default`):
    - `ultra_quality`: 2 samples per pixel at full resolution.
    - `quality`: traces at full resolution.
    - `default`: traces at 3/4 resolution and lets DLSS upscale.
    - `fast`: like `default`, with lights drawn in the scatter mixture instead of resampled.
    - `ultra_fast`: like `fast` at 1/2 resolution with 1 diffuse bounce, and ends paths in the
      irradiance cache (not available with `--renderer pt`).
- `--mixin imgui`: the ImGui overlay with the graph's settings.


`--help` after `quake.json` lists all options of the graph.
