<!-- SPDX-License-Identifier: AGPL-3.0-or-later -->

# 003: Retire polis-bridge

- **Status:** decided
- **Decided by:** Jodson Graves (maintainer)
- **Date:** 2026-12-23
- **Closes:** Gate 1 (decision 001) without approval, and every later phase and gate in PLAN.md

## Decision

NTARI is retiring polis-bridge. The project stops after its research phase, and this repository is archived: it stays public and readable, but takes no more changes.

## Why

Used as a mechanism in NTARI's bylaws, the bridge would be a Sybil vulnerability. A Sybil attack is one person posing as many, to gain influence meant to be handed out once each.

- **It checks accounts, not people.** The bridge would admit a voter because their Slack account is on a federation's roll. Its audit proves that nobody skipped that check (PLAN.md §3). It can't show that two accounts belong to two different people. The Gate 1 draft asked for one Slack account per member (decision 001, §5), but only an admin's care in keeping the roll would have upheld that.
- **A vote can be passed on.** Pol.is identifies a voter by their round pseudonym (xid) alone, so anyone who learns an xid can vote with it (decision 001, §0).

The plan was for a round to inform a decision and never to bind one. But Gate 4 would have made Pol.is an official deliberation venue, and one person with several accounts could then shape the opinion map members rely on.

## What the bylaws use instead

The bylaws (P1-001, Bootstrap Board v1.0, §§6.11–6.14) set one vote per member, however many accounts that member holds. They rest it on personhood ceremonies and a ballot stamp that counts once per person. They don't mention Pol.is, so retiring the bridge changes nothing in them.

This decision doesn't solve the same problem elsewhere. Until the ceremonies are running, a vote held in Slack also treats one account as one person.

## What was done, and what stays

- The bridge itself was never built. The work stopped at Gate 1, with research notes and test code only.
- The research stays available in `docs/research/` and `research/`. It includes the Pol.is vote-impersonation weakness that this project found and reported, which the maintainers fixed in [compdemocracy/polis#3048](https://github.com/compdemocracy/polis/pull/3048).
- Decision 002 (an NTARI-owned server) was also written for other projects. This record ends only the bridge's part in it.

## If someone wants to reopen this

Start a new proposal. It has to show how each participant is known to be one distinct person, without recording who they are.
