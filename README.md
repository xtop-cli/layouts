<h1 align="center">
<img src="https://raw.githubusercontent.com/xtop-cli/web/main/public/img/logo.png" width="100px" alt="Xtop logo" />Layouts</h1>

Data-driven **layout** definitions for the [xtop](https://github.com/xtop-cli/xtop)
TUI system monitor.

Layouts are plain **JSONC** files: a recursive tree of splits and widget
leaves. The layout model, JSONC loader and layout modes live inside the xtop
kernel (`xtop/src/core/layout`). The historical `xtop-layout` crate under
`src/` is the implementation crate this repository grew around: it is **not
published** and it is **not a public Rust API**. The kernel does not link it,
and consumers never add an `xtop-layout` dependency; user layouts are JSONC
files loaded from the platform config directory.

The kernel embeds only the native `Base` layout (a single `base` widget drawn
from sinf data). Every layout shipped by this repository is a catalog asset
installed on demand with `xtop layout download <name>` (alias
`xtop layout install <name>`).

## Layout structure

```
xtop-cli/layouts/
  src/                  historical xtop-layout crate source (not published, not an API)
  layouts/
    default/            10 shipped catalog JSONC layouts: Dashboard, six modes,
                        three detail presets (none embedded by the kernel)
    custom/             community layouts (catalog assets, via PR)
```

### Default catalog files

| File | `"name"` | Composition at 100x34 (31 body rows) | Widgets |
|---|---|---|---|
| `dashboard.jsonc` | `Dashboard` | header → two-column monitor band → processes | header, cpu, memory, storage, network, processes |
| `vertical.jsonc` | `Vertical` | stacked header, cpu, memory, storage, network, processes | header, cpu, memory, storage, network, processes |
| `horizontal.jsonc` | `Horizontal` | header → side-by-side cpu/memory/storage/network | header, cpu, memory, storage, network |
| `cpu_focus.jsonc` | `CPU Focus` | header → tall cpu → processes | header, cpu, processes |
| `memory_focus.jsonc` | `Memory Focus` | header → tall memory → processes | header, memory, processes |
| `network_focus.jsonc` | `Network Focus` | header → network + disk_io → processes | header, network, disk_io, processes |
| `process_focus.jsonc` | `Process Focus` | header → stat strip → processes | header, cpu, memory, storage, network, processes |
| `detail_dashboard.jsonc` | `Detail Dashboard` | header → 18-row monitor band (cpu left, 36% side column of summary/sensors) → 13-row full-width processes | header, cpu, summary, sensors, processes |
| `detail_network.jsonc` | `Detail Network` | header → 22-row band (network per-iface box + summary/disk_io/memory column) → 9-row processes | header, network, disk_io, summary, memory, processes |
| `detail_processes.jsonc` | `Detail Processes` | header → 8-row stat strip (summary/cpu/memory/storage/network) → 23-row full-height processes | header, summary, cpu, memory, storage, network, processes |

The three detail presets showcase per-widget `options` (DR-UX6). `summary`
(load/uptime/process-count panel) and `sensors` (per-core temperature heat
view) are the UX8.4 widget-wave arrivals placed by the UX8.5 presets; names
resolve at render time like every other widget id, so a layout can reference
them before a runtime widget addon provides them. The catalog records each
file's id, display name, category, version, author, license, URL and SHA-256.

## Use

Layouts are data, not a Rust dependency. Install one from the official
catalog, or copy a JSONC file into the user layouts directory:

```sh
xtop layout download "Dashboard"     # or any catalog id/display name
xtop layout set "Dashboard"
xtop layout check my_layout.jsonc
```

```jsonc
{
  "name": "My Layout",
  "root": {
    "direction": "vertical",
    "areas": [
      { "widget": "header", "size": 3 },
      { "widget": "cpu", "size": "45%" },
      { "widget": "processes", "size": "*" }
    ]
  }
}
```

`size` accepts a fixed number of rows/columns, a percentage (`"45%"`) or
`"*"`/omitted for the remaining space. Widgets are referenced by name; the
kernel decides which renderer each name maps to at render time.

## Documentation

- `docs/layout-schema.md` — formal JSONC layout schema (document structure,
  area grammar, constraint syntax, comments dialect, base and catalog assets).
- `docs/authoring.md` — step-by-step guide: writing, validating and
  installing layouts, widget ids, modes and terminal-size thresholds.
- `docs/decisions.md` — historical design decision log (DR-3, unvalidated
  widget ids, name-based merging).

## Personalization model

1. **Base**: only the native `Base` layout is embedded in the kernel. It is
   seeded as `layouts/base.jsonc` on first run (or with `xtop --gen-config`)
   and can be overridden by a file with the same `"name"`.
2. **Catalog assets**: every layout in this repository — Dashboard, the six
   mode layouts and the three detail presets — is external. Install one with
   `xtop layout download <name>` (or `xtop config download --all`); the file
   lands in the user layouts directory with version, author and license
   metadata recorded in `assets.json`.
3. **Overrides**: edit a file whose `"name"` matches an installed layout and
   it replaces it in place; `--force` is required to replace a downloaded
   file through the CLI.
4. **New layouts**: any extra JSONC file in the directory shows up as an
   additional layout.
5. **Community**: share layouts via PR to `layouts/custom/`; users install
   them by catalog name.

## License

GPL-3.0-or-later. See [LICENSE](LICENSE). User-contributed layouts remain under the license chosen by their authors; see the license note.
