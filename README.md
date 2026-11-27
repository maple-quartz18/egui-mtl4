# egui-mtl4

**Experimental egui painter for Apple Metal 4.**

`egui-mtl4` translates egui's textured meshes into Metal 4 render commands.
It is designed to work with
[`metal-rust`](https://github.com/maple-quartz18/Metal-Rust), which provides
the safe Rust interface to Metal and Metal 4:

```text
egui
  -> egui-mtl4::Painter
  -> metal-rust
  -> Metal 4 / CAMetalLayer
```

This is a separate crate rather than part of the low-level binding. Projects
that only need Metal can use `metal-rust`; projects that need an egui overlay
can use both crates together.

## Installation

Use the Git repositories while the API is experimental:

```toml
[dependencies]
egui = "0.36"
metal-rust = { git = "https://github.com/maple-quartz18/Metal-Rust" }
egui-mtl4 = { git = "https://github.com/maple-quartz18/egui-mtl4" }
```

The crate pins the Metal-Rust fork revision used by its tested build. Update
both dependencies together when changing the Metal 4 API contract.

## Integration

Create the Metal device, Metal 4 command queue, and `CAMetalLayer` in the host
application:

```rust
let mut painter = egui_mtl4::Painter::new(&device)?;
painter.set_linear_texture_ids([scene_texture_id]);

painter.render(
    &layer,
    &queue,
    &layer_residency,
    [width, height],
    pixels_per_point,
    &clipped_egui_primitives,
    &mut textures_delta,
)?;
```

`Painter` owns egui-uploaded textures and three in-flight upload slots. The
host owns the window, drawable presentation, command queue, and the residency
set containing external scene textures. External textures must be created on
the same `metal_rust::Device` and remain alive until submitted work completes.

## Current Limits

- Textured egui meshes are supported.
- Custom egui paint callbacks are not supported.
- Each frame slot currently has a 4 MiB vertex buffer.
- Requires macOS 26 and a Metal 4-capable GPU.
- The crate is GPL-3.0-only because it was extracted from SixNG. See
  `LICENSE`.
