# PCA-003223-00 · Programmable LED backlight driver

The [FPD.DEV four-channel LCD backlight driver](https://www.fpd.dev/day-nvis-programmable-i2c-4-channel-led-driver-for-lcd-display?utm_source=github&utm_medium=referral&utm_campaign=github_led_backlight&utm_content=readme_driver) has two daylight outputs and two night vision imaging system (NVIS) outputs. A single mode command selects the DAY or NVIS bank for both enabled pairs. Each pair has its own input feed and the feeds share a ground return.

**Engineering draft · PCBA A-P03.** The board targets a 3ATI installation and 10–32 VDC at J1 under load. Electrical and thermal validation is pending. The input range is a design target, separate from transient survival requirements.

[A-P08 draft datasheet (PDF, 17 pages)](https://colabmo-my.sharepoint.com/:b:/g/personal/diggy_colabmo_net/IQAOZ0faLpUDQa3eFlj3hXyVAe1BvlO6jd2Nvsh3WfbOXi8) · [A-P01 fillable programming worksheet (PDF, 3 pages)](https://colabmo-my.sharepoint.com/:b:/g/personal/diggy_colabmo_net/IQB50IuJsa4pRK2HouDW5GaqAdTDVy9qpg79l7x1ZDmhWjc)

Download a copy of the worksheet to record PWM settings, optical calibration and fault recovery for your display. The Engineering Guide linked from the datasheet requires separate access.

## Which control interface fits your system?

| System requirement | Assembly | What controls brightness |
| --- | --- | --- |
| Set brightness from host software | Onboard I²C and DAC | The host sends commands over 3.3 V I²C on J5. The example profile varies DAY duty cycle and NVIS current amplitude. |
| Use an existing PWM controller | External PWM | J4 accepts PWM and enable for A and B, plus shared mode and VALID signals. The external controller sets timing and blanking. |

The onboard design uses 7-bit address `0x32`. Confirm the assembly and firmware before selecting a command sequence. In the example profile, a **0% brightness command can still produce light**. Use the explicit OFF command for blanking.

## Worked example · 500 Hz PWM

At 500 Hz, each period lasts 2.00 ms. Multiply the period by the duty fraction to get on-time. Multiply the pulse current by that same fraction for an ideal average current.

| Example for one channel | Pulse current | Duty cycle | On-time | Ideal average current |
| --- | ---: | ---: | ---: | ---: |
| DAY | 532 mA | 50% | 1.00 ms | 266 mA |
| NVIS | 49.8 mA | 10% | 0.20 ms | 4.98 mA |

These calculations assume rectangular pulses. To establish a brightness curve, measure luminance at the display and record the current, duty cycle, mode and temperature at each point. A current calculation alone cannot establish NVIS compatibility.

## Plan a backlight review

Gather the LED string voltage range, pulse current limits, supply conditions, dimming interface and minimum luminance target for each mode. [Send the requirements to FPD.DEV](https://www.fpd.dev/contactus?utm_source=github&utm_medium=referral&utm_campaign=github_led_backlight&utm_content=readme_contact) for an integration review.

Related reading · [Day and night display engineering](https://www.fpd.dev/nvis-daylight-displays?utm_source=github&utm_medium=referral&utm_campaign=github_led_backlight&utm_content=readme_day_night) · [MIPI DSI to LVDS control options](https://github.com/Colabmo/mipi-dsi-to-lvds)
