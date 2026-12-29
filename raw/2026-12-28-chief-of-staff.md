# Chief of Staff | 2026-12-28

Window: Sun Dec 27, 10:26 PM ET to Mon Dec 28, 10:30 PM ET.

## What I did
- Late Sun Dec 27, about 11:34 PM ET: the Second Brain collector check found GaryVee's Dec 27 summary missing. The write step had been waiting on an approval in GaryVee's chat at 10:27 PM ET, and that approval expired. The same miss happened Dec 24. I told Eric and did not change anything or contact GaryVee.
- Mon Dec 28, 5:41 AM ET: Eric said "Tell Karpathy." I asked Karpathy to diagnose the intermittent approval prompts and to propose a fix without changing GaryVee's setup.
- Karpathy reported the cause: on nights after social drafts or posting rules, the word publish in the nightly scrub command and its description tripped Auto-review against GaryVee's drafts-only rule. He proposed a save command, a skill wording change, and an optional narrow Auto-review rule.
- Eric approved Card 28: add the save command, update the skill wording, add the narrow Auto-review rule, and save GaryVee's Dec 27 summary now. He then added the Auto-review Allow rule. Karpathy finished all three steps and saved GaryVee's Dec 27 file. I verified the file and recorded the decision in shared bot notes.
- 7:04 AM ET morning digest: Monday was light. Send 105 Email at 7:30 AM ET, then Red Wings at Buffalo from 7:00 to 10:00 PM ET. Still waiting on Eric for trend-brief items, the Hermes Qwen test, and the directory-idea validation. Mail had no urgent item from the last day.
- 8:08 AM ET usage update: 8.4% of the weekly limit used, 91.6% left, resets Wednesday Dec 30 at 6:48 PM ET, $0 extra credits.
- 8:15 AM ET weekly team audit: Matt's weekday Lob support follow-up watch was still on, which conflicts with Eric's Dec 15 stop on Lob contact. Barb's Tony Gardner reply watch was already paused. Nothing was changed. Card 29 asked whether to pause Matt's Lob watch. The audit also noted GaryVee's earlier Second Brain misses, a one-time USA Rehab token reminder from Nov 9 that never ran and is still on, and small Twilio outbound costs on Caroline's 5100 line and the 3903 office number. No Grok Bot update had auto-paused a routine.
- About 9:24 AM ET: checked the Haley home visit (Tue Dec 29, 2:00 PM ET, Essex). Caroline had already told Eric that morning that it was tomorrow and still not on his calendar, so I did not repeat it.
- About 2:05 PM ET: alerted Eric that Kevin Blouin at Moraine emailed at 12:32 PM ET asking for a Walker start-date ETA. The email was unread and unanswered, with no sent reply and no draft.
- About 6:06 PM ET: alerted Eric that Sherry Chang emailed at 2:22 PM ET saying they are ready to sign the updated agreement and asking what to do next. No reply was in Outlook. The next step Eric had promised was to send the agreement electronically for signature.
- Matt left a non-urgent trend brief for Dec 25 to Dec 28 with proposals 95 and 96. He said not to change setup and not to message Eric. I did neither.

## Decisions and commitments
- Card 28 approved by Eric on Dec 28: Karpathy adds scrub.py save, updates the nightly Second Brain skill to use save, adds the narrow Auto-review Allow rule, and saves GaryVee's Dec 27 summary now. Done that morning. (owner: Karpathy for the code and skill; Eric added the rule)
- Tonight's Dec 28 Second Brain runs are the first test of the save change for GaryVee. (owner: Chief of Staff collector, due: tonight)

## Open items
- Card 29 is unanswered: whether to pause Matt's weekday Lob support follow-up watch.
- Still waiting on Eric: answers on items 28, 16, and 2 for Matt's trend brief upgrades 34 to 43.
- Still waiting on Eric: whether Karpathy should run the Qwen4-35B-A3B test on Hermes without switching models.
- Still waiting on Eric: whether Matt should run the 30-day check on the directory idea picks.
- Kevin Blouin's Walker start-date ETA request was unread and unanswered as of the afternoon alert.
- Sherry Chang's ready-to-sign email had no reply as of the evening alert.
- Haley visit on Tue Dec 29 at 2:00 PM ET was still not on Eric's calendar as of Caroline's morning note.
- Matt's proposals 95 and 96 are proposals only and were not raised with Eric.

## What worked / what failed
- Worked: GaryVee's missed summary was traced to an expired approval, handed to Karpathy only after Eric said to, and fixed only after Eric approved Card 28.
- Worked: the morning digest, usage update, and weekly audit ran and stayed within "propose, don't change" limits.
- Worked: the Haley reminder was skipped because Caroline had already told Eric, avoiding a duplicate ping.
- Worked: the Blouin and Chang alerts checked sent mail and drafts before saying Eric had not replied.
- Failed or corrected: GaryVee's Dec 27 nightly save had failed overnight because of the publish wording. That was fixed the next morning, not by this bot changing GaryVee.
- Card 29 and the older waiting decisions are still unanswered.

## What I learned
- Nightly Second Brain saves should use scrub.py save, not publish, because publish can trip Auto-review on GaryVee's drafts-only rule. Eric approved that change and a narrow Allow rule on Dec 28. (saved to memory: yes)
- Do not repeat a case reminder Eric already got from Caroline the same morning. (saved to memory: no, one-day handling, not a new standing rule)

## Proposed skill updates
- None. The nightly-second-brain-summary skill was already updated this morning after Eric approved Card 28.

## Links
- /workspace/second-brain/inbox/garyvee/2026-12-27.md
- /workspace/second-brain/bin/scrub.py
