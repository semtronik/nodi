# Nodi

Nodi-LR is preparing its first production run. Get updates:
[crowdsupply.com/semtronik/nodi-lr](https://www.crowdsupply.com/semtronik/nodi-lr)

![Nodi-LR outdoors on a wooden table, showing its Stats screen](nodi-lr/images/nodi-lr_exterieur.jpg)

**Nodi** is a range of tools for embedded developers, built to understand and
verify links: radio, fieldbus, and the rest. Each one pairs a common base unit
with the interface its job needs. **Nodi-LR**, the first, speaks LoRa P2P on
868/915 MHz: see [its page](nodi-lr/README.md).

Its 2.8" touch display makes the tool usable on its own. Unplug it from the
laptop and it keeps working, no phone required. It runs while charging, and a
real-time clock keeps frame timestamps meaningful across a power cycle.

## Repositories

This repository holds what is common to the range: the protocol between the
devices and Nodi Studio, and the format of the recordings. The rest lives
next door:

| Repository | What it holds |
|---|---|
| [`nodi-hardware`](https://github.com/semtronik/nodi-hardware) | Board and enclosure design sources, fabrication exports |
| [`nodi-firmware`](https://github.com/semtronik/nodi-firmware) | Device firmware (ESP-IDF) |
| [`nodi-studio`](https://github.com/semtronik/nodi-studio) | Desktop application (Tauri) |

## Protocol

Nodi devices and Nodi Studio talk JSON over USB, one object per line:

| Document | What it specifies |
|---|---|
| [`protocol/v1/protocol.md`](protocol/v1/protocol.md) | Transport, commands, replies and errors |
| [`protocol/v1/recording.md`](protocol/v1/recording.md) | What a Nodi-LR records and the format it keeps it in: the same lines live over USB and in `.jsonl` files |

The `v<N>/` folder is the MAJOR version. Backward-compatible evolutions
(added fields) live inside it. A breaking redesign becomes a new `v2/`
alongside `v1/`.

## Semtronik

Nodi is built by [Semtronik](https://semtronik.com/en).

## License

MIT — see [LICENSE](LICENSE).
