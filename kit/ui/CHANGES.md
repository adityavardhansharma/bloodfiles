# Where this comes from

Blood's official `ui` package, commit 5c5e48d0f319afa7e6393da1cc7ceae956d1d148 of 22 December 2026, under the MIT licence in `LICENSE`.

# What is different here

- `host/abi.blood`: `ui.WindowHost` is a plain service instead of an `extern` one, so a window host can be written in Blood (`kit/host`). The functions are the same, without `poll_live` and the C header generator.
- `window/shell.blood`, `app/runner.blood`: no callback for resizing inside a system loop. Only macOS and Windows have such a loop. `Window.bind_external`, which takes a raw Mac texture, is gone.
- Left out: the C, Objective-C and JavaScript hosts, the tests, and the `web`, `android`, `terminal`, `inbox`, `desktop` and `examples` packages.
- `@budget(max_heap_allocs: 0)` is gone everywhere: the window host counts as part of the caller now, and it allocates (events, letters, tiles).
- `on_click`, `on_key` and the like after a trailing block belong to the whole container, as `on_input` does, not to what was declared last inside it: a button is as large as it looks.
