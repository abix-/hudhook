# Local patch: IDXGISwapChain1::Present1 hook for DX11

## Why

Upstream hudhook v0.9.0 only hooks `IDXGISwapChain::Present` (vtable
slot 8). It does NOT hook `IDXGISwapChain1::Present1` (DXGI 1.2,
slot 22 on the IDXGISwapChain1 vtable).

Several modern engines call Present1 instead of Present:

- **SDL3's D3D11 renderer** (`src/render/direct3d11/SDL_render_d3d11.c:2835`)
  unconditionally calls `IDXGISwapChain1_Present1`.
- Games that opt into dirty-rect / scroll-rect presentation for
  efficiency.

For these games, hudhook installs hooks successfully (apply() returns
Ok) but the render callback never fires because the game never goes
through the Present trampoline. Frame counter stays at 0.

## What the patch changes

`src/hooks/dx11.rs` only. Backwards compatible: Present hook is still
installed; Present1 is installed in ADDITION when DXGI 1.2+ is
available (universal on Windows 7 SP1+, so effectively always).

Concretely:

- New type alias `DXGISwapChain1Present1Type`.
- `Trampolines` struct gains an `Option<DXGISwapChain1Present1Type>`
  field.
- New `dxgi_swap_chain1_present1_impl` mirroring
  `dxgi_swap_chain_present_impl`. Casts `IDXGISwapChain1` to the base
  `IDXGISwapChain` for the shared `render()` helper.
- `get_target_addrs` returns the Present1 fn pointer when the dummy
  swap chain supports `IDXGISwapChain1::QueryInterface`.
- `ImguiDx11Hooks` now stores `Vec<MhHook>` instead of `[MhHook; 2]`
  so the variable hook count (2 or 3) is expressible.

## How to drop the patch

When upstream hudhook lands an equivalent fix:

1. Delete `vendor/hudhook/`.
2. Remove the `[patch.crates-io] hudhook = { path = "vendor/hudhook" }`
   block from the workspace root `Cargo.toml`.
3. Remove `vendor/hudhook` from the workspace `exclude` array.
4. Bump the `modforge/Cargo.toml` hudhook version to the upstream
   release that includes the fix.
5. `cargo update -p hudhook` to refresh `Cargo.lock`.

## Upstream PR

TBD. Until that lands we maintain this local fork. The patch is
minimal (~50 LOC) and surgical (one file).
