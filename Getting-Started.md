# Downloading
The newest downloads for `keyoverlay-rs` can be found [here](https://github.com/TheRacc2/keyoverlay-rs/releases).

Please ensure to download the correct release for your system. 

# Requirements
`keyoverlay-rs` requires the [Microsoft Visual C++ Redistributables](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170) to be installed, as it is a rust program.

# First-Time Setup
`keyoverlay-rs` will prompt you with a message similar to the one shown below:

![prompt](https://github.com/TheRacc2/keyoverlay-rs/blob/main/wiki/images/first-time-prompt.png)

Simply click "OK" and the program should start. It is recommended to stop the program immediately as the keybinds are most likely incorrect.

# Stopping keyoverlay-rs
`keyoverlay-rs` hides in the tray on both windows and linux. For windows, follow the steps pictured below:

<details>
<summary>Expand</summary>

![step1](https://github.com/TheRacc2/keyoverlay-rs/blob/main/wiki/images/closing-step1.png)

![step2](https://github.com/TheRacc2/keyoverlay-rs/blob/main/wiki/images/closing-step2.png)

![step3](https://github.com/TheRacc2/keyoverlay-rs/blob/main/wiki/images/closing-step3.png)

</details>

Now simply press "Quit" and `keyoverlay-rs` will exit.
Note: This will shutdown all browser sources, they will no longer refresh and after a certain amount of time, will disconnect entirely.

# Changing the keybinds
`keyoverlay-rs` uses simple `json` for the configuration. Please see the [wiki page on keybinds](https://github.com/TheRacc2/keyoverlay-rs/wiki/keybinds) for information on configuring keybinds.