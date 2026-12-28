---
layout: post
title: Adele | Instagram Vote Counting & Verification
date: 2026-11-12
categories: Automation
---

**Project overview**

- Objective: Count votes submitted through an Instagram Halloween costume competition.
- Platform: Instagram.
- Source: [Halloween Instagram Post](https://www.instagram.com/p/DfDcGyXHywT/)
- Goal: Identify the most popular costume candidates using a weighted voting system.
- Additional requirement: Verify whether each voter follows all three required Instagram accounts.
- Required accounts:
  - @adelebeauty_official
  - @adelehair_downtown
  - @adelehair_official

**Voting candidates**

The competition included 20 candidates:

- Jack Sparrow
- Snow White
- Haunted Doll
- Witch
- Cleopatra
- Judy
- Saja Boys
- Black Cat
- Screaming Ghost
- Vampire
- Woody
- The Nun
- Giyu Tomioka
- Waldo
- Purge
- Minions
- Kitsune
- Dwayne Johnson
- Tiger
- Dino

---

**2026-12-26 | Initial project requirements**

- Established the voting rules and point distribution.
- Each voter could submit up to three different costume choices.
- Points were distributed according to ranking:
  - 1st choice: +3 points
  - 2nd choice: +2 points
  - 3rd choice: +1 point
- If a voter submitted only one candidate, that candidate received +3 points.
- If a voter submitted two candidates, they received +3 and +2 points.
- Repeated candidates were not supposed to receive multiple placements.
- The objective was to produce a complete point count for all 20 candidates.

**Account eligibility requirements**

- Ideally, only count voters following all three required Instagram accounts.
- Check each voter's following list against:
  - @adelebeauty_official
  - @adelehair_downtown
  - @adelehair_official
- If following status could not be verified, keep the voter separate rather than automatically treating them
