---
rpip: ""
title: Temporarily Pause Deposit Pool Assignments
description: Disable Deposit Pool assignments ahead of Ethereum's Izar upgrade.
author: Dr Doofus (@DrDoofus-MD-PhD-DDS)
discussions-to: ""
status: Draft
type: Protocol
category: Core
---

## Abstract

This RPIP proposes temporarily disabling Deposit Pool assignments by setting `deposit.assign.enabled` to `false`.

## Motivation

Given the accelerated timeline for Ethereum's post-quantum transition, Node Operators may not have sufficient time to register post-quantum (PQ) keys for newly matched megapool validators ahead of Izar.

Under the current Izar specification, validators that reach the fork without an eligible PQ registration will be exited. Unless successfully consolidated, their ETH may be unavailable for withdrawal for approximately 73 days, during which time it will earn no staking rewards.

We can limit the amount of ETH subject to this delay by pausing matching now.

## Specification

Under [RPIP-33](RPIP-33.md), we request that the Security Council set `deposit.assign.enabled` to `false` as soon as possible.

## Rationale

Pausing new assignments limits exposure to delayed withdrawals. Existing matches are unaffected.

## Security Considerations

Idle ETH reduces rETH yield. Disabling assignments does not release ETH reserved for queued validators. This ETH earns no staking rewards and remains unavailable for rETH redemptions. User deposits remain enabled but users can leave the queue at any time.

The pause has no automatic expiry. The Security Council or pDAO SHOULD re-enable assignments once the risks associated with the Izar transition have been sufficiently mitigated.

## References

- [RPIP-33](RPIP-33.md)
- [Ethereum consensus specifications – Izar fork](https://github.com/ethereum/consensus-specs/blob/master/specs/izar/fork.md)

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
