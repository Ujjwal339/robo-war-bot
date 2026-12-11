# Robo-War Bot — RC Drive Controller

Arduino-based differential-drive motor controller for a combat robot using a 5-channel FlySky RC receiver and a dual H-bridge motor driver (`ROBO_WAR.ino`).

## Features

- **5-Channel RC Input** (`pulseIn` on `A0`, `A1`, `A3`, `A4`, `A5`)
- **Differential Mixing**: Combines throttle (`CH1`) and steering/rotation (`CH0`) into left/right motor PWM commands
- **Dual Speed Modes**:
  - `mode = 1`: Slow/precision mode (50% throttle scaling, selected via `CH5`)
  - `mode = 2`: High-speed combat mode (100% throttle, selected via `CH4`)
- **Fail-Safe**: Stops motors (`mode = -1`) if receiver signal drops out of range
- **Serial Telemetry**: Prints channel values at `115200` baud when `prt = true`

## Pinout

| Signal | Arduino Pin | Notes |
| --- | --- | --- |
| Motor A (`enA`, `in1`, `in2`) | `3`, `4`, `5` | Left/Right H-bridge channel |
| Motor B (`enB`, `in3`, `in4`) | `8`, `6`, `7` | Left/Right H-bridge channel |
| RC Channels (`CH0`, `CH1`, `CH2`, `CH4`, `CH5`) | `A0`, `A1`, `A3`, `A4`, `A5` | FlySky receiver (`950`–`2020` us) |

## Usage

1. Open `ROBO_WAR.ino` in the Arduino IDE.
2. Select your board and COM port, then upload.
3. Open the Serial Monitor at `115200` baud to verify RC channel calibration.
