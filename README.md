# Tether

Lightweight JSON-RPC client for Arduino over serial.

Pair with [tether-arduino](https://github.com/Revise-Robotics/tether-arduino) on the device side.

## Install

```
pip install tether
```

## Usage

```python
from tether import Tether

with Tether("/dev/ttyACM0") as device:
    reply = device.ping()
    print(reply["status"])  # pong
```

Each call writes one JSON line, then reads one reply line. For the call above:

| Direction | JSON on the serial port |
| --- | --- |
| Python → Arduino | `{"command":"ping"}` |
| Arduino → Python | `{"command":"ping","status":"pong"}` |

The client decodes the reply into the `reply` dictionary. The device determines
the response fields. For example, `device.get_a2()` sends `{"command":"get_a2"}`;
a board implementing that command might reply with
`{"command":"get_a2","raw":512,"voltage":2.5}`.

Arguments go in the **request**. The first positional argument becomes
`value`, and keyword arguments keep their names:

- `device.set_focus(0.5)` sends `{"command":"set_focus","value":0.5}`.
- `device.set_focus(value=0.5, zoom=3)` sends `{"command":"set_focus","value":0.5,"zoom":3}`.

## License

MIT
