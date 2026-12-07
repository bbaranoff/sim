# sim

The SIM of the bench: softSIM, pySim, PC/SC reader.

A **logical module** of the GSM bench ([osmo-operator](https://github.com/bbaranoff/osmo-operator)), taken out of it for the
migration to independent modules ([osmo-ppa/operator-full/MIGRATION.md](https://github.com/bbaranoff/osmo-ppa/blob/main/operator-full/MIGRATION.md)).
One module per function of the bench; each configuration and each script lives in the module of its function.

Made of: softSIM, pySim.

## State

**First step of the split: the files, as they are.** Copied unchanged from osmo-operator at commit `ac030f6`
(2026-12-04), at the same paths. Nothing is rewired yet: the scripts still expect the osmo-operator tree
(`/opt/GSM/osmo-operator`, its `lib/`, its `configs/`), there is no `debian/` and no package. osmo-operator itself
is untouched and remains the reference until the module is packaged and in `osmo-operator-full`.

To do: paths and dependencies on the other modules, `debian/` (arch all, `/opt/GSM/sim`), `make deb`, the PPA.

## Files (13)

| file | from osmo-operator |
|---|---|
| `iso_modules/51-softsim.sh` | same path |
| `patches/osmocom-bb-plmn-a6-reinsert.patch` | same path |
| `patches/osmocom-bb-sim-plmn-from-bcd.patch` | same path |
| `tools/osmo-sim-install.sh` | same path |
| `tools/osmo-sim.sh` | same path |
| `tools/softsim/0001-simos-comp128v1-a38.patch` | same path |
| `tools/softsim/0002-sap-serve-next-client.patch` | same path |
| `tools/softsim/0003-sap-log-timestamps.patch` | same path |
| `tools/softsim/0004-pcsc-disconnect-idempotent.patch` | same path |
| `tools/softsim/comp128.rb` | same path |
| `tools/softsim/make_sim_op1.py` | same path |
| `tools/softsim/ruby_compat.rb` | same path |
| `wiki/SIM.md` | same path |

## Licence

GNU GPL version 3 or later, as osmo-operator (`LICENSE`).
