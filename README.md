# Toggle Count Display

A single-digit counter on a common-anode 7-segment display. Each flick of a
toggle switch advances the digit by one, an LED lights while the switch is on,
and the counter stops at 9.

## Hardware

| Signal | Pin |
| --- | --- |
| 7-segment display (common anode) | PORTA |
| Toggle switch | PB0, pull-up (active low) |
| Status LED | PC0 |

## Structure

- `Main.c` — segment codes for 0-9, `display_7segment()`, and a debounce-by-state
  loop that only counts a change from off to on.
- `.cproject`, `.project`, `.settings/` — Eclipse AVR project files.
- `Test.mp4` — demo video.

## Build and run

Target is an AVR ATmega32 at 8 MHz.

```sh
avr-gcc -mmcu=atmega32 -DF_CPU=8000000UL -Os -o main.elf Main.c
avr-objcopy -O ihex main.elf main.hex
avrdude -c usbasp -p m32 -U flash:w:main.hex
```

## License

MIT, see [LICENSE](LICENSE).
