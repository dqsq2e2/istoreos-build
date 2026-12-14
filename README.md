# PHX-R3588 iStoreOS

[Run the firmware workflow](https://github.com/dqsq2e2/istoreos-build/actions/workflows/phx.yml) with a branch or full commit from [the board source](https://github.com/dqsq2e2/istoreos/tree/codex/phx-r3588/phx-r3588). Every build updates feeds and plugin sources. See `phx-addon-sources.tsv` in the release for the versions used. A separate publishing job can upload the verified artifacts to [Releases](https://github.com/dqsq2e2/istoreos-build/releases).

For LuCI use `*-sysupgrade.bin` only. It supports the named PHX GPT partitions with or without RKdev. `*-emmc.img.gz` replaces the disk layout and includes RKdev. Verify `SHA256SUMS` and back up settings before installing. A pre-sysupgrade installation needs a compatible platform handler before the first web update.
