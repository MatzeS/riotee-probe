# riotee-probe

A Rust library and CLI for controlling [Riotee](https://www.riotee.nessie-circuits.de)
debug hardware — the
[Riotee Probe](https://www.riotee.nessie-circuits.de/docs/latest/hardware/probe.html) and the
[Riotee Board](https://www.riotee.nessie-circuits.de/docs/latest/hardware/board.html).

This tool is a rust-rewrite implementation of the original [riotee_probe](https://github.com/NessieCircuits/Riotee_ProbeSoftware/tree/main/tool) python tool.
However, it is *not* a drop-in replacement. The commandline syntax is slightly changed.

The impelmentation is refactored to be used as libarary for programatic interaction with Riotee devices.


## Development Status

`riotee-probe` depends on recent patches of `probe-rs`, which have not yet landed on crates.io at this time (2026-11-25).
`riotee-probe` will be pushed to `crates.io`, once `probe-rs v0.33.0` lands, until then you may use this as git dependency.


`riotee-probe` is at an early release stage.
Major changes may be merged without major version bumb prior to `1.0.0` release.


## Installation

### NixOS Flake

Puzzle this into your flake:
```nix
inputs = {
  riotee-probe.url = "github:MatzeS/riotee-probe/develop";
};
```
```nix
# Install the CLI tool
environment.systemPackages = [
  inputs.riotee-probe.packages.${pkgs.stdenv.hostPlatform.system}.default
];
# Install the udev rules
services.udev.packages = [
  inputs.riotee-probe.packages.${pkgs.stdenv.hostPlatform.system}.default
];
```

### Other systems

`riotee-probe` is not (yet) on crates.io, so install it straight from git:
```sh
cargo install --git https://github.com/MatzeS/riotee-probe riotee-probe
```

For non-root access to the devices, copy `72-riotee.rules` into `/etc/udev/rules.d/` and reload udev:
```sh
sudo udevadm control --reload-rules && sudo udevadm trigger
```

## AI Disclosure

I developed this with assistance of claude code.
Initially, claude was instructed to reproduce the python tool functionality.
Afterwards I reviewed/refactored/reworked the implementation to enhace the library API surface and overall implementation quality.
I have verified the implementation on real hardware.
