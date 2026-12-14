# Tauri Plugin: Virtual Keyboard

A Tauri plugin that integrates the mobile soft keyboard with the webview: the webview keeps its full size (the keyboard overlays it), and the plugin reports the keyboard to the page and lets it control the keyboard natively.

This plugin addresses [tauri-apps/tauri#10631](https://github.com/tauri-apps/tauri/issues/10631).

## Platform Support

| Platform | Supported                                    |
|----------|----------------------------------------------|
| Android  | Yes                                          |
| iOS      | Yes (`show` command is a no-op)              |
| Desktop  | Commands are no-ops; no events are emitted   |

## Installation

Add the plugin to your `Cargo.toml`, pinned to a commit:

```toml
[dependencies]
tauri-plugin-virtual-keyboard = { git = "https://github.com/dash-chat/tauri-plugin-virtual-keyboard", rev = "<commit>" }
```

Register it in your Tauri application:

```rust
#[cfg_attr(mobile, tauri::mobile_entry_point)]
pub fn run() {
    tauri::Builder::default()
        .plugin(tauri_plugin_virtual_keyboard::init())
        .run(tauri::generate_context!())
        .expect("error while running tauri application");
}
```

Grant the commands in a capability file:

```json
"permissions": ["virtual-keyboard:default"]
```

`virtual-keyboard:default` grants `allow-hide`, `allow-show`, `allow-registerListener` and `allow-removeListener`.

Add the JS API to your frontend, together with its `signalium` (`^3`) peer dependency:

```json
"tauri-plugin-virtual-keyboard": "github:dash-chat/tauri-plugin-virtual-keyboard#<commit>",
"signalium": "^3"
```

`dist/` is not committed; the package's `prepare` script builds it on install. pnpm 10 and later skip that script for git dependencies unless allowed, e.g. in `pnpm-workspace.yaml`:

```yaml
allowBuilds:
  tauri-plugin-virtual-keyboard@https://codeload.github.com/dash-chat/tauri-plugin-virtual-keyboard/tar.gz/<commit>: true
```

## How It Works

The plugin never resizes the webview; the keyboard overlays it. Instead it:

1. Maintains a `--keyboard-inset-height` CSS variable on `document.documentElement`: the bottom inset the layout should leave free — the keyboard height, or the reserved height while a below-keyboard surface or a slot hold occupies the keyboard's place. It is written once per transition rather than per frame: on show, at the end of the glide (so the layout reflows under the fully risen keyboard); on hide, up front. Lay your app out against it, e.g. `padding-bottom: var(--keyboard-inset-height, 0px)` on the app shell.

   A single reflow is what keeps a long list (especially a `column-reverse` one) from lagging and trembling as the keyboard moves. The smooth motion comes instead from `registerAboveKeyboard`, which FLIPs the nodes you register onto the compositor so they *glide* into place in sync with the native keyboard. **Anything laid out against the variable but not registered jumps to its final position instead of tracking the keyboard.**

   A `willShow` target within 60px of the last settled height in the current orientation is snapped to that settled height (some IMEs over-report the target), and a later settled height that differs re-syncs the inset.

   Also injects `--keyboard-safe-bottom` — `max(var(--keyboard-inset-height, 0px), env(safe-area-inset-bottom, 0px))`, the bottom space the app must not lay out into. The keyboard-aware replacement for `env(safe-area-inset-bottom)` in bottom padding.
2. Delivers keyboard events from native code by calling `window.__VIRTUAL_KEYBOARD_EVENT__` directly (Tauri's plugin event channel is too slow to land before the animation it announces): `willShow { height, durationMs }` (before the open animation, with the target height in CSS px), `willHide { durationMs }`, `didShow { height }`, `didHide`, and, on Android only, `change { height }` for non-animated changes.
3. Exposes native `hide`/`show` commands (`WindowInsetsControllerCompat.hide/show(ime())` on Android, `endEditing` on iOS) so the app never has to manipulate the keyboard through DOM focus tricks.

On Android it additionally strips the IME insets from the WebView and blocks IME animation callbacks from reaching it, so Chromium doesn't collapse `env(safe-area-inset-bottom)` while the keyboard is up, and pins the WebView's native scroll (hiding its scrollbars) so drags can't pan the page under the keyboard.

On iOS it additionally sets the WKWebView's scroll view to `contentInsetAdjustmentBehavior = .never`, disables its scrolling and bouncing, removes WKWebView's own keyboard notification observers, clamps `contentOffset` to zero, and removes the "Done" input-accessory bar.

## JS API

Importing the module has side effects, so a bare `import 'tauri-plugin-virtual-keyboard'` at startup is enough to get the CSS variables. On import it:

- starts keyboard-height tracking (`trackKeyboardHeight()`);
- prepends a fixed band `<div>` to `<body>` that paints the keyboard's region in the app surface colour sampled just above it, so the keyboard's rounded corners blend into the app (zero-height while the keyboard is down);
- injects a `<style>` defining `--keyboard-safe-bottom`;
- persists settled keyboard heights in `localStorage` under `virtual-keyboard:keyboard-height-v3-portrait` / `-landscape`.

The keyboard state is exposed as [signalium](https://github.com/pzuraq/signalium) signals, so reads are reactive inside `reactive()`/`watcher()` contexts:

```ts
import {
  hideKeyboard,
  showKeyboard,
  trackKeyboardHeight,
  keepKeyboardOpen,
  keyboard,
  onKeyboardWillShow,
  onKeyboardWillHide,
} from 'tauri-plugin-virtual-keyboard';

// Tracking starts automatically on import; call this only if you need to be
// explicit about when it happens. Idempotent.
trackKeyboardHeight();

keyboard.height.value;         // CSS px, settles at animation endpoints
keyboard.isOpen.value;
keyboard.reservedHeight.value; // last settled height in this orientation, persisted

// Retract via the OS. Synchronous; a no-op while the keyboard is closed.
// Blurs the focused element unless `keepFocus` is set.
hideKeyboard();
hideKeyboard({ keepFocus: true });

// Android only: summon the keyboard for the input that already holds focus.
// No-op on iOS and desktop.
await showKeyboard();

// Taps inside `node` (outside editables) don't move focus off the input.
const release = keepKeyboardOpen(node);

// Native will-show/will-hide notifications. Each returns an unsubscribe.
const off = onKeyboardWillShow(({ height, durationMs }) => {});
onKeyboardWillHide(({ durationMs }) => {});
```

Types: `KeyboardWillShowEvent`, `KeyboardWillHideEvent`, `BelowKeyboardSurface`.

### Layout

Keyboard-driven layout changes are animated by FLIP rather than by reflowing every
frame. The API is imperative (no framework dependency); wrap it in whatever your
framework calls a directive.

```ts
import {
  registerAboveKeyboard,
  registerBelowKeyboard,
  holdKeyboardSlot,
  suppressKeyboardRestore,
  insetTarget,
} from 'tauri-plugin-virtual-keyboard';

// Glide this node when the keyboard (or a below-keyboard surface) moves.
const unregister = registerAboveKeyboard(node);

// Render a node in the keyboard's place — a media/emoji panel that takes the
// keyboard's slot. Opening over a live keyboard retracts the keyboard first.
// Its height (0 or the reserved height) and transform are managed, and its
// overflow is set to hidden; pin it to the viewport bottom yourself.
const surface = registerBelowKeyboard(node);
surface.setOpen(true);
surface.visible.value; // open, or still under a rising keyboard: keep content mounted
surface.destroy();

// Retract the keyboard but keep its slot (inset and band), e.g. under an
// overlay. The returned dismissal releases the slot and refocuses the input.
const dismiss = holdKeyboardSlot();
dismiss();

// Park keyboard restores (e.g. while a dialog covers the app) until released.
const releaseSuppressor = suppressKeyboardRestore();
releaseSuppressor();

// The inset the layout is heading to, set at intent time — before
// --keyboard-inset-height, which the show path applies at the end of the glide.
insetTarget.value;
```

A below-keyboard node must not be inside a node passed to `registerAboveKeyboard`:
the registered ancestor's transform would drag it along instead of leaving it
pinned, and would break its `position: fixed`. Make them siblings.

While a glide moves the node that holds the focused input, its caret is hidden
(`caret-color: transparent`) and restored when the glide lands, because iOS
draws the caret outside the web content and leaves it behind during compositor
transforms.

## Rust API

`VirtualKeyboardExt` gives any `Manager` access to the same commands:

```rust
use tauri_plugin_virtual_keyboard::VirtualKeyboardExt;

app.virtual_keyboard().hide()?;
app.virtual_keyboard().show()?;
```

## License

MIT
