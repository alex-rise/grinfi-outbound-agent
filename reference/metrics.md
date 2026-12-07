# Outbound metrics: what to count and what the numbers mean

A reference, not a mode. Any skill reads it when a number is involved.
Covers LinkedIn and email.

## 0. Before any number means anything

**Fix the denominator.** Published benchmarks differ up to eight times between sources for
the same metric, almost always because they count different things.

| Term | Definition |
|---|---|
| Reply | a human reply from the addressee; auto-responders, "I no longer work here" and out-of-office do not count |
| Reply rate denominator | messages actually sent, not contacts, not accepted |
| Positive reply | a reply that moves the conversation forward, including a pseudo-refusal that hands you a route; "don't contact me" is not one |
| Acceptance rate | accepted invites divided by invites actually sent |
| Meeting | a call that was booked and took place |

A campaign report that does not state its denominators is not comparable
to anything, including your own previous campaign.

**Your own baseline beats any published benchmark.** Outbound numbers vary
by geography, industry, seniority and offer far more than by copy
quality. In the same published dataset IT services see about 10% replies
on LinkedIn, outsourcing about 4%, the US and UK around 6%. That is a
2.5x spread caused by nothing but who is being written to. Segment your reporting
by geography and industry from day one; a blended rate across four regions
describes no campaign you are actually running.

## 1. Our measured LinkedIn baseline

Our own flows, about six months, one product, one team. Acceptance denominator: invites with a closed task
(actually sent). Reply denominator: first messages actually sent.

| Audience source | Anchor in practice | Acceptance | Replies to message 1 |
|---|---|---|---|
| Reacted to a post on our topic, ours or somebody else's | warm intent | the highest, several times the cold list | about twice the cold list |
| Wrote a post on our topic | A, signal | about twice the cold list | the highest, several times the cold list |
| Cold list matching the ICP | C, segment | in line with the market | the cold baseline |

Reply decay by step, the same three flows:

| Flow | msg 1 | msg 2 | msg 3 | msg 4 | msg 5 |
|---|---|---|---|---|---|
| Post authors | the highest | falls sharply | keeps falling | still returns some | almost nothing |
| Post engagement | high | falls by about half | holds | still returns some | still returns some |
| Cold list | low | a little lower | lower | nothing | nothing |

What it says, and what it does not: the audience source moves the reply
rate several times over
with the same product, team and copy skeleton; acceptance follows the
same order and blows past the "25 to 30% typical" reference on warm
sources; the step that dies is message 4 and 5 on cold lists, while on
warm lists the tail still returns replies. Sequence length should not be
the same for both.

What it does not say: that a warm source is the better plan. It answers
better per person and holds far fewer people. Cold volume against a
portrait is what carries a sender pool for months; a warm track is a
supplement where an audience already exists. Judge a source by leads a
month, never by reply rate alone.

Form of message 1, three other flows of the same team and the same
senders, not part of the flows above. The rows differ by
form; the last row differs by list as well:

| Form | Replies |
|---|---|
| 250-340 characters, thanks for connecting, one line why you, one concrete asset, "want the link?" | the most, several times the feature list |
| Article with link sent straight away, no question | in between |
| Product as a list of features, 700-890 characters | the fewest |

**Measured again in October 2026** on the same team: eight flows, the same
senders, two to three weeks. Each reply was read; "interested" means asked
to see something, asked a price or a call, or said yes. "Per 100" counts
per 100 first messages.

| Finding | Was | Now | Numbers |
|---|---|---|---|
| Followers of a competitor's or a tool's company page | not a separate source | a warm source: it accepts and replies like post engagement, and the lists run to thousands | acceptance close to post engagement; the same message 1 got several times the replies from tool followers against a cold list by industry |
| People already in the sender's network who never answered | treated as warmer than a cold invite | they reply at about half the rate of freshly invited people | about half, the same in each of three flows |
| A yes/no offer of a concrete free result against a pitch with a calendar link | judged by reply rate | judged by meetings as well: the yes/no form gets several times the interest but books later | several times the interested per 100; at two weeks the calendar link had booked more meetings, some of them straight from the link without a reply |
| The answer to a "yes" | the result plus one more qualifying question | the result plus one ask, the call or the trial | almost half the answers to a "yes" ended on another question, and each such question added another exchange before any booking |
| The goodbye step on a cold list | expected to return a few late yeses | returns closures: useful to clean the list, not a source of meetings | dozens of replies on the fourth message of two flows, none interested |

**How to pull these numbers in Grinfi:** `get_automation` for the node
ids, then `get_flow_node_statistics` for the flow: acceptance = accepted
divided by closed on the connection-request node; replies per message
node from `replied` divided by `closed`. That is the same data the web UI
shows. `get_outreach_metrics` gives the workspace-level view by period;
`get_unread_conversations` is unread only and says nothing about totals.

### Which Grinfi tool answers which question

- **Acceptance and replies per campaign: `get_flow_node_statistics` only.**
  It counts what each node actually did. It takes no period: the numbers
  are the lifetime of the current flow version, so date the flow version
  and say which window it stands for.
- **A paused "replied" task is not a reply to this campaign.** When a
  flow reaches someone whose last message in an existing thread is
  theirs, it stops before sending and leaves a manual task marked
  "replied", although this campaign never wrote to them. On one of our
  own campaigns, three days old, most of its such tasks sat on the first
  message, which had never gone out: old threads, not replies. Was: the
  paused tasks counted as the campaign's replies. Now: replies come from
  `replied` on the message nodes, or from inbound messages dated after
  this campaign's first message to that person; the paused tasks are a
  list of old threads somebody still owes an answer.
- **Send volume: `get_outreach_metrics` or `send_volume_report`.** Nothing
  else. `get_outreach_metrics` reports zero replies for any flow that has
  no reply-trigger node wired into it, and acceptance above 100% on a
  window shorter than the campaign, because accepts lag sends. Neither is
  a reason to discard the tool on a workspace where the node exists and
  the window covers the campaign.
- **Seat health: `get_sender_limits`**, which returns live rows.
  `get_health_snapshots` may answer with nulls for every field; when it
  does, it is not wired on that instance.
- **Windows differ by tool.** `get_outreach_metrics` takes timestamps;
  `send_volume_report` takes fixed buckets; `get_dashboard` takes dates
  but ignores them for the conversion funnel; `get_flow_node_statistics`
  and `list_linkedin_messages` take no period at all. Numbers from two of
  these are not comparable unless you say what each one covers.

## 2. Core LinkedIn metrics

| Metric | Formula | Reference (verify against your own data) | Investigate below |
|---|---|---|---|
| Acceptance | accepted / invites sent | 20-25% on a cold list in Europe, 3-6% in the United States, far higher on warm sources | the floor of its own market |
| Reply rate | replies / first messages sent | 5-10% cold, 15-30% warm or signal | 3% |
| Positive share | positive replies / all replies | 15-30% | 10% |
| Meetings per 1,000 invites | meetings / invites x 1,000 | about 5 in published IT-services data | - |

Acceptance is a gate metric, not the goal metric. In published data around 80% of people
who accept never reply to anything; that is the channel, not the copy.
Reply rates on invites fall year over year across large samples; a flat
rate against a falling market is an improvement.

Volume per account is a practice, not a guess. A warmed profile sends 20 to
30 invites a day, six days a week - about 120 a week, 450 to 500 a month;
30 a day is the ceiling. A new or freshly restricted profile starts at 5 to
7 a day with random pauses and grows over a month. Several senders at 20
beat one pushed past 30: an account over the line gets restricted and the
whole channel stops. Read the live limits before planning.

### By geography

Acceptance and replies move with the market more than with the copy, so
read every number against its geography and never blend regions in one
campaign. Europe: 20% acceptance is normal, 25% with a precise audience
and a good connection note. The United States: 3 to 6% acceptance is a
normal result and 10% is exceptional. Other regions
run their own way - some Central Asian and Middle Eastern markets answer
far more often than Europe. Plan replies from what the first weeks of
your own campaign measure, never from another market's number. Test each geography and niche separately before comparing them.

## 3. Core email metrics

| Metric | Formula | Reference | Investigate |
|---|---|---|---|
| Bounce rate | bounced / sent | under 2% | above 2%: stop and re-validate the list |
| Reply rate | human replies / sent | 0.5-8% by anchor and market | see the stop rule |
| Positive share | positive / all replies | 15-30% | under 10% |
| Meetings from sent | meetings / emails sent | 0.3-0.5% | double-digit promises are a sales pitch |
| Spam complaints | complaints / delivered | under 0.1% | above 0.3% is an emergency |

Open rate is no longer a metric: mail privacy features load the tracking
pixel whether or not the person opened anything, and the pixel plus the
redirect domain cost deliverability. Turn open tracking off. What
replaces it: bounce rate, first-touch reply rate, and a seed test with
your own mailboxes in the list.

Email expectations by anchor, observed in an email-led IT-services
context: anchor A 4 to 8% replies, readable from 150 contacts; anchor B
2 to 3%, from 300; anchor C 1 to 1.5%, from 1,000. Do not plan a LinkedIn
campaign from this table: LinkedIn numbers run several times higher
(section 1).

## 4. Narrow campaigns convert better than wide ones

Up to 50 contacts, about 5.8% replies; 500 or more, about 2.1%. Observed
across several independent reports, not by us.

**Read the cause correctly, because it is easy to get backwards.** What
carries that difference is how narrow the audience is, not how few people
are in it. A campaign of 50 converts because one opening line fits all
fifty; the same line across 2,000 people fits a tenth of them. Cutting
one audience with one offer into five chunks of 480 changes nothing
about the line and buys nothing: the targeting is identical and you have
bought yourself five queues to run.

So: split when the offer or the anchor differs, because then the line
differs too. Otherwise narrow the portrait, or keep one campaign and read
it in slices by tag. And never quote a contact count as the reason to
split - no measurement of ours supports one, and this number is about
narrowness wearing a size costume.

Campaigns are compared at similar size, not similar dates.

## 5. Test math

| Question | Answer |
|---|---|
| Minimum per variant for a B2B comparison | 500 contacts; 300 reads as direction only |
| To see a 20% lift at a 3% reply base | 1,500 to 2,000 sends per variant |
| How long a round runs | 2 to 6 weeks; replies arrive over 5 to 7 working days after each touch |
| What to test | ICP x anchor x offer, one hypothesis at a time, its own campaign |
| What not to test | subject lines and micro-copy on one small list: two replies against three is noise |

**Stop rule:** 500 or more sends over 14 days with under 0.3% replies
means delivery or the list. The copy is not the cause.

**One-change rule:** never change the segment, the copy and the sender at
the same time.

## 6. When a metric drops

- Acceptance under 20%: the sender looks inactive or low-trust, or the
  target is wrong. The difference between senders is a few points; the
  difference between recipient industries is 20 or more. Check targeting
  before rebuilding the profile.
- Reply rate below your own baseline: the anchor is wrong for the
  segment, or the follow-ups are reminders. Check that each follow-up
  carries a number or the asset (copywriter), and that the anchor was real
  (strategist).
- Positive share under 10%: the offer or the company stage. Strategist on
  segmentation, copywriter on the angle.
- Meetings low while positives are healthy: the call is asked too early,
  or the asset never got delivered (dialogue).
- Bounces above 2% or complaints above 0.1%: stop the domain, re-validate
  the list, see `email-infrastructure.md`.

## 7. LinkedIn account health

Signs of risk: a warning about unusual activity, a sudden acceptance drop
with no change in targeting or volume, invites that stop delivering.
Prevention: consistent daily volume, gradual warm-up of new accounts (start
at 30 to 40% of the target and add 20 to 25% a week), an account that
looks like a real active professional. Automated liking, profile viewing
and following of prospects is measured as counter-productive. In Grinfi:
`get_health_snapshots` for the fleet, `diagnose_linkedin_browser` for one
seat, `get_sender_limits` for the live limits (the snapshot lags a day).

Two things the rotation does not do for you, both measured on our own
fleet in one week:

- **A throttled seat keeps receiving people.** Smart limits pulled two
  seats down to a few invites a day, and the campaigns kept
  routing new people to both: hundreds of invites queued, weeks of
  waiting. Was: nobody read the live limit rows. Now: read
  `get_sender_limits` for every seat once a week, and take a throttled
  seat off the list of senders for new people. To move its queue, take
  only the people who have received nothing yet, cancel them, and
  restart them from the same step on another sender. Never restart the
  whole seat: that sends step one again to everyone it is already midway
  through a conversation with. Two traps from doing it: wait until the
  cancel has landed before the restart, and never send the restart with
  an empty list of people - the platform drops the empty condition and
  restarts every cancelled task that matches the rest, which brought back
  people we had removed on purpose.
- **Rotation by load starves a seat whose message queue is full.** The
  founder's seat, messaging its own large network, got a small fraction of the
  invites each of the others got in a week, and its daily invite limit
  sat unused. Now: such a seat gets its own entrance into the
  campaign, with only itself as the sender and only people outside its
  network.

**A seat new to the team is not always a new account: ask whether it came
warmed before proposing to cut its limits.** Was: two seats connected on
the same day went live at 20 invites a day with the platform's warm-up
switched off, their profiles only weeks old by member number, on a team
where new accounts had dropped out recently; read as fresh
accounts, they were proposed a cut to six a day, and the user answered
that both were rented accounts that came warmed and the limits were right.
Now: read the limit rows of a new seat before people are routed to it;
when the warm-up is off, ask in one line whether the account came warmed -
rented seats usually do - and leave the limits alone on a yes. An account
the client opened themselves starts at five to seven a day.

## 8. Multichannel attribution

Record two fields on every contact: channel of the first touch, channel of
the reply. A report sliced by platform without them double-counts the
person. Track separately the replies recovered by email from contacts who
never accepted the invite: that number is the whole argument for running
both channels.

## 9. Optimisation cycle and the weekly table

Weeks 1 to 2 launch and change nothing. Week 3 first review: acceptance
and bounces, then replies. Week 4 one change. Weeks 5 to 6 observe. Repeat.

Weekly table, one per geography and industry segment, never blended:
week, invites, accepted, acceptance %, first messages, replies, reply %,
positive, meetings. Email: week, sent, bounced, bounce %, human replies,
reply %, positive, meetings. Append the verdict to `business/campaigns.md`.

## 10. Reading results

| Symptom | Most likely cause | Who |
|---|---|---|
| Low acceptance, decent replies from those who accept | targeting or the profile, targeting first | strategist |
| Good acceptance, low replies | anchor or copy | copywriter |
| Good replies, low positive share | ICP or offer mismatch | strategist and copywriter |
| Good positives, few meetings | the call asked too early, or the asset never delivered | dialogue |
| Zero positives on 1,000+ sends | who you are writing to, not the subject line | strategist |
| Email replies near zero while LinkedIn is healthy | deliverability, not copy | `email-infrastructure.md` |

## 11. The two leaks that look like a lead shortage

When a client says the campaign is not producing, the cause is usually not
the list. Measure these two before touching targeting or copy.

**Leak one: accepted, never written to.** Count the people who accepted the
invite and have no first message yet, and how many days each has waited.
Acceptance is the moment of interest; a first message that arrives a week or
two later lands on a stranger again. Measured on a live campaign: of all
acceptances, only a small share had been written to and most were waiting, half of them
longer than a week. The senders' daily capacity was going into new invites
while the people who had already said yes queued behind them.

Fix the order, not the volume: the first message to someone who just
accepted outranks a new invite. Target one to two days from acceptance.

**Leak two: leads delivered, nobody works them.** Count how many of the
replies the client's own sales actually answered. On the same campaign, most
of a month's leads were never worked - including people who sent their own booking
link and were left without an answer. No amount of new audience fixes this,
and collecting more while it is true is wasted money.

A related habit worth naming to the client: when a lead has already offered
a calendar link, asking "what would you like to discuss?" before booking is
a step that loses part of them. Link given, meeting booked.

**Compare audiences by leads per 100 first messages, not by reply rate.**
Reply rate flatters a small warm list and hides a list nobody has written
to. On that campaign a fresh, correctly built list returned several times the
leads per 100 messages of the client's largest older collection, and several
older lists produced a large volume of messages and zero leads - they were spending the
invite limit the new list needed.

| Symptom | Most likely cause | Who |
|---|---|---|
| Healthy acceptance, few leads, and the list is barely touched | first messages queued behind new invites; see leak one | strategist |
| Leads arrive and nothing closes | nobody is working them; see leak two | the client's sales |
