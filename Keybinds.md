# Introduction
Keybinds are stored in the `settings.json` file under the key `"keys"`

The default keybinds can be seen below:
```json
"keys": [ "Z", "X" ]
```

# Keycodes
The keycodes used are from the [rdev](https://crates.io/crates/rdev) crate. The `match` statement containing all codes can be seen below.

When selecting a code, the one in quotes is what the configuration file will recognize. e.g. `/` for `Slash`

Keycodes are not case sensitive, but without a [mask](https://github.com/TheRacc2/keyoverlay-rs/wiki/Keybinds#masking), they will show up in the same case on the overlay.

<details>
<summary>Expand</summary>

```rust
match key {
    Key::Alt => "Alt",
    Key::AltGr => "AltGr",
    Key::Backspace => "Backspace",
    Key::CapsLock => "CapsLock",
    Key::ControlLeft => "ControlLeft",
    Key::ControlRight => "ControlRight",
    Key::Delete => "Delete",
    Key::DownArrow => "ArrowDown",
    Key::End => "End",
    Key::Escape => "Escape",
    Key::F1 => "F1",
    Key::F10 => "F10",
    Key::F11 => "F11",
    Key::F12 => "F12",
    Key::F2 => "F2",
    Key::F3 => "F3",
    Key::F4 => "F4",
    Key::F5 => "F5",
    Key::F6 => "F6",
    Key::F7 => "F7",
    Key::F8 => "F8",
    Key::F9 => "F9",
    Key::Home => "Home",
    Key::LeftArrow => "ArrowLeft",
    Key::MetaLeft => "MetaLeft",
    Key::MetaRight => "MetaRight",
    Key::PageDown => "PageDown",
    Key::PageUp => "PageUp",
    Key::Return => "Enter",
    Key::RightArrow => "ArrowRight",
    Key::ShiftLeft => "ShiftLeft",
    Key::ShiftRight => "ShiftRight",
    Key::Space => "Space",
    Key::Tab => "Tab",
    Key::UpArrow => "ArrowUp",
    Key::PrintScreen => "PrintScreen",
    Key::ScrollLock => "ScrollLock",
    Key::Pause => "Pause",
    Key::NumLock => "Pause",
    Key::BackQuote => "`",
    Key::Num1 => "1",
    Key::Num2 => "2",
    Key::Num3 => "3",
    Key::Num4 => "4",
    Key::Num5 => "5",
    Key::Num6 => "6",
    Key::Num7 => "7",
    Key::Num8 => "8",
    Key::Num9 => "9",
    Key::Num0 => "0",
    Key::Minus => "-",
    Key::Equal => "=",
    Key::KeyQ => "Q",
    Key::KeyW => "W",
    Key::KeyE => "E",
    Key::KeyR => "R",
    Key::KeyT => "T",
    Key::KeyY => "Y",
    Key::KeyU => "U",
    Key::KeyI => "I",
    Key::KeyO => "O",
    Key::KeyP => "P",
    Key::LeftBracket => "[",
    Key::RightBracket => "]",
    Key::KeyA => "A",
    Key::KeyS => "S",
    Key::KeyD => "D",
    Key::KeyF => "F",
    Key::KeyG => "G",
    Key::KeyH => "H",
    Key::KeyJ => "J",
    Key::KeyK => "K",
    Key::KeyL => "L",
    Key::SemiColon => ";",
    Key::Quote => "Quote",
    Key::BackSlash => "\\",
    Key::IntlBackslash => "\\",
    Key::KeyZ => "Z",
    Key::KeyX => "X",
    Key::KeyC => "C",
    Key::KeyV => "V",
    Key::KeyB => "B",
    Key::KeyN => "N",
    Key::KeyM => "M",
    Key::Comma => ",",
    Key::Dot => ".",
    Key::Slash => "/",
    Key::Insert => "Insert",
    Key::KpReturn => "Return",
    Key::KpMinus => "-",
    Key::KpPlus => "+",
    Key::KpMultiply => "*",
    Key::KpDivide => "/",
    Key::Kp0 => "0",
    Key::Kp1 => "1",
    Key::Kp2 => "2",
    Key::Kp3 => "3",
    Key::Kp4 => "4",
    Key::Kp5 => "5",
    Key::Kp6 => "6",
    Key::Kp7 => "7",
    Key::Kp8 => "8",
    Key::Kp9 => "9",
    Key::KpDelete => "Delete",
    Key::Function => "Function",
    Key::Unknown(_) => "Unknown",
}
```
</details>

An example of valid keycodes for keys Comma and Slash can be seen below:
```json
"keys": [ ",", "/" ]
```

# Masking
Masking keycodes allows a key like `Comma` to show up as `Z` on the overlay. Generally, this looks nicer.

An example of valid masking for the keys Comma and Slash can be seen below:
```json
"keys": [ ",:Z", "/:X" ]
```

# The reset key
The `reset` key transmits data to the overlay that can be used to reset counters and other things. 

`reset` uses the same keycode system as the keybindings, although the text case for `reset` has absolutely no effect as the message `"reset"` is always sent in lowercase over the websocket.

By default, this resets all counters back to 0. The default key for `reset` can be seen below:
```json
"reset": "End"
```