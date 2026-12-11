# Zipper

Sequences two DC motor channels for the main rotation and gondola drive, with forward and reverse phases.

[Zipper on mini-fair](https://mini-fair.com/en/model/zipper/)

[Building instructions](https://mini-fair.com/wp-content/uploads/2025/10/Anleitung_Zipper.pdf) · [Wiring diagram](https://mini-fair.com/wp-content/uploads/2025/10/wiring_zipper.pdf) · [STL files on Cults3D](https://cults3d.com/en/3d-model/game/3d-printable-zipper-ride-model)

## Build and upload

1. Copy [`Zipper.ino`](Zipper.ino) into a folder named `Zipper` and open it in the Arduino IDE.
2. In Boards Manager, install the package for the board specified in the wiring diagram. Select your board and serial port under **Tools**.
3. Click **Verify** and then **Upload**. Leave the motor supply disconnected during upload.

## Pin assignments

These are the pin numbers used by the sketch. Use the model documentation for the power supply and complete wiring.

| Arduino pin | Connection |
| --- | --- |
| D3, D5, D6 | Motor channel A enable, IN1 and IN2 |
| D11, D10, D9 | Motor channel B enable, IN3 and IN4 |

## Configuration

Set `maxspeed`, `spinning_time` and `pause_time` for the cycle. Channel A applies additional scaling in `startSpin()` and `reverseSpin()`.

## License

The original mini-fair firmware and repository documentation are covered by the [MIT License](LICENSE). See [third-party notices](THIRD_PARTY_LICENSES.md) for the Arduino platform. Downloadable model files follow the terms on their own listing.
