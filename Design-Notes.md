# UART
> The hardware MIDI interface operates at 31.25 (+/- 1 %) Kbaud, asynchronous,
> with a start bit, 8 data bits (D0 to D7), and a stop bit. This makes a total
> of 10 bits for a period of 320 us per serial byte. The start bit is a logical
> 0 (current ON) and the stop bit is a logical 1 (current OFF). Bytes are sent
> LSB first.

# Opto-isolator
> The receiver must require less than 5 mA to turn on. Rise and fall times
> should be less than 2 us.

The electrical specification suggests the Sharp PC-900V and HP 6N138.