# osmo-ppa

A GSM bench without RF, for Ubuntu 24.04 (noble): an Osmocom network, a simulated air interface and an emulated Calypso phone (TI C54x DSP + ARM in QEMU) running the real OsmocomBB layer 1.

PPA: <https://launchpad.net/~pl4ystore/+archive/ubuntu/ppa>

## Install

Two ways, pick one. Both need the same repositories first and the same two downloads after.

| Metapackage | What you get |
|---|---|
| `osmo-dsp` | The bench without GNU Radio and gr-gsm. |
| `osmo-all` | `osmo-dsp` plus GNU Radio, gr-osmosdr, gr-gsm and `grgsm`. |

### Without gr-gsm: `osmo-dsp`

```sh
sudo apt install -y curl software-properties-common
sudo add-apt-repository -y ppa:pl4ystore/ppa
sudo apt update && sudo apt install -y osmo-banc-repo
sudo apt update && sudo apt install -y osmo-dsp
sudo dspcon --dl-rom-web
sudo qosmocon --dl-l1-web
```

### With gr-gsm: `osmo-all`

```sh
sudo apt install -y curl software-properties-common
sudo add-apt-repository -y ppa:pl4ystore/ppa
sudo apt update && sudo apt install -y osmo-banc-repo
sudo apt update && sudo apt install -y osmo-all
sudo dspcon --dl-rom-web
sudo qosmocon --dl-l1-web
```

Already on `osmo-dsp`? `sudo apt install osmo-all` adds the gr-gsm side.

### What the lines do

- `osmo-banc-repo` adds Osmocom's own package repository and its key. Install it **before** the bench, and run the `apt update` after it: without it apt takes Ubuntu's older Osmocom packages and `interface` does not start.
- `dspcon --dl-rom-web`: **the TI DSP ROM is not in any package.** You download it yourself, once. It fetches the ROM, then starts the DSP. Once it is running, stop it with Ctrl-C.
- `qosmocon --dl-l1-web`: the layer 1 firmware is not in any package either. Once, from <https://github.com/bbaranoff/firmware>. Once it is running, stop it with Ctrl-C.

## Run

Everything in one tmux session, one pane per program:

```sh
sudo osmo-all tmux
```

Options: `osmo-all [ccch_scan] [pbx] [grgsm] [tmux]`

Stop: `sudo osmo-all stop`

Or by hand, one command per terminal, in this order:

```sh
sudo interface
sudo osmocom
sudo dspcon
sudo qosmocon
sudo mobile -c /root/.osmocom/bb/mobile.cfg
```

## Test

### The phone is registered

```sh
telnet 127.0.0.1 4247
```

Then, in the mobile's console:

```
enable
show ms
```

`show ms` should report that service is normal.

### Echo call

The echo test needs `pbx`. Start the bench with it:

```sh
sudo osmo-all pbx tmux
```

Then, in the mobile's console:

```
enable
call 1 600
```

### gr-gsm on the simulated air

Needs the `osmo-all` package.

```sh
grgsm capture -T 5 air.cfile
grgsm decode air.cfile
```

## What is here

| Command | Package | What it is |
|---|---|---|
| — | `osmo-banc-repo` | Osmocom's package repository and its signing key, set up for apt. Install it first, then run `apt update`. |
| `osmocom` | `osmo-banc-operator` | Launcher and configuration of the Osmocom network services. The services themselves (osmo-stp, osmo-hlr, osmo-mgw, osmo-msc, osmo-bsc, osmo-bts-trx, osmo-sip-connector) come from Osmocom's own repository. |
| `interface`, `no_rf` | `osmo-banc-interface` | The simulated air. Bridge between osmo-bts-trx and the emulated DSP, burst multiplexer per timeslot, and a radio that serves the same air as I/Q over rtl_tcp. |
| `dspcon` | `c54x-exe` | The Calypso DSP: a TI C54x emulator running the mask ROM. |
| `qosmocon` | `qosmo` | The Calypso ARM in QEMU, loading `layer1.highram.bin` like osmocon does. |
| `mobile`, `ccch_scan`, ... | `osmocom-bb-host` | Layer 2/3 programs of OsmocomBB. |
| `grgsm` | `gr-gsm` | gr-gsm on the radio of the interface, as on real air: `grgsm capture`, `grgsm decode`, `grgsm livemon`. |
| `pbx` | `osmo-banc-pbx` | Asterisk and osmo-sip-connector configuration. |
| `configs`, `install_configs` | `osmo-banc-operator` | The configuration files at their places. |
