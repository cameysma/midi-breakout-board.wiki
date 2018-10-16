# MIDI Breakout Board
The official MIDI DIN electrical specification can be found at [The MIDI Association's website](https://www.midi.org).

## Reference Designs
| Name | Buffer | Diode | Optocoupler |
|------|--------|-------|-------------|
| [MIDI DIN electrical specification](https://www.midi.org/specifications/item/midi-din-electrical-specification) | / | 1N914 | PC900V or 6N138 |
| [uBLD Electronics](http://ubld.it/products/midi-breakout-board/) | / | 1N4148 | 6N138 |
| [HobbyTronics](https://www.hobbytronics.co.uk/midi-breakout)     | / | /      | 6N138 |
| [Sparkfun](https://www.sparkfun.com/products/retired/9598)       | / | /      | 6N138 |

## Circuit
> The MIDI circuit is a 5 mA current loop; logical 0 is current ON.

## UART
> The hardware MIDI interface operates at 31.25 (+/- 1 %) Kbaud, asynchronous,
> with a start bit, 8 data bits (D0 to D7), and a stop bit. This makes a total
> of 10 bits for a period of 320 us per serial byte. The start bit is a logical
> 0 (current ON) and the stop bit is a logical 1 (current OFF). Bytes are sent
> LSB first.

## Buffer
> The buffer shown in the MIDI Out circuit driving RC is optional and system-dependent,
> and if present, may be implemented as an IC gate or transistor or a combination.

The 74LVC1G07 is a good candidate.

## Diode
> Reverse voltage protection for opto-isolator

The standard suggests the [1N914](http://www.onsemi.com/pub/Collateral/1N914-D.PDF).
The 1N4148 will be used, as it is essentially the same as the 1N914.

## Optocoupler
> An LED emitter, combined with a photodetector in close proximity, forms a
> very useful object known variously as an optocoupler, opto-isolator, or
> photocoupler. In a nutshell, optocouplers let you send digital
> (and sometimes analog) signals between circuits with seperate grounds. This
> "galvanic isolation" is a good way to prevent ground loops in equipment that
> drivers a remote load.

> The receiver must require less than 5 mA to turn on. Rise and fall times
> should be less than 2 us.

The electrical specification suggests the [Sharp PC900V](http://pdf.datasheetcatalog.com/datasheet/Sharp/mXyzrwzr.pdf) and the [HP 6N138](http://pdf.datasheetcatalog.com/datasheet/hp/6N138.pdf).
[This answer on StackExchange](https://electronics.stackexchange.com/a/306271) says that the PC900V is a clone of the H11L1, originally made by General Electric.

Fairchild Semiconductor, which is now part of ON Semiconductor, produce both the H11L1 and the [6N138](http://www.onsemi.com/pub/Collateral/HCPL2731-D.PDF).
However the former is not available.
The latter is not recommended for new designs.
The new equivalent parts are the [H11L1M](http://www.onsemi.com/pub/Collateral/H11L3M-D.pdf) and the [6N138M](http://www.onsemi.com/pub/Collateral/HCPL2731M-D.pdf).

The H11L1M features a Schmitt trigger output.

The 6N138M features a high gain split Darlington photodetector.

The design will use neither.
Instead the [6N137M](http://www.onsemi.com/pub/Collateral/HCPL2631M-D.pdf) is proposed.

## MIDI Device Connector
> The MIDI Out, In, and optional Thru jacks shall be DIN 5-pin (180 degree)
> female panel-mount receptables.

The electrical specification suggests the SWITCHCRAFT 57PC5F. This connector is
available from the American supply on Farnell, this implies a shipping cost of
25 euro. The Pro Signal PSG03463 seems a good alternative.