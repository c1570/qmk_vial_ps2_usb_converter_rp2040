# pio_ps2_converter

RP2040 based PS/2 Converter (by marfrit) with Vial support (added by c1570).

Make example for this keyboard (after setting up your build environment):

    make converter/pio_ps2_converter:vial

See the [build environment setup](https://docs.qmk.fm/#/getting_started_build_tools) and the [make instructions](https://docs.qmk.fm/#/getting_started_make_guide) for more information. Brand new to QMK? Start with our [Complete Newbs Guide](https://docs.qmk.fm/#/newbs).

## Hardware

Wire a PS/2 keyboard to RP2040 GPIO20 (DATA) and GPIO21 (CLOCK).
A PS/2 mouse can go to GPIO18 (DATA) and GPIO19 (CLOCK).
If you want to play by the book, use 5V<->3.3V level shifters in between. I (c1570) don't.

The converter is setup to deal with PS/2 standard-compliant devices having one start bit, one parity bit and one stop bit.
Communication with non-compliant devices will likely fail but can be achieved.

## Software

The Vial keymap as-is is intended for standard 105 key PS/2 keyboards.

This converter supports combined keyboard/ mouse devices like the [IBM M4](https://sharktastica.co.uk/wiki?id=modelm4) and the [IBM M13](https://sharktastica.co.uk/wiki?id=modelm13).

## Internals
The PS/2 keyboard code is a modified copy of chibios/drivers/vendor/RP/RP2040/ps2_vendor.c basically.
