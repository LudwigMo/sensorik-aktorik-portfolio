# Reflection 06

## Take-away

We learned to test the display, sensor, and communication link separately before connecting them. The four-corner test pattern was especially useful because a full-white screen hid the one-column offset.

## What was good?

We measured the panel at four brightness settings and found that it drew 1.25 A at full white and maximum brightness. The panel remained stable at that setting. We also got the breathing animation, sound-controlled brightness, and tap-to-change-colour interaction working on the hardware.

## What was difficult?

The left border of our test pattern initially appeared on the right. We drew separate test lines at the two edges and verified that changing `clkphase` corrected the offset. In Task 3, the panel brightened when we tapped the table, but its colour stayed the same. The program had updated the hue value without redrawing the panel. We fixed this by redrawing whenever the hue changed.

## Exploration and show stoppers

We disconnected individual HUB75 signals and compared the results with the original pattern. Disconnecting `R1` made white areas in the upper half turn cyan. Disconnecting `R2` produced the same change in the lower half. This made it easier to understand why the panel uses separate RGB data lines for each half.

## Interaction with peers and instructors

We followed the course worksheet's View B pin mapping when wiring the ribbon cable. Its signal names helped us distinguish the HUB75 connector pin numbers from the ESP32 GPIO numbers during the disconnection tests.

## How did you verify AI suggestions?

We checked the clock-phase suggestion with a test pattern before and after the change. For Task 2, we checked the Stick's serial output to see whether sound changed `L` and tilt changed `H`. For Task 3, we confirmed that the sound level reached 100 even when the colour stayed the same. That led us to check the display update code. After adding the redraw, we verified that a tap changed the colour and the panel continued breathing in the new colour.

## Help and extra work

We reused the Stick firmware and UART wiring from Task 2 for the Task 3 interaction. We organised the firmware, measurement tables, photos, and demonstration videos in the portfolio so the setup and results can be checked.
