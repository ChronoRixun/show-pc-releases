# show-pc release lists

This repository publishes the signed update lists that the [show-pc launcher](https://github.com/ChronoRixun/show-pc-launcher) reads at `https://releases.aethyrion.org/v1/`.

- `v1/<repo>.json` lists the recent releases of one repository: the launcher itself and each game's engine and server sets. Each entry has its version, its channel and its files, with their sizes and SHA-256 hashes.
- `v1/<repo>.json.sig` is an Ed25519 signature of that file.

The launcher accepts a list only when its signature matches a key built into the launcher, it names the right repository, it has not expired and it is not older than a list it has already seen. Otherwise, it asks GitHub's release API as before. Every file is still downloaded from the repository's own GitHub release and checked against its published hashes. The lists only say which releases exist.
