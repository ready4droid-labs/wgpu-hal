# wgpu-hal 30.0.2 with one patch

The crate as published on crates.io (first commit), plus one change taken from
wgpu 31.0.0, `src/vulkan/swapchain/native.rs`: on Windows with Vulkan, the CPU
waits for the next swapchain image only with vsync on (`Fifo`, `FifoRelaxed`).
30.0.2 also waits with vsync off, where it only adds latency and lowers the
frame rate (https://github.com/gfx-rs/wgpu/issues/9559).

Not needed any more once on wgpu 31 or later.

License: MIT or Apache-2.0, as wgpu (`LICENSE.MIT`, `LICENSE.APACHE`).
