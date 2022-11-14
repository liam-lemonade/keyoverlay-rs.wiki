# Introductioon
Keybinds are stored in the `settings.json` file under the key `"keys"`

The default keybinds can be seen below:
```json
"keys": [ "Z", "X" ]
```

# Keycodes
The keycodes used are from the [device_query](https://crates.io/crates/device_query) crate. The `enum` containing all codes can be seen below.

<details>
<summary>Expand</summary>

```rust
pub enum Keycode {
    Key0,
    Key1,
    Key2,
    Key3,
    Key4,
    Key5,
    Key6,
    Key7,
    Key8,
    Key9,
    A,
    B,
    C,
    D,
    E,
    F,
    G,
    H,
    I,
    J,
    K,
    L,
    M,
    N,
    O,
    P,
    Q,
    R,
    S,
    T,
    U,
    V,
    W,
    X,
    Y,
    Z,
    F1,
    F2,
    F3,
    F4,
    F5,
    F6,
    F7,
    F8,
    F9,
    F10,
    F11,
    F12,
    Escape,
    Space,
    LControl,
    RControl,
    LShift,
    RShift,
    LAlt,
    RAlt,
    Meta,
    Enter,
    Up,
    Down,
    Left,
    Right,
    Backspace,
    CapsLock,
    Tab,
    Home,
    End,
    PageUp,
    PageDown,
    Insert,
    Delete,

    // The following keys have not been tested on MacOS!
    // Numpad keys which have not been implemented: NumpadSeparator NumLock
    Numpad0,
    Numpad1,
    Numpad2,
    Numpad3,
    Numpad4,
    Numpad5,
    Numpad6,
    Numpad7,
    Numpad8,
    Numpad9,
    NumpadSubtract,
    NumpadAdd,
    NumpadDivide,
    NumpadMultiply,

    // The following keys names represent the position of the key in a US keyboard,
    // not the sign value. In a different keyboards and OS, the position can vary.
    Grave,
    Minus,
    Equal,
    LeftBracket,
    RightBracket,
    BackSlash,
    Semicolon,
    Apostrophe,
    Comma,
    Dot,
    Slash,
}
```
</details>

An example of valid keycodes for keys `,` and `/` can be seen below:
```json
"keys": [ "Comma", "Slash" ]
```

# Masking
Masking keycodes allows a key like `Comma` to show up as `Z` on the overlay. Generally, this looks nicer.

An example of valid masking for the keys `,` and `/` can be seen below:
```json
"keys": [ "Comma:Z", "Slash:X" ]
```