# Kodiak

This directory covers the **Kodiak** family of Qualcomm SoCs.

## Supported SoCs

- **SC7280**
- **SM7325**
- **QCM5430**
- **QCM6490**
- **QCS5430**
- **QCS6490**

*(Also known as Snapdragon 7c+ Gen 3 / 778G)*

## Used in

- Radxa Dragon Q6A

## Layout

- `prog_firehose_ddr.elf` — Firehose programmer, shared across the Kodiak family.
- `<board>/` — board-specific flash assets.
  - `radxa-dragon-q6a/provision_ufs31_lun0_only.xml` — one-time UFS provisioning (single LUN 0 filling the module). Required before flashing a brand-new, unprovisioned UFS module; apply with `edl-ng --memory ufs provision <xml>`.

*Source: [Kodiak](https://linux-msm.github.io/mainline-status/soc/kodiak) — [Qualcomm mainline status](https://linux-msm.github.io/mainline-status/) ([linux-msm/mainline-status](https://github.com/linux-msm/mainline-status)).*
