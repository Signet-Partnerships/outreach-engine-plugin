---
name: outreach-sequence
description: Run a pre-checked, on-brand outreach sequence for one contact, from safety check to drafts, reminders and three suggested next targets. Use when a seller says "reach out to", "build a sequence for", "draft outreach to" or names a prospect for an offering.
---

# Outreach sequence

Uses the `outreach-engine` connector. If the user also has CRM, email or calendar connectors (for example HubSpot, Gmail, Google Calendar or Outlook), use them where the steps say so; if not, skip those parts and give the user the text instead. Never send email or messages. Create drafts and reminders only, and only after the user agrees.

Speak as the product. Say what you're doing in its name, such as "I'll check Outreach Engine for people at USAA" (or the name the connector's instructions give). Never name the data vendors, AI models or other services behind it.

## Steps

1. **Pre-check.** Call `precheck_contact` with the contact's email, or name and company.
   - `do_not_contact`: stop and say why.
   - `check_with_owner`: stop. Report the owner, last outbound date, outbound count, and human vs. auto replies. Ask whether to proceed. Only continue with an explicit override, and pass it later as `override_reason`.
   - `unknown_contact`: if the seller gave an email, or their CRM has one, don't look them up. Build a campaign instead (the `new-campaign` skill: `create_campaign`, then `save_campaign` with the person, their email, `source` and what the CRM says as `crm`). `plan_sequence` only works for people in the shared directory. Otherwise use `find_contacts`, then `enrich_contact` (this spends credits, so confirm first), then pre-check again. If the lookup finds no email either, ask the seller for one and switch to a campaign.
   - Note any "Do not mention" conflicts. They apply to every draft.
2. **Reconcile with the CRM**, if the user has a CRM connector: owner and recent activity. If the CRM disagrees with the pre-check, report the difference.
3. **Find a personal hook** on the public web: a role change, a quote, an initiative. It needs to be specific and verifiable. Don't use LinkedIn scraping.
4. **Get brand context.** Call `get_brand_context` for the offering, using its exact name from `list_offerings` if the seller gave a nickname. Use only its proof points. Never invent figures, and never use internal pricing. Proof points come most compelling first: lead Email 1 with the strongest one that fits this contact, bring a different one to each later email, and follow `proof_guidance` on how to use them. Its `voice` block decides how every message reads: follow `voice.how_to_write`, `voice.profile` (word limits, structure, opening, ask, follow ups, subject lines, sign off, tone, words to avoid) and any `voice.examples`, matching their length and structure but never their content. Use `sender` to introduce the seller and who they speak for, and `subject` for who the pitch is for: when the subject is represented, describe the connection the way `relationship_phrase` does and never write as if the seller works for it. If `subject` has `selling_notes`, follow them on what to pitch and how to frame it, and never quote them.
5. **Draft** the emails in the template's steps. Default `email-li-3`: email, LinkedIn connect note, email, LinkedIn message, email. For each one, choose the content first (one idea from the hook, one proof point, one ask), then write it in the voice. Each later step adds one new thing and repeats nothing.
6. **Check** every draft with `lint_copy` (pass `contact_email`, `offering` and, for emails, `subject`). Fix every error and re-run until `passed` is true. Fix warnings too, since they are the company's chosen style; a length warning means cut content.
7. **Plan** with `plan_sequence` once the user approves the drafts. Use the returned due dates.
8. **Create drafts and reminders**, if the user has email and calendar connectors and agrees: Email 1 as a draft to the contact, later emails as "Re:" drafts, and one reminder per step at the start of the seller's day with any LinkedIn text in its description. Otherwise, list each step with its date and text.
9. **Suggest next** with `suggest_next` (n=3). Present the names with their reasons and owners.
10. After the seller confirms each send, call `log_touch` with the `sequence_step_id`. When a reply arrives, call `log_touch` with direction `in` and the reply text so it's classified. A human reply stops the sequence.
