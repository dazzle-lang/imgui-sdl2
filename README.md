# Dear ImGui's SDL 2 platform for Dazzle

[Dear ImGui](https://github.com/ocornut/imgui) 1.93.1's SDL 2 platform backend,
`imgui_impl_sdl2`, for [Dazzle](https://github.com/dazzle-lang/Dazzle), over the
[imgui](https://github.com/dazzle-lang/imgui) and [sdl2](https://github.com/dazzle-lang/sdl2)
bindings: it feeds an `imgui::Context` an `sdl::Window`'s size, the time, the mouse, the
keyboard, text, game controllers and the clipboard, from SDL's own events, and sets the
mouse cursor ImGui asks for. A renderer backend draws each frame beside it:
[`imgui-opengl3`](https://github.com/dazzle-lang/imgui-opengl3), or a program's own.

```toml
[dependencies]
sdl           = { git = "https://github.com/dazzle-lang/sdl2", version = "0.2.0" }
imgui         = { git = "https://github.com/dazzle-lang/imgui", version = "0.1.0" }
imgui_sdl2    = { git = "https://github.com/dazzle-lang/imgui-sdl2", version = "0.1.0" }
imgui_opengl3 = { git = "https://github.com/dazzle-lang/imgui-opengl3", version = "0.1.0" }
std           = { open = true }
```

It needs `dz` built from Dazzle's `master` of 2026-12-20 or later.

```dz
let window = sdl::Window::create("Game", sdl::WINDOWPOS_CENTERED, sdl::WINDOWPOS_CENTERED, 1280, 720, .{ .OPENGL, .RESIZABLE }) or panic!("{}", sdl::get_error())
let gl = window.gl_create_context() or panic!("{}", sdl::get_error())
let mut ctx = imgui::Context::create()
let mut platform = imgui_sdl2::Platform::for_opengl(&mut ctx, &window, &gl) or { e -> panic!("{}", e.message) }
let mut renderer = imgui_opengl3::Renderer::create(&mut ctx) or { e -> panic!("{}", e.message) }
while running {
    loop {
        let e = platform.poll_event() or break
        // …the program's own handling, where !ctx.wants_mouse() and !ctx.wants_keyboard()
    }
    renderer.new_frame()
    platform.new_frame()
    ctx.new_frame()
    // …windows and widgets…
    let data = ctx.render()
    renderer.render(&data)
    window.gl_swap()
}
```

[`examples/opengl3`](examples/opengl3) is a whole program: a panel whose slider and colour
change the background, and ImGui's demo window.

`dz build` fetches these modules, ImGui, the backend's source and SDL, at the commits your
project's `dazzle.lock` pins, and builds the backend against the ImGui and the SDL the two
bindings build, for Windows, Linux and macOS, from the recipe in [`dazzle.toml`](dazzle.toml).

## What is reviewed

The binding is [`src/sdl2.dz`](src/sdl2.dz), written by hand against the backend's header in
ImGui 1.93.1; each function's doc comment names the one it calls.

- **A `Platform` is the backend on the context**, from `Platform::for_opengl` or
  `Platform::for_other` until it is dropped, which shuts it down. Starting one panics in a
  frame or on a context with a platform already, and is an error where SDL refuses it. The
  context panics if it is dropped while a platform runs on it, so a program makes the
  platform after it, and Dazzle drops the platform first.
- **It holds a share of its window**, `sdl::Window::share`, so the window stays open for as
  long as the backend reads it, whatever the program drops.
- **Events go through it**: `platform.poll_event()` feeds each of SDL's events to ImGui and
  returns it as `sdl::poll_event` does, and `platform.process_event(&raw)` feeds one a
  program polled itself, `sdl::poll_raw_event()`.
- **Game controllers and mouse capture** are `set_gamepad_mode` and
  `set_mouse_capture_mode`, enums of the binding's own; the display's scale is
  `content_scale_for_window` and `content_scale_for_display`.

**What is not bound** says so in a `// Not bound:` comment: the Vulkan, Direct3D and Metal
starts, which are `for_other` but for a flag no renderer backend in Dazzle reads yet; the
SDL_Renderer start, for a backend with no binding yet; and controllers handed over by hand.

## Working on it

`dz test` runs the tests on SDL's `dummy` video driver, which needs no display. `dz run
examples/opengl3` opens the example's window; `--frames 5` quits after five frames, as CI
runs it under a virtual display on Linux.

ImGui is under the MIT licence, and so is this binding ([LICENSE](LICENSE)).
