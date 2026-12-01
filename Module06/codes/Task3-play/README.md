# Task 3 – Tap to Change Colour

A visitor wants to change the colour of the light panel with a single tap because they want to play with the installation without touching it.

[Demonstration video](../pictures/task3-tap-to-change-colour.mp4)

## Design note

- We reused the Task 2 Stick firmware and UART wiring to send microphone levels to the MiniKit.
- We advance through blue, red, and green when the sound level reaches 70.
- We wait for the level to fall to 35 or below before accepting another tap. The panel keeps breathing in the selected colour.
- During testing, the panel initially brightened without changing colour. We fixed this by redrawing the panel when the selected colour changed.
- With another hour, we would test whether background noise triggers unwanted colour changes.