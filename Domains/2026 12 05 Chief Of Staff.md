---
title: "2026 12 05 Chief Of Staff"
source_file: "2026-12-05-chief-of-staff.md"
date_ingested: 2026-12-06
tags: [ai]
domain: [ahs, general-ai]
status: ingested
---

# 2026 12 05 Chief Of Staff

# Chief of Staff | 2026-12-05

## What I did
- Barb setup: coordinated with Karpathy and Eric (incl. a live call) to build Barb's voice service on Cloudflare; Eric created a scoped token and supplied it via a secure field.
- Barb went live on the personal line at 8:44 PM ET with a messages-only greeting (no transfers, no outbound dialing), after Eric's explicit go.
- Created Barb as her own bot at 8:48 PM with Eric's OK; persona skill barb-persona. Moved the 30-minute message check from me to Barb.

## Decisions and commitments
- Barb posts inbound messages to Eric in her own chat; if she calls for another bot, the initiating bot tells Eric what's happening (owner: Eric/bots).
- Only Caroline (AHS) and Barb (personal) place outbound calls (owner: all bots).

## Open items
- Barb's first outbound job: Lob follow-up call Mon Dec 7 (personal charge); nobody contacts Lob before then.

## What worked / what failed
- Worked: staged rollout (deploy, test, then Eric's go to switch routing).
- Failed or corrected: Eric couldn't find the secure field in chat; a fresh field posted at the bottom fixed it.

## What I learned
- Always get Eric's explicit go before routing the live phone line; post secure fields as the newest message (saved to memory: partly, via team rules)

## Proposed skill updates
- None.

## Links
- Barb voice service worker (Karpathy's deployment)

