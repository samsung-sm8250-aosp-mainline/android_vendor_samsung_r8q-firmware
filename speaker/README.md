# Speakers of the Galaxy S20 FE

| Files | Origin |
|---|---|
| `cirrus/cs35l41-dsp1-spk-prot-r8q-*` | `cs35l40-{rcv,bot}-dsp1-spk-prot.{wmfw,bin}` of the stock vendor partition, renamed: `rcv` is `left`, `bot` is `right`. Speaker protection, property of Cirrus Logic and Samsung |
| `soundbooster.bin` | the speaker parameters in `audconf/OPEN/Speaker_cal.acdb` of the stock vendor partition: device 13, application type 0x11130, 48 kHz. Property of Samsung |

`soundbooster.bin` is in the format of `sound/soc/qcom/qdsp6/q6routing.c`, in
little-endian 32-bit words: `Q6TN`, port, rate, channels, topology, number of
modules, the modules, and for each parameter its module, ID, size and value.
Parameters 0x1031c to 0x1031e of module 0x1031f are left out, the DSP refuses
them.

The factory calibration is not here. Every phone has its own in the `sec_efs`
partition.
