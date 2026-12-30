# BlockDAG v0.3.0 RC1 release notes

**Changes since v0.2.0 RC3** · 30 December 2026 · Linux AMD64 · Mainnet 1404

A new or returning node can now download a verified copy of both parts of the chain in parallel. Older peers can still help it catch up. Operators can also schedule incremental backups while the node stays online.

## Before upgrading from RC3

**Check persistence before stopping the old node.** Confirm that the account running the service can read and execute its node binary. Verify that the native chain has been written to disk recently or that you have a known-good, recoverable backup. If you cannot confirm these checks, keep the node running and arrange recovery first. A dashboard at the tips alone cannot confirm what is on disk.

Preserve the wallet, node identity, configuration, previous software, chain data and any pool accounting records. Read `UPGRADE.md` in the package before changing the installation. RC1 retains existing settings, so review inherited network limits, RPC exposure and payment settings.

## Joining Mainnet and catching up

| Area | What changes for operators |
| --- | --- |
| Finding peers | RC3's normal node defaulted to 26 total peers and 6 inbound. RC1 removes those fixed application defaults, reuses known addresses and follows peer referrals. Available resources, reachability and operator settings still matter. |
| FractalSync | New and returning nodes look for providers of paired native and EVM state. They can fetch verified pieces from several providers at once and skip local execution of the history covered by an accepted checkpoint. |
| Older peers | Automatic mode keeps the legacy download path available. Each request can contain **up to 2,000 block hashes**. Replies can be shorter. The receiver requests the gaps and retries with other eligible peers while continuing to look for faster state transfers. |
| Verifying state | The receiver checks Mainnet history directly and asks independent peers to confirm the offered checkpoint. A referral helps locate a peer. It carries no vote. A block-only peer can supply useful data without approving a checkpoint. |
| Reaching the tips | The node checks both databases after reopening them. The target for the handoff to ordinary sync is the final **0–3 minutes**. If the checkpoint has aged during transfer, verified pieces can help it catch up to a newer one. |

**What to expect on a mixed network.** If no usable paired checkpoint is available, the legacy path requires local validation and execution. A node with too few independent witnesses can wait for more peers. Sync time varies with the available sources, bandwidth and disk performance.

## Fixes for restarts and interrupted downloads

- The launcher sets readable executable permissions and the node checks that state has been saved at shutdown. Startup distinguishes a retained node identity from a partial chain database.
- The receiver rechecks verified data after an interruption, reuses matching local history and fetches missing ranges. It checks space for both incoming data and a writable database before switching.
- Historical validation now accounts for early Mainnet records when rebuilding native state. Conflicting evidence or an incomplete native/EVM pair prevents activation.
- A damaged discovery entry no longer costs the whole peer cache. Recovery preserves a damaged peer penalty file for diagnosis.

## LiveSeal backups

Normal nodes and pools can opt into LiveSeal at installation. Choose a separate backup destination and a schedule. The default interval is **15 minutes**. The first run establishes a baseline. Later runs update the same backup using changed data while the live node keeps running. The backup can trail the live tips.

Backups wait for verified, advancing native and EVM heads and pause during catch-up. Keep separate backups of keys, configuration and pool accounting data.

## Pools, mining and administration

- Mining waits for verified chain readiness. The pool sends work to each miner independently and replaces outdated job notifications.
- The pool checks submitted work against the assigned job difficulty. Durable accounting handles duplicate submissions and restarts. Credit ordering is deterministic.
- Payment checks cover the canonical native block, linked EVM state and maturity. Uncertain payments stay on hold for review. **New pools start with automatic payments off.** Existing pools retain their settings.
- New profiles bind RPC and profiling to the local machine by default. Peer networking remains available. Local pool administration requires explicit setup.
- Block-hash and chain-statistics RPC requests support pages of up to 10,000 orders. This is separate from the peer download limit.

## Testing this candidate

The package includes matching source, build instructions and an installation checker. An offline rebuild reproduced the archive byte for byte. Earlier RC1 builds completed live Mainnet catch-up tests. This exact build has passed isolated checks. A full legacy-only Mainnet run and live ASIC-to-payment operation remain unconfirmed for this build.

For a useful test report, include the archive checksum, install or upgrade path, time to first peer, sync mode, and whether both heads keep advancing after a clean restart. Remove credentials, wallet information and private addresses from logs before sharing.
