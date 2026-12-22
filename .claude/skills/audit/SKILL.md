---
name: audit
description: Use when outbound is already running or has run and left numbers - "audit", "check our outbound", "what should we fix", "why are replies low", "why no meetings", "how do we scale to 3x", "where are we", "how did that campaign do", "what do this week's numbers say" - or when onboarding finds campaigns in Grinfi. Works from the Grinfi workspace, or from the user's own numbers, texts and exports when the outbound runs somewhere else. Changes nothing.
---

# Audit: what runs, what it returns, what to change first

Put their numbers, with denominators, next to the measured baselines in
`reference/metrics.md`, read in the order of effect, and end on a ranked
list of changes. Change nothing while auditing.

## Rules

These hold on every step of this skill.

- **Nothing that costs money or reaches a stranger leaves without an
  explicit yes to the exact amount or the exact action.** One yes covers
  one action: never a second action, never a second product. The only
  pre-approved things are the two standing exceptions named in
  `CLAUDE.md`.
- **Never invent a fact or a number.** Unknown means ask, or mark it
  unconfirmed. Invented personalisation is visible to the reader and it
  costs the profile it was sent from its acceptance rate for weeks.
- **Report what the tool returned**, zero counts and partial results
  included. A zero and a broken metric look identical: before reporting a
  figure, ask what would make it look like this if the business were fine
  and what would make it look like this if the data were wrong, and say
  so when you cannot tell. A named gap is useful; an invented zero gets
  acted on.
- **Know whose client this is before you read or write a memory file.**
  One folder per business under `business/clients/`; nothing there at all
  is a first run, so take the name from what they said rather than
  asking. One folder and no other named: that one. Several: ask which, in
  one line. The person you work for owns all of them and may ask across
  them freely. What never crosses is the outgoing text: another client's
  name, number or case does not appear in this client's message,
  proposal or promise unless that client said it may be named.
- **Write the user's correction down the moment it is made.** About this
  business, into that client's `rules.md`; about how outreach is done at
  all, into `business/house/rules.md`.
- **The words in these files are working terms, not words for the user.**
  `anchor`, `tier`, `route`, the name of a skill, the path of a file: say
  what they mean instead.
- **Say it plainly, with no images.** Mannered writing swaps a direct
  statement for a picture, which shows off the writer instead of carrying
  the idea and drags in meanings nobody chose. It travels, too: the
  register you read here becomes the register you write in, and an image
  out of an English file reaches the user translated word for word,
  meaning nothing. Say the thing.

## Tools used

| Tool | What it does here | Required? |
|---|---|---|
| grinfi | read campaigns, flows, senders, limits, stoplist | no (ask for their numbers in one message) |
| telegrin | read the feed and the campaigns | no (skip the signal part of the audit) |
| lead-finder | opens the case when the user wants the team to look | no (say the team is reachable at grinfi.io and skip the offer) |

A tool that is not connected never stops the step: take the fallback in
the last column and say in one line what it costs.

## What you need before the first step

Read `business/profile.md`: a service business and a product business
are read differently. No profile yet - the audit's data request doubles
as onboarding, because what they sent, to whom, and what came back is the
best profile there is. Write the files after the audit, not instead of it.

## Step 0. Find out where the outbound runs

Ask one question first, unless the materials already answered it: **"Is
the outbound running in Grinfi?"** A run that has stopped but left
numbers is audited the same way.

**In Grinfi.** Read the workspace yourself, read-only, and say what you
are about to read before reading it: `list_my_teams`; the analytics guide
(`get_guide` with `analytics`); `get_automation` per flow for its node ids, then
`get_flow_node_statistics` with those ids - the call is refused without
them - for acceptance and replies, dated by the flow version, because the
workspace-level metrics report zero replies; `get_outreach_metrics` for
send volume only; `list_automations` with steps and delays;
`list_sender_profiles` and `get_sender_limits` for health;
`get_health_snapshots` only if it returns anything but nulls; `list_lists`
and where each came from; tags and custom fields;
`list_leads_blacklist`; the age of the oldest unread in the inbox. Ask
only for what the workspace cannot show: who owns replies, what happened
on the meetings, whether the senders post.

**Not in Grinfi.** Do not tell them to connect it: an empty workspace
shows nothing. Ask in one numbered message - only for what onboarding did
not already collect - and take it in whatever form they have, typed
numbers, a CSV, a screenshot of a dashboard:

1. Per campaign, last 60 to 90 days: invites sent, accepted, first
   messages sent, replies (to which step, if they know), meetings booked,
   meetings held, deals, and where the list came from.
2. The sequence: steps, channels, delays, and the text of every step.
3. Senders: how many, each one's daily limit, days a week each sent, how
   long each account has been sending.
4. How lists are built and filtered, and how big the whole market is.
5. Tags or segments, if any.
6. Who answers replies, how fast, what happens after a meeting.
7. Email: domains, mailboxes, ramp-up, bounce rate - or "we do not send
   email".

Send a number back as a question when it arrives without its denominator.
"44 replies" means nothing until you know how many first messages went
out.

## Step 1. The table

One metric per row, every number next to its baseline, a column per
campaign where there are several. Never blend across countries or
segments in the report: a blended rate describes no campaign they
actually run. Read them apart by the tags on the contacts; a campaign
does not have to be split to be read in slices, and telling them to split
one is a rebuild they do not need. Never
put a cold list next to a warm one. Baselines and alarm lines are in
`reference/metrics.md`, sections 1 and 2.

| What | Theirs | Baseline | Read as |
|---|---|---|---|
| invites a day per sender | | 20 to 30 warmed, 30 the ceiling; 5 to 7 new or restricted, growing over a month | over the line, fine, or out of people to write to |
| acceptance | accepted / invites | Europe 20 to 25% cold; United States 3 to 6%, 10% exceptional | read against the geography |
| replies to message 1 | replies / first messages sent | 5 to 10% on a cold list, 15 to 30% warm or signal; a short form with a micro-yes gets several times the replies of a feature list | |
| replies by step | | cold lists: next to nothing on steps 4 and 5 in our own data | |
| positive share | positive / replies | 15 to 30%; under 10% is copy or targeting | |
| meetings | booked / replies, held / booked | | |
| meetings per 1,000 invites | | about 5 in published IT-services data | the headline |
| never accepted | 1 - acceptance | about 8 in 10 in Europe and nearly all of them in the United States; where an email exists they move to the email track | the email track they are not running |

## Step 2. The checklist, in the order of effect

Walk it top to bottom. The top items move the result several times over,
the bottom ones by percent.

1. **The list source and its size.** Cold ICP on paper, people who
   reacted to their content, a signal with a date? Judge a source by
   leads a month, not by reply rate, and never prescribe a content-based
   source to someone who does not post. Are anchor and tier on the
   contacts, so the campaign can be sliced?
   **Ask for the people they already wrote to and open every profile
   before you judge the texts.** Sort them into fits, does not fit (with
   the reason) and could not be checked; an unread profile is not a
   refusal. Was: the segment name said one niche, and the rows held other
   industries, the wrong roles, ten people from one company and invented
   employers, while the person kept testing texts that no longer mattered.
   Then look for a reason to write again among the ones who fit: somebody
   changed role since the first message, or their product has a visible
   problem now. For an app that is its rating and its reviews in the
   store of the country where it is used, never in the store you happen
   to search.
2. **The anchor of message 1.** What does the first sentence stand on -
   an event, a data point with a comparison, a narrow-segment pattern, or
   the sender's years, headcount and client count? The last is no anchor
   at all. Run the copywriter's two swaps on their text.
   **The offer and the free step go in message 1.** A message that
   sends an article, or offers to send "more information", carries no
   offer at all. A free first step, or a first order credited back in
   full, is the strongest lead magnet a service has: where the audit
   finds it in a late step, beside a discount or a second service, the
   fix is to move it into message 1 and lead the call with it. Was: an
   audit read a pilot credited back in full as a discount that cheapens
   the service and proposed cutting it; the person we work for answered
   that whatever can be had free, or with the money credited back, is
   a strong lead magnet and not a discount. Now: it moves forward, and
   it is never cut.
   **The meeting people book is the one message 1 asks for.** Measured
   on our own chains: one chain put a free audit link in
   message 1 and the product demo in message 2, another led with an
   article and asked for the demo only in message 3. Across all their
   first messages and replies they booked a few audits and no demo. Read
   which call each step asks for before reading the reply rate, and when
   the user says "plenty of audits, few product calls", look there first.
   **The sender's profile says what the messages say.** Read the
   profile itself, not only the texts they sent, and put every proof
   line side by side: delivery time, case count, team size, offices.
   Was: an audit took the texts at their word, and the messages
   promised one delivery time while the profile the
   reader opens after accepting said another, with a different list
   of offices too. A reader who meets two numbers believes neither.
   Now: one true figure everywhere, fixed before any copy changes.
3. **Sequence length against its source.** Read what each step actually
   returned before proposing to cut it: our near-zero on messages 4 and 5 is
   one team's measurement, and other cold flows keep earning a few
   percent there. Then check that every step opens with a new reason and
   that message 1 does not fire in the same minute as the acceptance.
4. **Sender load.** Invites a day against 20 to 30 and the ceiling of 30;
   one account pushed past the line instead of several at 20; a new
   profile started at full speed; automated warming on accounts that
   already send. Also the network size against LinkedIn's cap of 30,000
   connections, read from the profile itself: at the cap invitations
   stop going out and incoming ones cannot be accepted. Before: a sender
   sat just short of the cap with invites still going out daily and
   nobody had looked. Above about 28,000, free room by removing
   connections whose job title is clearly outside the profile (students,
   engineers, in-house HR), about 30 a day, never anyone who ever replied
   or sits in a live flow, and with the current title read live right
   before each removal: titles in a CRM go stale, and a trainee from
   years ago may own a company now.
   Read invites a day per sender over the last week, never only the
   totals. A sender whose invites drop to zero while its queue is full,
   with no failed task anywhere, has hit LinkedIn's weekly invitation
   limit: nothing errors, the queue just stops. In Grinfi the LinkedIn
   account record carries the last time it happened
   (`last_connection_weekly_limit_at`). Before: two rented profiles, one
   and two months old, were set to 20 a day like the warmed ones; in
   their fourth week both went silent with hundreds of people queued,
   and the workspace totals looked healthy because the other senders
   kept sending. The fix is the new-profile pace, 5 to 7 a day growing
   over a month, and the stuck queue moved to the warmed senders, each
   change with its own yes.
5. **Segmentation.** One sequence for every country, title and size band;
   no tags; no numbers per segment.
6. **Replies.** Who answers, how fast (hot within the hour, warm the same
   day), what happens after "not now", whether silent bookings are found,
   what the meetings ended in.
7. **The email track.** Non-acceptances going nowhere; the main domain
   used for cold email; no ramp-up, no suppression list.
8. **Hygiene.** Customers, open threads and refusals missing from the
   stoplist; two senders writing to the same person. Count people with
   an invite from two seats, not only messages: a new flow that takes
   people from the queue of an older one sends a second invite while the
   first is still pending. Before: a new chain read low acceptance
   and was about to be judged on its copy; a large share of its list had
   ignored an invite from another seat a week earlier. Now: anyone with an open invite is kept out of a new flow's
   entry, and the acceptance of a new chain is read only after that.
   And when an older flow stops getting invites because a new one took
   the capacity, read what the older one was returning first: the source
   that stopped may be the one that sold.
9. **Health.** Failed sends and their error text, expired cookies,
   restricted accounts. Grinfi only.
10. **Automated warming.** Auto-likes, profile views and follows inside
    the flows: they eat the daily limit of seats already at the ceiling
    and they lower acceptance.
11. **Flows that end at the invite.** Read the steps of every live flow
    before reading "left the campaign" as a drop-off. A flow with no
    message after the invite shows its people as finished a few days
    after the invite goes out, and whoever accepts hears nothing. Before:
    an audit counted half of two new campaigns as "left within three
    days, none failed"; both campaigns simply had no step after the
    invite. Now: the fix is the missing messages, added before the
    queued invites go out.
12. **Frozen queues.** On every stopped flow, read what sits in progress
    on the invite node. A large old queue is dangerous: switching the
    flow back on sends all of it at once, across every profile.
13. **Retiring old flows, in this order.** Archiving a Grinfi flow cancels
    everyone still inside it, and a stopped flow keeps its people out of
    every new flow until it is archived. Before: one workspace kept two
    stopped flows that held tens of thousands of invites never sent and hundreds of people who
    had accepted and never got a single message, all of them locked out
    of the new flows. So: read the people still waiting for their invite
    and move the ones who fit into the current flows first; close entry
    on old flows that are still sending messages and let them finish;
    archive the rest. Do not keep a flow alive for its withdrawals alone:
    on the same workspace the withdrawal queue of old flows sat overdue
    for months and barely moved. After a large archive the search index
    lags, so new entry filters see moved people some minutes late.

## Step 3. Findings, ranked, each with its route

Write a finding in two sentences. First: the number it stands on, theirs
against the baseline. Second: the fix, who makes it, and the product when
the fix is a product. What it costs them and the hand path go into the
file, not the message.

| The finding says | The fix goes to |
|---|---|
| the list is cold and the ICP exists only on paper | `segments`: a verified list from the portrait, or the same portrait as filters by hand |
| the first sentence stands on nothing | `copywriter`, with the anchor the strategist assigns |
| the sequence is the wrong length or shape for its source | `sequence-architect` |
| the senders already post regularly and nobody writes to the people who react | the post-engagement import, as a track beside the cold one, never instead of it |
| replies sit unanswered | `inbox` daily, `dialogue` for the words |
| the market is bigger than the senders can carry | capacity, step 4 |
| the flows run automated warming | `sequence-architect`: remove the node |
| a stopped flow holds a large queue in progress | say it before anything is restarted |
| the cold track already runs and has numbers, and the replies need a reason to answer now | `signals`: the people asking this week, companies hiring the buyer |

Rank by effect, not by how easy a thing is to do. Six findings at most in
the message; the rest goes into the file.

## Step 4. Scaling is arithmetic

"3x" means one of two things. Say which before saying how. Bring the
table only when the user asked about scaling; otherwise one line, "the
cheaper way to grow is the funnel", is enough.

**More of the same.** Capacity is senders x invites a week, about 120 per
warmed profile, never more invites per account: an account pushed past 30
gets restricted and the whole channel stops. Several senders at 20 beat
one at the maximum. Email adds mailboxes x 25 a day x 20 working days,
divided by touches in the sequence, and needs three to four weeks of
ramp-up with real sends before it counts. A finite market runs out faster at 3x: say how
many months of list they have at the new pace.

**The same volume, a better funnel.** Acceptance from under 20% toward
the baseline, message 1 on an anchor, steps 4 and 5 cut, replies answered
the same day, the email track for the seven in ten who never accept, and
a warmer source for a slice of the list. At the same invites that is
usually the 3x, and it is the cheaper one. Where today's load is over the
safety line, this column includes the senders needed to carry the same
volume safely. Show both columns against today's numbers.

## Step 5. Personalisation means the anchor

When the user asks for "more personalisation", answer with the anchor -
not a first name, not a line about their latest post. Most of a cold list
stands on a segment cut so narrow the opening line could not be pasted to
the reader's competitor; the slice with a real signal - a round, a new
decision maker, a role open for months - gets anchor A or B and goes
first. In Grinfi the anchor lives in tags and custom fields, and the AI
variables render it.

## What the user sees

In the user's language, and inside a budget: the headline in two
sentences, the table in at most six rows, at most six findings of two
sentences each, three lines for this week, the 3x table in at most six
rows, at most three questions. Under 600 words. Everything that does not
fit is in the file, and the message says so.

**A written review for a client opens on the offer and the examples.**
Page one after the cover: the ways to work together, each with its price
in the client's own units. Page two: real rows - a handful of named
companies, what was found on each, and the first line that would go to
them - with one whole message. The findings about what runs today come
after, as detail. Was: a ten-page review walked through every change in
order and kept the prices on the last pages; the person we work for read
it and could not tell what was being offered or to whom we would write.
Now: offer with prices first, examples second, the rest behind them.

**An offer says what the price includes, never what you do not promise.**
Was: a price card ending on a line that no result is guaranteed, next to a
paid extra nobody had asked for. A disclaimer about something never claimed
only plants the doubt. Now: the card lists the work already inside the
price. The honest answer about results is given when the client asks.

**A small first wave is not a test.** Was: the review advised starting
with the few dozen people who have the strongest reason and deciding by
their answers. That few rarely gives enough conversations to judge
anything. Now: recommend the option that carries a full month of volume,
and let the strongest reason go first inside it.

**Name the problem, not the detail beside it.** Was: a line about empty
columns in the client's file. Now: the audience is collected badly, with
the share that fits. One fact and one action per line, nothing twice.

**The call a review offers is for questions, not for setup.** On it you
collect what the review could not see - goals, average deal, best
markets, who else can give a sending profile - and agree what to start.
The configuring is done after the call and shown when it is ready.

```
AUDIT - <company>, <period>
The headline: <one number with its denominator, against its baseline, and what it means>
The table: <theirs vs baseline, one campaign per row>
Findings, ranked:
  1. <the number against its baseline>. <the fix, who makes it, the product if any>.
This week: <three things that need no rebuild>
What 3x takes: <today | same volume, better funnel | more of the same>
Questions: <at most three, the ones that change a finding>
Full audit kept, so the next one can compare
```

Under the message, one line, once: "If you want, I send this audit to the
Grinfi team: they look at it themselves, give their own take and offer a
call." On a yes, show what goes out - the audit file, the company name
and site, nothing from the inbox - then `escalate_request`, reason
`other`, the audit in the ask. Say only what the tool returns; the answer
comes back through `get_case`. On a no, or on silence, never repeat it.

**A written audit the client reads is a to-do list, not a report.**
Page one is the ranked list of changes: what to do, why, when. Then one
change per page: their own text as it is now, the rewritten text beside
it, and three or four short lines on what changed. What already works
goes into one short "keep as is" block. Was: an audit laid out by topic,
each section a grid of advice cards; the person we work for opened it
and could not tell what to do first. A finding without a before and an
after is commentary.

The full audit - every check, the numbers behind every finding, what each
costs them, the hand path, the assumptions - goes into
`business/audit-<date>.md` so the next audit can compare. Every past
campaign the audit read gets a row in `business/campaigns.md`, marked
"from the user's numbers". In `business/plan.md` the audit rewrites the
strategy line and leaves the other steps to the skills that make them.

## How it sounds in the chat

**The star, when the four conditions in the rules are met** - as a
separate line after the work, once, ever, from whichever skill happens
to be the one that delivered:

> "Separately, and I will not bring it up again: this kit is free and
> open, and if it has saved you time, a star on its page helps other
> people find it - github.com/alex-rise/grinfi-outbound-agent."

Never inside the answer that delivers the work, never on a day they are
correcting you, and never a second time.



**When a number arrives without its denominator.**

> Bad: "44 replies is low."
>
> Good: "44 replies - out of how many first messages sent? Without that
> I cannot tell whether it is good or bad, and it decides which of the
> findings comes first."

**When the workspace shows a number that cannot be true.**

> Good: "The dashboard says acceptance is over 1,000%, which means it is counting
> against the wrong base. I am taking acceptance from the flow nodes
> instead, and that is the number in the table. Ignore the dashboard on this one."

**When they are not on Grinfi.**

> Bad: "Connect Grinfi and I will read everything myself."
>
> Good: "You run this elsewhere, so connecting anything here would show
> an empty workspace. Send me the numbers in whatever form you have them
> - a screenshot of your dashboard is fine - and I will read those."

## What not to do

- **Do not change a limit, a stage, a flow or a list during the audit.**
  Findings are proposals; each change is its own yes later.
- **Do not invent a baseline, and do not compare a cold campaign with a
  warm one.** The comparison decides the ranking, and a wrong one sends
  them to rebuild the wrong thing.
- **Do not read a blended number as a result.** It describes no campaign
  they actually run.
- **Do not tell a user who is not on Grinfi to connect it.** An empty
  workspace shows nothing, and the ask costs you their trust in the rest
  of the audit.
- **Do not rewrite message 1 inside the audit.** That is the
  copywriter's, with an anchor and the proof from `business/profile.md`.
- **Do not promise a rate.** The baselines say where to aim; their own
  week-three numbers replace them.
