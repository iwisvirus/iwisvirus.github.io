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

**November 6, 2026 | Initial project requirements**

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
- If following status could not be verified, keep the voter separate rather than automatically treating them as a follower or non-follower.

**November 9, 2026 | Accessing the comments**
- Without signing in, only 12 comments could be read
- Signing in through a separate browser session made the full count possible
- Follower status had to be checked one account at a time

**November 10, 2026 | Interim count (7:00 PM)**
- Reviewed 309 visible comments and replies, including GIFs (Instagram showed 310)
- Counted 283 unique ballots, one per account
- Verified 11 voters as following all three accounts
- Excluded 24 confirmed non-followers (114 points)
- Kept 248 unverified ballots in the total
- This count covered Instagram only, not in-salon votes

| Costume | Points |
|---|---:|
| Jack Sparrow | 308 |
| Woody | 211 |
| Kitsune | 159 |
| Snow White | 125 |
| Black Cat | 51 |
| Dwayne Johnson | 42 |
| Judy | 40 |
| The Nun | 36 |
| Dino | 35 |
| Saja Boys | 30 |
| Purge | 27 |
| Waldo | 15 |
| Minions | 15 |
| Haunted Doll | 11 |
| Tiger | 11 |
| Cleopatra | 5 |
| Screaming Ghost | 5 |
| Witch | 2 |
| Vampire | 1 |
| Giyu Tomioka | 1 |
| Total | 1,130 |

**November 15, 2026 | Random draw**
- Picked three random voters and confirmed they followed all three accounts on that date
