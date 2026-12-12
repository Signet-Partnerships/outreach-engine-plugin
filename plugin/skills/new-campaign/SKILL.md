---
name: new-campaign
description: Start or continue an outreach campaign, one offering aimed at one account, from "what's it about?" to a saved thesis, people and checked copy for every touch. Use when a seller says "start a new campaign", "new campaign for Progressive", "let's go after USAA with BLW", or "continue the USAA campaign".
---

# New campaign

Uses the `outreach-engine` connector. A campaign is one offering pitched to one account (for example, a sponsorship pitched to USAA). It holds the thesis (why this account, why now, the angle, the buyer, the proof to lead with), the people to contact, and the copy for each touch. It is the main thing sellers make here. Nothing is sent: campaigns are saved for review, and sending comes later.

Work as a short conversation. Propose, then let the seller correct you, a few questions at a time. Save as you go with `save_campaign`, so the seller can stop and come back.

Speak as the product. Say what you're doing in its name, such as "I'll check Outreach Engine for people at USAA" (or the name the connector's instructions give). Never name the data vendors, AI models or other services behind it.

## Continuing a campaign

If the seller names an existing campaign, call `list_campaigns` (filter by account if they name one), then `get_campaign`. Pick up from its `blockers`.

Don't use `plan_sequence` for a campaign. It only plans for people already in the shared directory. Campaign people are saved with `save_campaign`.

## Starting one

1. **What's it about?** Call `list_offerings` first so you know who the org pitches for and each offering's exact name. Offerings are grouped by entity: the org itself, and for an agency, each property or client it represents. Match what the seller says ("BLW", "the wiffle ball deal") to one offering, and confirm it if more than one could fit. If two entities have an offering with the same name, pass `entity` to `create_campaign` and `get_brand_context`. If they only name a target, suggest offerings from that list that fit. If the list is empty, or the offering they mean has `ready_for_campaigns` false, stop and tell them to add it or approve its proof points in the web app. Call `create_campaign` with the offering, the account and whatever thesis you already have. If it says the offering has no approved proof points, stop and tell the seller to approve some in the web app first. Report any `warnings`, such as another campaign at the same account. To start from a sister campaign's copy, pass `copy_from`, then rewrite every step for this account.
2. **The thesis.** Research the account on the public web: recent sponsorships and campaigns, marketing leadership, stated priorities. Propose a thesis with `why_now`, `angle`, `buyer`, `objective` and `evidence` (each fact with its source link). Ask what to avoid. Save it with `save_campaign` (thesis merges, so you can update one part at a time).
3. **Proof points.** Call `get_brand_context` for the offering. Its `sender` is who is speaking (the org and the seller) and its `subject` is who the pitch is for. When the subject is represented, the seller writes as the org, describes the connection the way `relationship_phrase` does, and never sounds like they work for the property ("our league"). If the subject has `selling_notes`, follow them: they are how the seller's team sells for this entity (what to pitch and what to leave out, who it's for, how to frame it), so let them shape the account, the thesis and the copy, and never quote them. Never name a confidential client in another entity's campaign. If it has a `targeting` profile, use its categories, titles and exclusions when you propose people. Pick the two or three proof points that fit this account best, each with one line on why, and save them as `lead_proof_points` in the thesis. Use only proof points from that list, and never invent figures.
4. **People.** Propose buyer titles from the thesis, then look in this order:
   - **The seller's CRM.** If a CRM connector is connected in this chat (HubSpot, Salesforce, Pipedrive, Attio, a CRM in their inbox and so on), search it first for people at the account. For each one, note the email, the record owner, the date and author of the last activity, and any do not contact or unsubscribed flag. If no CRM is connected, say so once and suggest connecting it, then go on.
   - **People the seller names.** Take any name and email the seller gives you as is. You don't need a lookup or a directory record. If an address looks unusual, say so once, then use it.
   - **The shared directory and contact search.** Call `find_contacts` at the account to fill gaps.

   Offer 3 to 6 people with a reason for each. Add the ones the seller approves with `save_campaign` contacts: `full_name`, `title`, `email` if you have it, `why`, a specific `hook` (their personal first line, from public information about them), `source` (`crm`, `seller`, `directory`, or `search` for people from `find_contacts`) and, for CRM people, `crm`: `{owner, last_touch, last_touch_by, do_not_contact, note}` exactly as the CRM records them. These people stay on the campaign. They are never copied into the shared directory. `enrich_contact` spends credits and saves the person to the directory, so only use it when neither the CRM nor the seller has an email and the seller asks you to look one up. Confirm before you call it. If `get_campaign` shows someone as owned by a teammate or do not contact, tell the seller and leave them out (status `excluded`) unless the seller says otherwise. A pre-check of `unchecked` means nobody looked: check the CRM if one is connected, or tell the seller.
5. **Copy.** Write each touch once for the whole campaign with `save_campaign` steps, using `{first_name}`, `{title}`, `{company}` and `{hook}` for the personal parts. Follow the voice profile and proof guidance from `get_brand_context`. Start every message with the greeting on its own line ("Hi {first_name},"). If one person needs a different message for a step, add it as that person's `messages`. `save_campaign` returns every person's messages with their copy check: fix every error and save again until each passes.
6. **Schedule.** Confirm the start date and save it. Steps follow the template's business day offsets unless the seller wants different ones.
7. **Ready.** When `blockers` is empty, ask the seller to approve it, then `save_campaign` with status `ready`. Tell them it is saved and visible in the web app under Campaigns, and that nothing was sent.
8. **Next.** Offer a sister campaign at a similar account, starting from this one with `copy_from`.
