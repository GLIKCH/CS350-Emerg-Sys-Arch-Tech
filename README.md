# Embedded Temperature Controller

**Southern New Hampshire University · CS 350: Emerging Systems Architectures and Technologies**

A C project for the TI CC3220S LaunchPad that reads a temperature sensor, accepts a setpoint through hardware buttons, and reports controller status over a serial connection.

## Signal flow

```text
Temperature sensor ── I²C ─┐
                           ├─> Scheduled control logic ──> Heat status
Setpoint buttons ──── GPIO ┘                          └──> UART telemetry
```

The firmware uses GPIO interrupts for button events and schedules temperature reads and serial updates. The serial output reports the measured temperature, setpoint, heater status, and elapsed time.

## Start with the implementation

- [Controller source](./gpiointerrupt_CC3220S_LAUNCHXL_nortos_ticlang/gpiointerrupt.c): inspect the scheduling loop, sensor reads, button callbacks, and UART output.
- [LaunchPad project directory](./gpiointerrupt_CC3220S_LAUNCHXL_nortos_ticlang/): board and toolchain files for the course build.

## Limits and next steps

This is a historical hardware lab; the firmware has not been retested on a board. Useful next steps would be adding setpoint bounds, specifying behavior for sensor errors, and validating serial messages.

[Back to the academic portfolio](https://github.com/GLIKCH/GLIKCH/blob/main/academic-portfolio.md)
