# WhatsApp to Telegram Migration Plan

MiniPay (Opera) community intake moved from a WhatsApp-based flow to the Telegram verification and routing bot [@MP_verification_bot](https://t.me/MP_verification_bot). The earlier flow could reach people, but it was often imprecise and could not moderate or segment a large user base. Triage now runs on the bot, which routes users to eight regional communities and supports the MiniPay (Opera) ambassador network of 30,000.

This document is a case study and playbook for that plan. It covers the problem, the constraints, the phased rollout, and the design choices behind the live intake path.

## The problem

Community intake lived on WhatsApp. People arrived in one shared channel, and the team handled requests by hand. That setup worked for a small group. It broke down as the user base grew.

There was no country-level segmentation. A person from Nigeria and a person from Brazil landed in the same intake path, so regional communities could not receive the right members without manual sorting.

Moderation was hard. WhatsApp did not give the team a clear gate before someone joined a community. Admins had little control over who entered, and a large shared intake made abuse and off-topic traffic harder to contain.

There was no consent step. Users were not asked to accept a privacy policy before the team handled their request. Phone numbers and chat history sat in a messaging app that was never designed as a verification system.

Handling stayed manual. Staff read messages, guessed the right destination, and forwarded people one by one. The process was slow, uneven, and easy to get wrong. The team needed a path that could verify a user, detect a country, and route that person without storing a phone number.

## Goals and constraints

The plan had a short list of goals. Each one limited what the bot was allowed to do.

- Privacy first. The system must not store phone numbers.
- Per-country communities. Users should land in the regional group that matches their country.
- Admin control. A person should not enter a community until an admin can approve the join.
- Free-tier hosting. The first production home had to fit a free host.
- Fast rollout. The funnel had to go live before a full database-backed router existed.

Stack: Python, Telethon, FastAPI, Supabase, Render.

## Migration approach

The work shipped in two phases. Phase 1 put a working funnel in production with a fixed country list. Phase 2 replaced that list with database-driven routing and added the controls the live communities needed. Phase 1 came first. Phase 2 is also live.

### Phase 1, Foundation

Objective. Stand up a project that could be deployed and reached by users.

What was delivered. A project scaffold and a deployment setup for the verification bot.

Risk reduced. The team could test a real service instead of designing the intake only on paper.

Exit criteria. The scaffold deployed, and the bot could be reached in a test environment.

### Phase 1, User funnel

Objective. Put a clear, consent-first path in front of every new user.

What was delivered. A `/start` entry, acceptance of the [MiniPay privacy policy](https://minipay.to/privacy-statement), and native contact sharing so the user sends their own contact from Telegram.

Risk reduced. Intake no longer started with an informal chat and no recorded consent.

Exit criteria. A new user could open the bot, accept the privacy policy, and share their own contact.

### Phase 1, Mock routing

Objective. Prove that country detection and routing worked before a database was added.

What was delivered. Routing by country calling code, using a fixed list of mapped countries.

Risk reduced. The team could see whether the funnel sent people to the right regional path without waiting on stored routing data.

Exit criteria. A shared contact with a mapped calling code reached the matching country path, and an unmapped code did not pretend to be mapped.

### Phase 1, Deployment tests

Objective. Make the first release repeatable and checkable.

What was delivered. Smoke tests and a deploy checklist.

Risk reduced. A broken deploy was less likely to reach users unnoticed.

Exit criteria. The checklist was followed, and the smoke tests passed on the deployed bot.

### Phase 2, Database

Objective. Move routing off the fixed list so country mapping could change without a code edit.

What was delivered. Database-driven routing. The stored record keeps only the Telegram user ID and the detected country code.

Risk reduced. Routing no longer depended on a hardcoded list, and the store still held no phone number.

Exit criteria. A mapped user was routed from the database record, and the stored fields stayed limited to the Telegram user ID and the country code.

### Phase 2, Anti-spoofing and invites

Objective. Stop a user from verifying with someone else's contact, and stop open invite links from circulating.

What was delivered. Rejection of a contact that belongs to another account. The bot creates a 30-minute invite link that requires admin approval. The user taps Request to Join, and an admin approves the join request.

Risk reduced. A forwarded contact could not complete verification for the wrong person, and a leaked invite had a short life and still needed an admin.

Exit criteria. A contact from another account was rejected. The bot created a 30-minute invite link that required admin approval. The user tapped Request to Join, and an admin approved the join request. An unapproved request did not receive a working join path.

### Phase 2, Admin tooling

Objective. Give admins a way to review intake without exporting personal data.

What was delivered. CSV exports, both global and by country, without personal data.

Risk reduced. Admins could inspect volume and country mix without pulling phone numbers or other personal fields.

Exit criteria. An admin could export a global file and a country file, and neither file contained personal data.

### Phase 2, Hardening

Objective. Keep the live bot usable when the connection dropped.

What was delivered. Connection stability work, reconnection, and a final round of smoke tests.

Risk reduced. A dropped session was less likely to leave intake silent until someone noticed.

Exit criteria. The bot reconnected after a drop, and the final smoke tests passed.

## Flow diagram

```
User opens the bot
        |
        v
Accepts the privacy policy
        |
        v
Shares their own contact
        |
        v
Bot detects the country from the calling code
        |
        +-- mapped country ----> bot creates a 30-minute invite link (admin approval required)
        |                              |
        |                              v
        |                     user taps Request to Join
        |                              |
        |                              v
        |                     admin approves
        |
        +-- unmapped country --> fallback form
```

## Design decisions and trade-offs

- Phased rollout with mock routing first. A fixed country list let the team validate consent, contact sharing, and routing before the database existed. The trade-off was a temporary list that later had to be replaced.
- No phone numbers stored. The bot uses the shared contact to detect a country, then keeps only the Telegram user ID and the country code. The trade-off is that the system cannot look a person up by phone number later.
- Time-limited links with admin approval. The bot creates a 30-minute invite link that requires admin approval. The user taps Request to Join, and an admin approves the join request. The trade-off is that a user waits for an admin instead of joining at once.
- A fallback form for unmapped countries. People whose calling code is not on the mapped list still have a path. The trade-off is that those cases leave the automatic route and need a separate review.
- A bot account, not a personal user account. The intake runs as [@MP_verification_bot](https://t.me/MP_verification_bot), so the flow does not depend on one staff member's login. The trade-off is that the bot can only do what Telegram allows a bot to do.
- A free-tier host first. The first production deploy stayed on a free host so the funnel could go live quickly. The trade-off is weaker uptime guarantees, which the hardening work had to account for.

## Risks and how they were handled

| Risk | Mitigation |
| --- | --- |
| Spoofed contacts | Reject a shared contact that belongs to another account. |
| Link sharing | The bot creates a 30-minute invite link that requires admin approval. The user taps Request to Join, and an admin approves the join request. |
| Unmapped countries | Send the user to a fallback form instead of a guessed community. |
| Downtime on the free tier | Add connection checks, reconnection, and smoke tests after deploy. |

## Results

Triage moved to [@MP_verification_bot](https://t.me/MP_verification_bot). The bot routes users to eight regional communities: Nigeria, Kenya, South Africa, Ghana, Indonesia, Brazil, Tanzania, and Uganda. The same intake supports the MiniPay (Opera) ambassador network of 30,000.

## How to reuse this plan

Use this checklist when moving a community intake from one messaging platform to another.

1. Write down what the current intake cannot do: segmentation, moderation, consent, and manual load.
2. Set hard constraints before building: what must never be stored, who must approve a join, and what hosting budget is allowed.
3. Ship a consent and identity step first. Ask for a privacy policy acceptance and a contact the user owns.
4. Validate routing with a fixed country list before adding a database.
5. Store the smallest record that still lets you route and support the user.
6. Reject contacts that do not belong to the account in the chat.
7. Have the bot create a 30-minute invite link that requires admin approval. The user taps Request to Join, and an admin approves the join request.
8. Give unmapped users a fallback path instead of a guessed destination.
9. Export only the fields admins need, and leave personal data out of those files.
10. Run smoke tests and a deploy checklist before calling the intake live.
11. After launch, harden reconnection and repeat the smoke tests.

## About the author

jonechelon designed this migration plan for MiniPay (Opera) community intake. The plan is documented here as a playbook for the same kind of move.

Profile: [https://github.com/jonechelon](https://github.com/jonechelon)  
LinkedIn: https://linkedin.com/in/joncblock

## License

This work is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
