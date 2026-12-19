# clone-lin-maker-clipper-yank

Experimental **LIN** clone of MakerDAO / Sky `Clipper.yank` — the Dutch-auction
cancel (`auth`, **no** `isStopped`, `dog.digs` of remaining `tab`,
`vat.flux` of remaining `lot` to the authorized caller, then `_remove`).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [sky-ecosystem/dss](https://github.com/sky-ecosystem/dss) `fa4f6630afb0624d04a003e920b0d71a00331d98`
  - `src/clip.sol` sha256 `1ea897fc0e8e0964a2e5098716d86fdcd93d11e0b2e4f65998eb1b7650d167de` blob `c43d8fff46a4ad225d1fa031b4b1de618345cba7`
  - License AGPL-3.0-or-later. This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_maker_clipper_yank.lin`](src/lin_maker_clipper_yank.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/maker_clipper_yank_c11.c`](test/oracles/maker_clipper_yank_c11.c)
- **Transpilable kernel:** [`test/oracles/maker_clipper_yank_kernel.c`](test/oracles/maker_clipper_yank_kernel.c)
- **Proofs (lin-open only):** `examples/maker_clipper_yank/` and `make maker-clipper-yank-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256 rad/wad/ray. Not a production clipper replacement.

Named goldens (`WAD=1000`, `RAY=10000`):

| id | call | value |
|---|---|---|
| running(0) | usr==0 | **0** leftover of not-running-auction |
| running(1) | usr!=0 | **1** |
| auth_ok(1) | wards==1 unlike redo | **1** |
| auth_ok(0) | not-authorized | **0** |
| anyone | wards required unlike redo | **0** |
| stopped_ok(0..3) | NO isStopped unlike kick/redo/take | **1** |
| is_stopped_gate | no breaker | **0** |
| kicks_inc | NO ++kicks unlike kick | **0** |
| coin | no tip/chip unlike kick/redo | **0** |
| flux_to_usr / flux_to_sender | gem to caller not vault | **0 / 1** |
| digs_tab(50000) | entire remaining tab | **50000** |
| next usr/tab/lot | delete sales | **0** |
| same_id(8) | no new id | **8** |
| mul(7e9,3e9) | overflow fail-close | **0** |

`usr` / `ward` / `tab` / `lot` are arguments (Solidity uses `sales[]`,
`wards[msg.sender]`, `dog.digs`, `vat.flux`).

## Reproduce proofs (in lin-open)

```
make maker-clipper-yank-proof
```

## Not claimed

Uint256 rad/wad/ray / mainnet Clipper.yank / OSM / Abacus / `dog.digs` / `vat.flux` host parity.
LIN replacing Maker, Sky, clipper, or the EVM. TVL or dollar savings. zk soundness.
`Clipper.kick` start (`++kicks` + auth + isStopped(1) + always-pay).
`Clipper.redo` reset (anyone + isStopped(2) + cannot-reset + chost skip).
`Clipper.take` buy math. Hidden `sales[]` maps.
