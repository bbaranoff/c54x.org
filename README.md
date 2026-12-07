# osmo-ppa

A GSM bench without RF, for Ubuntu 24.04 (noble): an Osmocom network, a simulated air interface and an emulated Calypso phone (TI C54x DSP + ARM in QEMU) running the real OsmocomBB layer 1.

PPA: <https://launchpad.net/~pl4ystore/+archive/ubuntu/ppa>

## Install

Pick one of the two metapackages:

| Metapackage | What you get | What you still download |
|---|---|---|
| `osmo-all` | Everything, with GNU Radio, gr-gsm and five prebuilt firmware images. | The DSP ROM. |
| `osmo-dsp` | The same without GNU Radio and without the firmware package. | The DSP ROM and the layer 1 firmware. |

### 1. Add the repositories

```sh
sudo apt install software-properties-common
sudo add-apt-repository ppa:pl4ystore/ppa
sudo apt update
sudo apt install osmo-banc-repo
sudo apt update
```

`osmo-banc-repo` adds Osmocom's own package repository and its key. The `apt update` after it is required.

### 2. Install the bench

```sh
sudo apt install osmo-all
```

or

```sh
sudo apt install osmo-dsp
```

### 3. Download the DSP ROM

**The TI DSP ROM is not in any package.** You download it yourself, once:

```sh
sudo dspcon --dl-rom-web
```

It fetches the ROM, then starts the DSP. Once it is running, stop it with Ctrl-C.

### 4. Download the layer 1 firmware (`osmo-dsp` only)

With `osmo-all` the firmware is already there (package `osmo-norf-firmware`): skip this step.

```sh
sudo qosmocon --dl-l1-web
```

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
| `configs`, `install_configs` | `osmo-banc-configs` | The configuration files at their places. |
