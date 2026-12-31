# Computer Use Skill (Windows desktop) — DeepSeek harness schema

This skill exposes the official DeepSeek Computer Use contract for a **non-PTC**
harness: normalized coordinates, a single `computer_action` dispatch tool and a
screenshot tool. Official DeepSeek Harness (DSH) uses `cua_run_code` (sandboxed
TypeScript PTC) on capable hosts; this shizoscript harness cannot execute
arbitrary TypeScript, so it uses the **Discrete Tool Schema** counterpart with
the same action vocabulary and coordinate semantics. `desktop_zoom` is a local
inspection helper added on top of that contract for this harness.

## Tools

| Tool | Purpose |
|---|---|
| `desktop_state` | Capture the monitor under the cursor, preprocess it for the active vision model and deliver the screenshot image + dimensions to the model. |
| `desktop_zoom` | Zoom into a normalized rectangle of the latest screenshot and deliver a magnified crop so the model can inspect details. |
| `computer_action` | Perform one mouse/keyboard action on the latest visual observation. Always capture a screenshot before using coordinates. |

`desktop_zoom` parameters (additional properties are rejected; all required):

| Parameter | Type | Meaning |
|---|---|---|
| `x1`, `y1`, `x2`, `y2` | integer 0–999 | Normalized rectangle corners relative to the latest screenshot (`x1 < x2`, `y1 < y2`; zero-area rectangles are refused). The crop is enlarged to the active vision token budget. |

Following `computer_action` coordinates refer to the zoomed crop, not the full monitor, until `desktop_state` captures the full desktop again. Crops are taken from the original raw monitor-sized screenshot BMP, so a zoom of a zoomed view nests correctly.

`computer_action` parameters (additional properties are rejected):

| Parameter | Type | Meaning |
|---|---|---|
| `action` | string enum (required) | `left_click`, `right_click`, `double_click`, `move`, `drag`, `scroll`, `type`, `key_press` |
| `x`, `y` | integer 0–999 | Normalized point (`[0,0]` = top-left, `[999,999]` = bottom-right) relative to the latest screenshot. |
| `end_x`, `end_y` | integer 0–999 | Normalized destination for `drag`. |
| `text` | string | Literal text for `type`, or key combination for `key_press` (e.g. `Enter`, `Ctrl+c`). |
| `scroll_delta_y` | integer | Vertical scroll amount; positive = down, negative = up. |

## Behavioral rules

1. **Accessibility-first hierarchy.** A DeepSeek model prefers inspecting the
   accessibility tree and calling `invoke(elementId)` over coordinate clicks.
   On this Windows harness no accessibility handle API is exposed, so use
   coordinates for controls without an accessibility handle (canvas elements,
   custom web widgets, images, native apps). Keep this hierarchy in mind if an
   accessibility bridge is added later.
2. **No blind coordinates.** Call `desktop_state` and receive the visual
   observation before emitting any coordinate action. Do not reuse coordinates
   from an older screenshot; capture a fresh screenshot after an action and
   before the next one.
3. **Dispatch evidence is not verified completion.** After `computer_action`,
   call `desktop_state` again to inspect the resulting UI. A zoomed observation
   uses the crop as the current coordinate view; call `desktop_state` to reset
   coordinates back to the full monitor before continuing or verifying.

## Coordinate system (official DeepSeek-V4.1-Flash-1214)

The canonical coordinate mode is **normalized integers `[0, 999]`**
(equivalent to `relative: true` in the DSH SDK) relative to the current visual
view (`desktop_state` full monitor or the latest `desktop_zoom` crop):

```
x_real = round((x / 999) * W_view)   + view_x
y_real = round((y / 999) * H_view)   + view_y
```

`W_view` / `H_view` are the physical pixels of the current view rectangle
(the full monitor for `desktop_state`, or the cropped monitor region for
`desktop_zoom`), and `view_x` / `view_y` are its offsets inside the monitor's
captured raw bitmap. `x_real` / `y_real` are added to the monitor's
virtual-screen origin. `[0,0]` is the top-left corner; `[999,999]` is the
bottom-right corner (clamped to `W_view - 1`, `H_view - 1`). Normalized
coordinates remain correct across image downscaling, display DPI scaling,
secondary monitors, and zoom crops.

**Absolute pixels (`relative: false`) compatibility.** The model-facing schema
advertises normalized coordinates only, because the vision encoder may resize
the image and absolute coordinates would otherwise refer to an unknown image
size. Models that emit absolute pixels in the delivered image are nevertheless
tolerated when any coordinate falls outside `0..999`; such points are mapped
through the exact sent image dimensions `W_img` / `H_img`:

```
x_real = view_x + round(x * (W_view / W_img))
y_real = view_y + round(y * (H_view / H_img))
```

This is exact only when the harness knows the image size the model saw (see
next section). Use normalized coordinates whenever possible.

`desktop_zoom` maps its rectangle corners with the same normalized formula,
clamping to the current view and converting to the raw monitor crop rectangle.
Repeated zoom calls use the previous crop as the coordinate view (nested zoom).
If any corner falls outside `0..999`, all four corners use the absolute-pixel
mapping through the latest delivered image dimensions.

## Image preprocessing and token budget

DeepSeek-V4.1-Flash-1214 uses a patch-based vision encoder: 14 × 14 px patches
with 3 × 3 spatial merging, so the effective patch stride is **42 px** and each
visual token covers 42 × 42 px. The per-image token budget is capped at
**1024 tokens** (`1,806,336` total pixels). Screenshots above this budget are
resized by the server too; a naive harness that maps model output against the
raw screenshot then misclicks.

`desktop_state` therefore preprocesses screenshots **on the client before
sending them** (`vision_resize.shio`):

1. captures the 24-bit BMP screenshot from Windows;
2. applies the active vision resize strategy to the bitmap (Lanczos) — for
   DeepSeek models the default strategy snaps dimensions to 42 px multiples and
   fits the 1024-token budget while preserving aspect ratio;
3. converts the bitmap pixels to JPEG (DeepSeek accepts JPEG/PNG/GIF/WebP, but
   the BMP produced by Win32 is not accepted; JPEG also saves bandwidth);
4. delivers the exact sent dimensions to the model and records them as
   `W_img` / `H_img` together with the physical monitor geometry and the
   current view rectangle (`last_view_x/y/w/h`).

This is interchangeable for future models: the strategy is selected by name,
not hard-coded at call sites. Configure it in a model config:

```json
"vision": {"strategy": "deepseek_v41", "patch_stride": 42, "max_image_tokens": 1024, "encode_quality": 90}
```

`ModelConfig.from_json` also accepts the flat aliases `vision_strategy`,
`vision_patch_stride` and `vision_max_image_tokens` (or `vision_max_tokens`)
and normalizes them into that nested object; `to_json` writes the nested form.
An empty `vision` policy is omitted from serialized model configs.

- `strategy: "auto"` selects `deepseek_v41` for model names containing
  `deepseek`, and `none` otherwise.
- `none` sends the raw pixel dimensions unchanged.
- New model geometry registers another strategy with `vision_strategy_register`
  in `vision_resize.shio`; `vision_policy_for(agt)` resolves it from the model
  config. No coordinate code changes.
- If a server resizes an image that was sent raw (`none`), normalized
  coordinates still map correctly; absolute pixel output may be wrong because
  `W_img` is unknown. For absolute mode pick/register the matching strategy.

### Zoom crops

`desktop_zoom(x1, y1, x2, y2)` uses the same active policy to enlarge a crop:

- corners are normalized integers [0,999] relative to the current visual view;
  the region is clamped to that view and mapped to raw monitor pixels;
- the crop is taken from the raw monitor-sized screenshot BMP saved by
  `desktop_state`, so it is the exact image the model previously saw at full
  physical resolution (and repeated zooms nest within the previous crop);
- `vision_zoom_plan` enlarges a crop that fits inside the token budget to fill
  it: scale is capped at 16× and 8192 px per side, dimensions are snapped to
  patch multiples and decremented if the token count exceeds the cap. A crop
  already above budget is handed to the active strategy to downscale as for a
  full screenshot;
- the crop is resized with Lanczos, converted to JPEG and injected with its
  crop bounds, exact sent dimensions, tokens and strategy. The prompt tells the
  model that `computer_action` coordinates now refer to this zoomed crop;
- `desktop_state` resets the view to the full monitor. `desktop_zoom` fails
  before a screenshot, for missing corners or zero-area rectangles, and if the
  raw screenshot file does not match the recorded geometry.

## Screenshots and monitors

`desktop_state` captures the monitor under the cursor (default Win32 behavior),
including the taskbar and cursor. The screenshot is monitor-local; mouse
coordinates are virtual-screen coordinates, so the captured monitor's `x,y`
origin is added back when mapping. Captures are physical pixels, matching
`win32.monitors()` coordinates and DPI scaling (including secondary monitors).

## Scroll note

This Win32 build exposes mouse buttons and keyboard input, not a mouse-wheel
primitive. `scroll` moves to the point if provided and sends `PageDown` /
`PageUp` (positive `scroll_delta_y` = down) as the keyboard fallback. If a
native wheel primitive is added later, swap the implementation inside
`scroll_by_key` without changing the schema.

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | this document (returned by `read_skill`) |
| `SKILL.shio` | tool registration, coordinate contract, zoom crop + action dispatch |
| `vision_resize.shio` | interchangeable resize strategies, zoom targeting + JPEG encoding |
| `skill_selftest.shio` | schema, geometry, zoom, strategy, bitmap/JPEG, live capture/zoom and validation tests (`shz skill_selftest.shio`) |
| `blind_contract_test.shio` | independent spec-only contract tests for rounding, resizing, mapping, validation and schema |
| `desktop_zoom_blind_test.shio` | independent spec-only contract tests for view-aware mapping, zoom planning, schema and desktop_zoom tool behavior |
| `summary.md` | one-line skill list summary |