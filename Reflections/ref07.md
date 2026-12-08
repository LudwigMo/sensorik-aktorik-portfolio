# Reflection 07

## Take-away

I learned how to connect sensor readings to actuator behaviour and make measurements available over Wi-Fi. Hysteresis helped prevent repeated switching near a distance threshold. I also learned that reliable power and correct wiring are essential before troubleshooting the software.

## What was good?

The distance-controlled servo responded as expected, and the interlock returned it to the default position. The solenoid lock moved clearly with the separate 12 V supply. I also displayed temperature readings on my phone and verified that the page detected a lost connection and recovered after reconnection.

## What was difficult?

A misplaced button wire caused unexpected behaviour in the lock experiment. I initially had weak lock movement before using the separate supply. During the Wi-Fi experiment, the original ESP32 repeatedly reported a brownout, which interrupted progress until I changed boards.

## Exploration and show stoppers

I compared a single distance threshold with hysteresis and observed how the previous state affected the output inside the hysteresis band. I also measured the lock's current and recorded its housing temperature after one short activation. This test did not establish a safe duty cycle for repeated operation.

## Interaction with peers and instructors

My partner worked on Task 1, while I focused on documenting Tasks 2, 3, and 4. I used the hardware provided for the course and kept the evidence for my tests separate from work that I had not completed.

## How did you verify AI suggestions?

I checked AI suggestions against the board labels, actual wiring, serial output, multimeter readings, and live hardware tests. Some suggestions initially assumed a different ESP32 board or a BOOT button that my replacement board did not have. I corrected these assumptions using the hardware labels and verified the configuration through a successful upload.

## Help and extra work

AI helped me structure the firmware, troubleshoot errors, and organise the documentation. I checked the results on the hardware before recording them. As additional verification, I tested sensor unavailability, Wi-Fi disconnection, and recovery on the temperature web page.
