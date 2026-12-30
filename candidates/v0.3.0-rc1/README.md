# BlockDAG v0.3.0 RC1 for Linux AMD64

**Mainnet 1404** · 30 December 2026 · Unsigned release candidate for evaluation

[Changes since v0.2.0 RC3](CHANGELOG.md) · [Archive checksum](bdag-community-v0.3.0-rc1-linux-amd64.tar.gz.sha256)

This review covers the Linux AMD64 archive. The instructions below apply to
reviewers who have the matching candidate. This pull request does not publish
downloads or change the stable release. Check the [release list](https://github.com/bdag-community/bdag-stack-releases/releases)
for availability before installation.

| Candidate file | SHA-256 |
| --- | --- |
| `bdag-community-v0.3.0-rc1-linux-amd64.tar.gz` | `d9f91aa602140743959479966c99f0793896cf0b68b4fda8fd30445c6a2eb06b` |
| `SOURCE.zip` inside the archive | `dadf826ad0411e5560894c39347a164272dbf2c4eef84f66a5bef5360b24d7db` |

The source ZIP includes the build scripts, module cache and notices. Check the
source digest before running the offline build. An independent rebuild must
produce the same archive digest. Compare checksums using a trusted copy.

## Verify the download

Obtain the archive and its checksum from the same reviewed release. The checksum detects changes. Confirm the sender independently.

In Bash, start in the directory containing the archive and its checksum. Stop on any error.

```bash
set -e
sha256sum -c bdag-community-v0.3.0-rc1-linux-amd64.tar.gz.sha256
tar -xzf bdag-community-v0.3.0-rc1-linux-amd64.tar.gz
cd bdag-community-v0.3.0-rc1-linux-amd64
./portable verify
```

The archive contains the launcher, runtime, 11 executables, installation checker, release notes, upgrade guide and matching `SOURCE.zip`. See `source/BUILD.md` inside that ZIP for offline rebuild instructions.

## Upgrading an existing node or pool

**Before stopping RC3**, verify that the service account can read and execute the running node program. Confirm a recent durable write against Mainnet or verify a recoverable backup. If persistence or permissions are uncertain, keep the service online while arranging recovery. Protect your wallet, identity, configuration, data and pool journal.

Read the extracted `UPGRADE.md` before staging. Select your existing `BDAGRIG_HOME` explicitly. Preserve the previous version for rollback. Do not use the fresh-install steps below, overwrite another RC1 trial or let two processes write to the same database.

## Installing a fresh normal node

Use a regular user with a private home, local Docker Engine and Compose plugin, Bash, Python 3, coreutils, findutils and util-linux. First use needs network access for base images and packages. Allow room for the live chain, transfer cache, a writable copy and growth. A 47 GB transfer can require roughly another 47 GB for the writable copy alone. A returning node may also retain its previous data.

Continue in the extracted directory. The check below stops if the proposed home already exists.

```bash
set -e
export BDAGRIG_HOME="$HOME/.local/share/bdagrig"
test ! -e "$BDAGRIG_HOME"
./portable stage --node
python3 -B check-install.py "$BDAGRIG_HOME/releases/stack-v0.3.0-rc1"
./portable up
./portable status
```

**Optional live backup.** Replace the staging line above with the following command to enable LiveSeal. Use your own absolute path to a dedicated empty directory on a separate mounted drive, writable by the service user. Avoid links and spaces. The interval accepts whole minutes or hours.

```bash
./portable stage --node --liveseal /mnt/backup/blockdag --every 15m
```

**Pool operators.** Read `README.txt` and `UPGRADE.md` before selecting `--pool`. Secure the wallet, verify the beneficiary and test journal recovery. Keep automatic payments off during evaluation. Existing installations retain their payment settings.

## Checking progress

Leave automatic discovery and sync enabled. Use `./portable status` and the node logs. Confirm Mainnet 1404, check that both native and EVM heads advance over successive observations, and watch for the handoff to ordinary sync within the last three minutes. A transfer may need to wait for independent witnesses. If space runs low, check the data filesystem and leave active state, backups and verified download data intact.

Mining and optional LiveSeal wait for verified chain readiness. Check the first completed backup and a later increment before relying on recovery. See `RELEASE-NOTES.md` in the archive for testing notes.
