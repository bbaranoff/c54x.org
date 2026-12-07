# osmo-ppa

A GSM bench without RF, for Ubuntu 24.04 (noble): an Osmocom network, a simulated air interface and an emulated Calypso phone (TI C54x DSP + ARM in QEMU) running the real OsmocomBB layer 1.

PPA: <https://launchpad.net/~pl4ystore/+archive/ubuntu/ppa>

## Install

```sh
sudo add-apt-repository ppa:pl4ystore/ppa
sudo apt install osmo-banc-repo
sudo apt update
sudo apt install osmo-dsp   # or osmo-all for grgsm support
sudo dspcon --dl-rom-web
```

- `osmo-banc-repo` adds Osmocom's own package repository and its key.
- `dspcon --dl-rom-web` runs once: it fetches the TI DSP ROM. Stop it with Ctrl-C when it runs.

## Run

Everything in one tmux session, one pane per program:

```sh
sudo osmo-all tmux
```

Or by hand, one command per terminal, in this order:

```sh
sudo interface
sudo osmocom
sudo dspcon
sudo qosmocon
sudo mobile -c /root/.osmocom/bb/mobile.cfg
```

Options: `osmo-all [ccch_scan] [pbx] [grgsm] [tmux]`

Stop: `sudo osmo-all stop`

## Test

```sh
telnet 127.0.0.1 4247
```

Then, in the mobile's console:

```
enable
show ms
call 1 600
```

`show ms` should report that service is normal. `call 1 600` is an echo test and needs `pbx`.

gr-gsm on the simulated air:

```sh
grgsm capture -T 5 air.cfile
grgsm decode air.cfile
```

## What is here

| Command | Package | What it is |
|---|---|---|
| | `osmo-banc-repo` | Osmocom's package repository and its signing key, set up for apt. Install it first, then run `apt update`. |
| `osmocom` | `osmo-banc-operator` | Launcher and configuration of the Osmocom network services. The services themselves (osmo-stp, osmo-hlr, osmo-mgw, osmo-msc, osmo-bsc, osmo-bts-trx, osmo-sip-connector) come from Osmocom's own repository. |
| `interface`, `no_rf` | `osmo-banc-interface` | The simulated air. Bridge between osmo-bts-trx and the emulated DSP, burst multiplexer per timeslot, and a radio that serves the same air as I/Q over rtl_tcp. |
| `dspcon` | `c54x-exe` | The Calypso DSP: a TI C54x emulator running the mask ROM. |
| `qosmocon` | `qosmo` | The Calypso ARM in QEMU, loading `layer1.highram.bin` like osmocon does. |
| `mobile`, `ccch_scan`, ... | `osmocom-bb-host` | Layer 2/3 programs of OsmocomBB. |
| `grgsm` | `gr-gsm` | gr-gsm on the radio of the interface, as on real air: `grgsm capture`, `grgsm decode`, `grgsm livemon`. |
| `pbx` | `osmo-banc-pbx` | Asterisk and osmo-sip-connector configuration. |
| `configs`, `install_configs` | `osmo-banc-configs` | The configuration files at their places. |

Metapackages:

- `osmo-all`: everything, with GNU Radio, gr-gsm and five prebuilt firmware images.
- `osmo-dsp`: the same without GNU Radio and without the firmware package.

## ROM and firmware

**The TI DSP ROM is not in any package.** You download it yourself:

```sh
sudo dspcon --dl-rom-web
```

The layer 1 firmware comes with `osmo-all` (package `osmo-norf-firmware`), or you download it yourself:

```sh
sudo qosmocon --dl-l1-web
```
