# BlockDAG v0.3.0 RC1.1 for Linux AMD64

**Mining Readiness Patch · Mainnet 1404 · unsigned testing candidate**

This package is intended for controlled community testing. It contains all eleven programs, the installer, full source and rebuild instructions. The changes target template availability during a restart, a quiet chain or a rapidly changing native/EVM head. See [what changed](CHANGELOG.md) and the [test procedure](VALIDATION.md).

**Keep an operating reference node and a verified recovery path.** The new stationary check needs two other upgraded peers on distinct direct addresses. Older peers can still serve their usual roles on an advancing chain. A single upgraded node with only legacy peers cannot prove stationary recovery.

## Verify the package

Use the SHA-256 received through an independent trusted channel. A checksum verifies file integrity. This package has no publisher signature. From the folder containing the tarball and checksum on Linux, run

```sh
sha256sum -c bdag-community-v0.3.0-rc1.1-linux-amd64.tar.gz.sha256
tar -xzf bdag-community-v0.3.0-rc1.1-linux-amd64.tar.gz
cd bdag-community-v0.3.0-rc1.1-linux-amd64
./portable verify
python3 -IB check-install.py
./runtime/bin/blockdag-node --version
```

| File | SHA-256 |
| --- | --- |
| Linux AMD64 tarball | `3c8913f42074f0a347b37501ba799db49bfe28f0abaad99d9377fc8fd5c1df4f` |
| Embedded `SOURCE.zip` | `0f03e36a8d9085c23c6281964d88a8d3d39f2deeff836dbcb6c227dc48a9e7c3` |
| `runtime/bin/blockdag-node` | `a8f2418ab3df16ab71ce259d1f7033da14d565ec19f1777b8424fdc752c7f3c5` |
| Source patch from RC1 | `183fbf745db39f9d2bcda789625981fc6993b3bb02971e206f552805c43d5177` |

## Stage a test

Read the extracted `README.txt` and `UPGRADE.md`. Use the complete package as the installation account. Keep the current archive and its data, identities, keys, wallet, pool database, journal, backup and configuration. Avoid changing the executable underneath an active service. For an RC3 upgrade, confirm the service user can read the executable and verify the last persisted native and EVM heads or an independently usable backup before stopping. If that evidence is missing, keep the working process online until a safe recovery path is available.

For an **existing managed deployment**, set `BDAGRIG_HOME` to its verified current home. Use `./portable stage` with no fresh-install options. For a **new test node**, select a separate empty home and use `./portable stage --node`. Only a dedicated new pool should use `--pool`. The launcher defaults to a pool if no new profile is supplied.

```sh
python3 -IB check-install.py "$BDAGRIG_HOME/releases/stack-v0.3.0-rc1.1"
```

Staging does not activate services. Confirm the exact existing installation, prior selector, service ownership, mounts, backup, identities, payout settings and network before an authorized switch. Follow `UPGRADE.md` for `./portable up`, status, acceptance and rollback. Do one node at a time on live installations. Avoid fleet-wide or simultaneous production restarts. Never run two installations on the same store or remove an unfinished recovery marker. An older selector alone cannot restore a database.

## Evidence and known limits

The candidate passed 14 mining checks, the 135-test Mainnet suite and 41 reliability checks. The suites overlap. Focused concurrent tests passed three times under the Go race detector. The source patch reapplied with zero fuzz and reproduced all 6,217 files in the RC1.1 source archive. Ten executables matched RC1 byte for byte.

The tests use controlled records, clocks, loopback peers and isolated installer fixtures. They do not prove uninterrupted mining on a live network. The next evidence is sustained template availability, continued native and EVM progress and actual accepted work after recovery. Keep any live findings tied to this exact build.
