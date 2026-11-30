# BDAG community stack releases

This repository hosts releases and corresponding source for the BDAG community
stack. Release assets include their source references, checksums and
third-party license notices.

## Community update — Stack v0.1.3

The BDAG Community Stack v0.1.3 removes the previous cutoff that could prevent
an existing node from upgrading after a particular point in the chain. Operators
can take part in the upgrade without a calendar deadline.

The node checks its existing chain history when it starts. If the native chain
and EVM database match and the recorded history supports the upgrade, it can
continue from that history. If the history is incomplete, mismatched or already
past the transition, recovery of a matching pair of chain databases may be
needed before the node can continue.

The network's upgrade rules remain the same. Miners signal support in
100,000-layer windows. When at least 75,000 distinct layers signal in a
completed window, the upgrade locks in. Activation follows the existing delay
and other published conditions.

Existing operators should keep their node data, peer identity, pool and mining
configuration when upgrading. Check the release notes and the SHA-256 checksum
for your download before installing.

[Download Stack v0.1.3 and read the release notes](https://github.com/bdag-community/bdag-stack-releases/releases/tag/stack-v0.1.3)

The standalone node dashboard source is available at
https://github.com/bdag-community/node-dashboard.
