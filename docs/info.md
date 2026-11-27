<!---

This file is used to generate your project datasheet. Please fill in the information below and delete any unused
sections.

You can also include images in this folder and reference them in the markdown. Each image must be less than
512 kb in size, and the combined size of all images must be less than 1 MB.
-->

## How it works

This project is a combinational 4-bit to 7-segment decoder. It takes a 4-bit
binary number on the inputs `i1` to `i4` (`i1` is the least significant bit
and `i4` the most significant bit) and drives the seven segments `o1` to `o7`
of a common-cathode 7-segment display.

Inside, a set of NOT gates and an AND/OR gate network computes one Boolean
function for each segment. Since the circuit has no clock and no memory, every
input combination always produces the same output. It displays the
hexadecimal digits from 0 to F (inputs `0000` to `1111`). A `1` on an output
turns its segment on.

## How to test

1. Connect the inputs `i1` to `i4` to four switches and the outputs `o1` to
   `o7` to a common-cathode 7-segment display.
2. Set the switches to `0000` and check that the display shows `0`.
3. Count up in binary, one value at a time, up to `1111`, and check that the
   display shows `1, 2, 3, 4, 5, 6, 7, 8, 9, A, b, C, d, E, F` in order.
4. If a digit looks wrong, compare the lit segments with the design's truth
   table.

The design can also be tested in simulation on Wokwi by pressing Play and
toggling the first four switches of the DIP switch.

## External hardware

List external hardware used in your project (e.g. PMOD, LED display, etc), if any
