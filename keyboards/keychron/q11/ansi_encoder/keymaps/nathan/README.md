# Nathan's Keychron Q11 keymap

This keymap is a personal firmware configuration for the Keychron Q11 ANSI encoder variant.
It started from Keychron/QMK's factory `default` keymap and keeps the original Mac/Windows
base and function layer structure.

Customizations:

- VIA support is enabled so the board can still be inspected and adjusted with VIA-compatible tooling.
- Caps Lock is mapped to Left Control on both base layers.
- The left-half bottom row on the Mac base layer is customized so the left space position is Left Command, with nearby modifiers arranged for Nathan's preferred Mac layout.
- Encoder mapping remains enabled.
- Custom RGB matrix behavior lights the home row with a warm orange-to-red gradient, lights F8 through F12 with a subtle complementary teal-to-blue gradient, and briefly pulses any pressed key.

Build with:

```sh
qmk compile -kb keychron/q11/ansi_encoder -km nathan
```

Flash each half individually with:

```sh
qmk flash -kb keychron/q11/ansi_encoder -km nathan
```
