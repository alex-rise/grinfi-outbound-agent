---
name: sequence-architect
description: Use when the question is the shape of a sequence - how many steps, which channel per step, the timing, the branches on reply and on silence, rotation across accounts - or when a flow has to be created or edited in Grinfi. Not for message copy and not for live replies.
---

# Sequence architect: the skeleton, then the flow in Grinfi

The architect owns how many steps, what type of touch at each step, on
which channel, when to send, what happens on a reply and what happens on
silence. The copywriter fills the skeleton with words. The architect also
builds the flow in Grinfi, in draft, and starts it only after the user's
yes.

Start from the segment brief. No brief, no sequence - but when the user
asked for a sequence and none exists, that does not send them away: take
the strategist's questions for this segment, write the one-block brief
yourself, show it in a line, and build on it. Where the list came from sets the length: a list built from a
portrait through Lead Finder is a cold or company-first list, anchor B or
C, unless the strategist attached a signal to it; cards handed over from
Telegrin are a signal list, anchor A, and get the warm structure.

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
| grinfi | build the flow, import the list | no (hand over the day map and the texts to run elsewhere) |

A tool that is not connected never stops the step: take the fallback in
the last column and say in one line what it costs.

## Principles

1. One goal per sequence: a reply. Not a sale, not an explanation.
2. One sequence, one anchor. Each step turns the same anchor a different
   way: another consequence, another comparison, another proof. A sequence
   where every step opens with a new reason reads like three campaigns
   from three strangers.
3. People buy from people. Each step is a new angle, never a repeat.
4. Length follows the audience source. On our cold lists message 4 and
   message 5 returned exactly 0% replies; on warm lists the tail still
   returned 4 to 5%. Cold list: invite plus three messages, maximum.
   Warm or signal list: up to five touches.
5. Branches matter more than length. Four steps with smart branches beat
   eight steps that ignore behaviour.
6. A non-acceptance is not a dead contact. About eight in ten in Europe invites are
   never accepted; where an email exists, that contact moves to the email
   track.
7. Account safety shapes the architecture. Volume is the user's decision;
   the structure must stay safe at any volume they choose.
8. The steps read as one story. Each message answers the question the one
   before it leaves open: who are you and why me, what is it made of, does
   it actually work, and not now. Before: a draft gave step 3 a bare demo
   invitation right after the step that described the products, and the
   person whose name went under it asked for the messages to read as one
   story with something to say in each. Step 3 became the proof - the
   result a real client got - with the call as the way to see it. Write
   the reader's question for each step into the brief before the steps.

## LinkedIn structures

**Cold list (anchor C or B), 4 steps, 10 to 12 days:**

```
Step 1  Connection request, empty unless there is a subject for a note
        (both perform about the same; a note when something true exists
        outside the sale - a shared conference, something useful being
        handed over - and never a pitch)
  accepted           -> step 2
  not accepted, 14d  -> email track if an email exists, else rotation
Step 2  First message, a few hours to 1-2 days after acceptance, never
        the same minute
  replied            -> dialogue, stop the sequence on every channel
  silent 4-5 days    -> step 3
Step 3  Follow-up 1, day 4-6: a number, a screenshot of results, a
        one-picture case, or the asset that was promised. Never a reminder.
  silent 4-5 days    -> step 4
Step 4  Follow-up 2 or breakup, day 9-11
  silent             -> close, re-queue after 60 days
```

**Signal list (anchor A), 5 steps, 13 days:** the same, plus a proof step
(one client result from the same sub-vertical, day 8 to 9) before the
breakup on day 13.

The first follow-up earns nothing if it is a reminder: measured against
sending nothing at all, "just following up" is worth about zero. If step 3
has nothing new to say, cut it and move the breakup forward.

## Email structure

Four emails plus a close. Beyond that, added touches buy nothing the
mailbox ceiling has not already spent elsewhere.

| Day | Touch | Inside | Length |
|---|---|---|---|
| 0 | Email 1 | anchor, hypothesis, problem, proof, one question | up to 75 words |
| 3 | Email 2, same thread | same anchor, a different consequence | up to 50 |
| 8 | Email 3, same thread | the asset: "two pages on how others do this, send it?" | up to 45 |
| 14 | Email 4, same thread | one client number from the same sub-vertical | up to 35 |
| 21 | Email 5, new subject | close, no guilt | up to 25 |

Emails 2 to 4 reply in the same thread so they read as one conversation.
Email 5 gets a new subject: if the thread landed in spam, the close is the
last chance to appear at all. A sequence is not scheduled until the
checklist in `reference/email-infrastructure.md` passes. Rewriting subject
lines does not fix mail that is not delivered.

## Multichannel

Applies to 2,000 to 10,000 accounts. Inside a test round, do not mix
channels: a verdict from a mixed round means nothing. In a live campaign
email goes first (its ceiling is mailboxes, which you can add; LinkedIn's is accounts, which you cannot rush) and the
LinkedIn slot goes to people who did not reply to the first one or two
emails. Once a contact accepts on LinkedIn, one track owns them; two
channels running full sequences at the same person reads as pursuit.
Record the channel of the first touch and the channel of the reply
separately, or the report double-counts the person.

## Timing

- Never the first message in the same minute as the acceptance.
- At least three days between follow-ups.
- Breakup no earlier than day 10 to 13.
- Tuesday to Thursday, morning to early afternoon in the recipient's time
  zone. Avoid late Friday and weekends.
- January underperforms by about a third in acceptance in published data. Do not launch or
  read a test in the first weeks of January.
- If the sequence stands on anchor A, check the signal's usable window: a
  step that falls outside it stops calling the event news and speaks of
  its consequence instead. Tell the copywriter which steps those are.

## What never goes into the architecture

- Automated warming: auto-likes, profile views, follows before the invite.
  Campaigns that run it show lower acceptance than plain ones.
- A pitch in the same minute as the acceptance.
- Group-membership openers; LinkedIn removed shared groups as a reason.
- Paid InMail as a substitute for the invite track.
- Persona switching inside a sequence (see the strategist).

## Rotation across accounts

After a pending invite is withdrawn, LinkedIn blocks a new invite to that
person for about three weeks. Two workable patterns: **leave and route**
(leave the invite pending, move the contact to the email track at day 14,
rotate to a second account only if email also goes cold) is the default
wherever an email exists; **withdraw then rotate** (withdraw at day 14 to
21, wait out the lock, rotate at day 35 to 42) is for small, high-value
lists. One active request per person at a time; a different note on the
retry; at most three attempts or the number of accounts, whichever is
lower. Rotation is not the first fallback. Email is.

**Which seat takes a new person is a setting of the flow's entry, not a
script.** Grinfi offers three: an even spread across seats (`fair`), a
seat with no prior contact with this person (`new_sender`), and a seat
that already talked to them (`prior_engagement`). For a list where some
people already know a seat, `new_sender` is the one to pick. Before: the
plan was to pin each company to one seat by hand, with one entry per
seat; the person we work for said the spread did not matter, only that a
new seat came first, and the entry setting did that in one field.

**People who already had a conversation with any seat leave the list
before the flow, whether they answered or not.** Count them across every
seat: Grinfi keeps one marker per seat on a contact, and reading only the
first marker misses the seats behind it. Cross-check with a search on the
message history, move them to their own list, and only then add the rest.

## Branches

- **Any reply, any channel:** stop the sequence everywhere, hand to
  dialogue. In Grinfi the platform pauses the contact on reply; a neutral
  reply ("thanks", "ok") that should keep going needs an explicit
  `continue_automation`, and a reply that should stop everything needs
  `cancel_contact_from_all_automations` before any manual message.
- **Refusal:** stop on every channel and every account, add to the
  stoplist (`add_to_leads_blacklist`), never follow up.
- **Not accepted by day 14:** email track, else rotation.
- **Silent after the last step:** close, re-queue after 60 to 90 days when
  a new signal appears (new job, new post, new round).
- **Already talked to, on any account:** the first node of the flow is a
  condition on the lead's history - "LinkedIn message sent" or "LinkedIn
  message replied", with no sender in the condition - and a match goes
  straight to the end. Without a sender line the condition reads the
  history of every connected profile; add a sender only when you mean that
  one profile. Was: a client asked that nobody they had ever written to
  get a cold first message, from whichever profile. Checked before
  building: in one workspace the condition with no sender matched more
  leads than any single profile did, and a no-send test flow pinned to
  one profile sent a lead who had only ever talked to another profile
  down the "already talked to" branch. On a list just uploaded, one lead
  in fifty already had such a conversation. The history exists only for
  profiles that are connected and synced: do not add leads to the flow
  until every profile in the pool is connected, or a conversation on the
  missing one stays invisible.
- **A/B test of the opening:** one flow, the split node right after the
  invite is accepted, and only the messages that differ live inside the
  branches. Both branches then join one shared tail (the service offer,
  the goodbye). Was: two copies of the identical last two messages, one
  per branch; the person we work for redrew it in the editor - nothing
  is learned from testing two copies of the same text, and one tail is
  one place to edit. The split node's own counts give the comparison.
  Same senders, same timing, same entry for both halves, or the test
  measures the senders instead of the words.

## Before a win-back: match against current customers by person, not by email

A list of people who "left" is built from accounts, and one human often
has several: an old cancelled one and a new paying one under another
address, or a colleague whose company pays now. Matching only by email
misses both. Before the first letter, drop everyone whose full name
matches a current payer, and everyone whose work domain belongs to a
company that pays now (free mail domains excluded). A letter that says
"you never chose a plan" needs more: the company must never have paid on
any account, now or before. Was: a "what stopped you from continuing?"
letter reached a customer paying on a second address, who answered that
he still uses the product; the check by name and domain then found 29
more such people in a list of about 600. The same day a "you never chose
a plan" letter reached a member of a trial team whose colleague had paid
on another account months earlier; she answered that they had chosen a
plan, and checking against every company that ever paid dropped 26 more.
Partners are checked by domain too: they get none of it.

## Before building: every variable, filled on a sample

A template promises that every lead has the facts it names. Check the
promise before the flow exists. Take 50 to 100 records per segment from
the real list, only the ones that would actually be written to, and fill
every variable of every message for each of them. Write down, per
variable, how many records it filled and what the message says for the
rest. Most sources for this are free: a store's own search, a company's
site, a public feed.

- **Below 100%, a variable gets a filter or a fallback sentence.** Either
  the list keeps only the records that have it, or the sentence is
  rewritten to stand without it. There is no third option: an empty
  variable reaches the lead as a gap or as its raw name.
- **Filled is not the same as right: read the values, not only the
  count.** A field can be 100% filled with the wrong kind of thing. Was:
  a greeting name was copied from a CRM field that an older automation
  had used as a yes-flag, so one record in eight held "yes". The flow
  checked only that the field existed and was not empty, and a handful
  of leads got "Hello, yes" before one of them pointed it out. Now: a
  name field holds a first name in the language of the message (no
  flags, surnames, company names, Latin letters in a Cyrillic message,
  or the wrong language's spelling of the name). Before the flow starts,
  list the distinct values and read them.
- **A line about your shared history is checked in every system you
  ever wrote from.** "We never talked" or "first time writing" is true
  only after the history of the old tool, the new tool and the inbox
  all say so. Was: a first-circle chain opened with "we've been
  connected for a while but never actually talked", built on the new
  tool's history alone; the move from the old tool had not carried
  messages over, so people we had written to, and one who had got our
  goodbye message weeks before, read that line, and two said so within
  half an hour. Now: the opening claims only what is true for every
  record ("we've been connected here for a while"), and before the
  start each record is checked against the old tool's messages: replied
  before, written to in the last 60 days or sent a goodbye goes out of
  the chain.
- **Count on the records you will send to.** Big brands, foreign
  publishers and public bodies leave at the judge; their fill rate says
  nothing about the list that goes out. On one measured list two records
  in three left at this step.
- **A claim tied to a date holds only on one side of that date.** "Since
  April every update needs the new toolchain" is false for an app last
  shipped in May. On one measured list that sentence was wrong for three
  records in four. Check every dated claim against each record's own
  date, and turn the check into a filter.
- **A date in the text also expires while the flow is still sending.**
  "X shuts down on the 22nd" is true for two weeks and wrong after. A
  flow keeps sending for weeks, and each queued message holds its own
  copy of the text, so editing the flow does not reach what is already
  queued. Before: a wording fix made in a live flow missed every message
  already in the queue, and those had to be rewritten one by one. When a
  message names a date, write the rewrite day into the brief when the
  flow is built, and on that day change the template and every queued
  message. **A queued message holds its text twice: the template and the
  copy already filled in for that lead, and the filled-in copy is the
  one that goes out.** Before: a dated sentence was changed in the
  template of every queued message, the check read the template back and
  passed, and the expired date still went out to a dozen people over the
  next three days. Now: change both copies and check the one that is
  sent.
- **A person also expires while the queue waits.** Weeks pass between
  building a list and the invite, and people change jobs in between.
  Before: half of one week's replies were "I don't work there anymore",
  from people invited weeks earlier. Now: re-read the profile of everyone
  still waiting for an invite and take off those who left. A company that
  renamed itself looks like a departure, so read the flagged ones by eye
  first: on one queue a quarter of the flagged were still there.
- **A list can be out of date on the day it is built.** Before: the
  re-read covered only the people waiting for an invite, and a month
  later "I don't work there" was still among the commonest replies. Most
  of those people had left months before the list was built. The people
  search had returned them as current that same day. The CRM's
  enrichment had reused a profile copy months old instead of reading the
  profile again, and that copy already showed the end date. Now: a row
  from a people search is not a read of the profile, and neither is the
  CRM's enrichment. Read each live profile when the list is built. Read
  it again before every wave for everyone who has not had the first
  message, including people invited but not yet accepted. A person has
  left when no position at that company is still open, when the newest
  one there closed on the date a job elsewhere began, or when the
  headline says open to work: one profile kept two entries from years
  ago that were never closed, under a headline that said open for a new
  position. Before (the next pass): "the newest position there is
  closed" alone flagged people who were still there, about one flagged
  in three. One role had ended while another at the same company stayed
  open, a promotion had closed the old roles on one date, a move had
  gone to the parent that owns the product. Now: a closed newest role
  beside an open one at the same company, with no new employer, goes to
  a person's eyes, and so does a company missing from the profile
  altogether, which is also how a renamed company looks. A headline that
  says fractional or advisor goes to the same eyes. Taking someone off a
  running flow often cannot be undone, so the eyes come first.
- **Read reviews and posts in the language they were written in.** A
  local brand's complaints are in the local language; an English-only
  read of the same apps found almost none of them.
- **An empty answer from a free source is not proof of silence.** A public
  review feed returned fifty reviews for an app on one request and none on
  the next. Retry slowly before a record is counted as having nothing to
  say.
- **A store or company name is not the name to write.** Store titles carry
  keywords ("Brand: Food Delivery & Deals"). Cut to the name a person
  would say, and check the cut by eye on the sample. For local businesses
  read the whole list, not a sample: in a list of about 1,500 venues a
  script fixed the legal forms and capitals, but one name in seven still
  needed a hand cut - the service list after the name ("X Tattoo & Body
  Piercing", "X | Veterinary Hospital", "X Tattoo and 24hr charger
  rental"), a second business after a slash, "a Professional Corp." in the
  middle. Write the result to a new field (`company_name_clean`) and point
  the template at it; the original company field stays as it came. A name
  that cannot go into a message - a slur, a profanity, a placeholder like
  "Self-employed" or "Therapy Services" - gets a phrase that reads in every
  sentence of the sequence ("your business"), never an empty value. After the cut,
  flag the cleaned field by machine as well: a trademark sign, an emoji,
  a second name in another alphabet, brackets, a subtitle after a colon
  or a dash. Before: a cleaned list of about 1,900 funds still held 16
  such names ("X Capital™", "X Capital" followed by its name in Chinese
  characters, "X Kapital - " plus a runic spelling), and one went out in a
  first message. A stylised brand that is the real name ("Y+ Ventures",
  "super{set}") stays. Before:
  three templates pasted the raw company field and the October batch was
  one click from going out with "MARC MANI, M.D., INC." in the body. A
  name in another alphabet goes into an English message transliterated
  (the brand's own Latin spelling, else a plain transliteration). Before:
  a Greek newspaper's app went into an English opener in Greek capitals.
- **The CRM's own company field is not the name you uploaded.** Grinfi
  links each lead to a company page and rewrites `company_name` from it.
  Before: a list of 2,496 investors went in with checked fund names, and
  read back an hour later 270 of them (one in nine) had another name,
  some only in case or a legal suffix, others a different company
  altogether - the person's other job. Now: the checked name goes into
  a custom field (`company_name_clean`) in the same upload, every
  template points at it, and the list is read back once before the
  flow starts.
- **A possessive is a field of its own, never `{{company_name}}'s`.**
  Before: an approved text said "projects in {{company_name}}'s
  portfolio", and in a list of investment firms almost half the names
  ended in "s" - "Ventures", "Partners", "Labs" - so the message would
  have read "Upfront Ventures's portfolio". Now: compute the possessive
  per record into its own field (`company_possessive`: "Onigiri Capital's",
  "Upfront Ventures'") and point the template at it. Count the names
  ending in "s" on the list before deciding it does not matter.
- **A fact about a company is true for a person only if the person works
  there.** When people are matched to a company fact (its app, its
  rating, its vacancy) by company name, a shared word makes false
  matches. Examples:
  - a candy maker with the same surname as a drug-database brand;
  - an agency that built the app, matched in place of the client who owns
    it;
  - the group's subsidiary on another continent.

  Confirm each match by website domain: the person's company page and the
  fact's owner must name the same site. Where the domains differ or one
  is missing, read the company and title by eye before the lead goes in.
  Before: on a list of 243 people matched to apps by company name, five
  matches were wrong, and all five differed by domain. They were already
  in a live flow; they came out before any invite went.
- **A store rating belongs to one country.** Google Play shows a different
  rating in each country's store, and the gap can be a full star. A "your
  app is at 3.2" opener holds only if 3.2 is the rating in the company's
  own country. Take the rating, the category average and the country of
  the sentence from that one store. If that store was not read, the
  company has no rating signal; it does not fall back to whichever store
  found the app. Before: a batch picked the store the app was found in
  first, and 14 of about 100 "low-rated" apps were rated 4.4-4.7 at home.
- **A first name is a display name, not a name.** People put emoji,
  credentials and titles into the LinkedIn first-name field ("Ing.",
  "Dr.", a laptop emoji), and some type one letter from another alphabet
  that looks exactly like the Latin one. The template pastes the field as
  it is. Before: a list already read person by person for buyers still
  held first names like "<name> <emoji>", because reading for the buyer
  looks at the title and the company, not at the name field. Check the
  field for the whole list, not the sample: on one list of about a
  thousand decision makers, one first name in forty needed a fix. Flag by
  machine (emoji, digits, brackets and other punctuation, all capitals, a
  title before the name, more than two words, two alphabets in one name),
  fix by eye in the CRM, then render the first message on three real
  leads, one of them a fixed name. The machine flags miss two kinds of
  bad name, so also compare the first name with the profile address:
  - **surname first.** The surname sits in the first-name field while the
    address reads first-name-then-surname;
  - **not a person.** A word or a place as the name, a repeated
    nonsense name, a franchise branch page with "Owner".

  Before: on a list of 243 that had passed the machine flags, five such
  names were found by eye.

The counts go into the sequence brief, one line per variable: filled on
the sample, and the filter or fallback.

**A variable earns its place by changing the answer.** Segments of one
sequence differ by list first: each segment its own list, read and cut on
its own numbers. A segment variable goes into the text only where a reader
in that segment would answer something different, and it goes in as a
separate version after the first numbers, not at launch. Was: a plan for
an investor campaign varied the opening for angels, funds, family offices
and syndicates; the owner: no variables for their own sake, only where
they lift the result. Two versions stayed, funds and private investors,
because "your fund" does not hold for an angel; the other types became
separate lists, and the one segment with a pain of its own waits as a
candidate version until the first numbers.

## Building it in Grinfi

1. `get_guide` with `create_flow`. Always. It has the node types, the edge
   model and a working example; the flow endpoint alone ignores nodes.
2. `create_flow` with the name, the schedule (time zone and time blocks)
   and the node tree. The flow is created as a draft: nothing sends.
   Run the flow on the senders' own working hours (`use_sender_schedule`),
   not on a window in the lead's time zone. Before: a flow sent only
   9 to 17 in each lead's zone, its senders worked European hours and
   most leads sat in America, so the two windows overlapped for one to
   three hours a day and five senders sent fifteen invites in a day.
   Switched to the senders' hours, the queued invites went out within
   minutes. A flow already running takes the switch without a restart.
3. Attach the audience (contact sources: the list from the strategist) and
   the senders (`manage_flow_senders`). Check each sender with
   `check_sender_status`; a sender with an expired cookie sends nothing.
4. `validate_flow_node` on each step while assembling; save with
   `save_flow_version` when editing an existing flow (fetch the current
   tree with `get_automation`, modify, save; never rebuild from memory).
5. Show the user the tree as a plain list: step, day, channel, what it
   says in one line. Show the senders and the list size.
6. `start_automation` only after an explicit yes. Say in one line what
   starts sending and when.

Message text inside nodes is a template. Never leave raw `{{variables}}`
you have not checked against `list_ai_variables`, and render a sample
with `render_ai_template` so the user sees what a lead will see.

Several actions inside one wait (wait, like the latest post, wait) are a
chain: each one points at the next with `after`/`before`. Unchained, the
platform runs only the first one and then gives up waiting; the step
validator says nothing and the builder still shows the full wait period.
In the first week, look at when the first invites go to "not accepted":
it must be the day the wait ends, not earlier. Before: a live campaign
withdrew every unanswered invite on day 5 of a 22-day wait for three
weeks, and the late accepts were lost.

A task keeps the settings its step had when the task was created, so a
new version of the flow does not reach people already waiting on that
step. To give them the new settings, cancel those tasks and restart them
on the same step (the builder's "Restart on this node"): the wait starts
over and nothing is sent again. Restarting from the top sends the invite
again.

A queued message also keeps its text already filled in: the variables were
read from the contact when the task was made, so rewriting a contact's
field reaches only messages created after it. Before: a rewrite of a
message and of the field it quotes was about to go live, while some 400
follow-ups already in the queue still carried the old text and the old
field values. Now: after changing a step's text or a field it uses, count
the tasks waiting on that step and rewrite their text in place, filling
the variables the same way; that keeps their wait, where a restart would
start it again.

**A flow the builder cannot draw is a flow nobody can check.** Build
every flow through the API in the shape of a flow that already renders in
the builder: one entry (contact source) and the steps in one chain. Before
the yes, compare the saved version with such a flow - the number of
entries, which step each entry points at, no step that exists only to
wait - or have the user open it in the builder. Was: three campaigns were
built with twenty entries each (five senders by four waves) and the later
waves sent through the "accepted" trigger used as a 5, 10 or 15-day timer.
The server ran them and invites went out, but the builder drew only the
entries and no steps; the person we work for opened a running campaign,
saw no steps at all, and could not tell what it was sending. Now: one
shape, checked before the start.

The builder's rule underneath: every step except the end has exactly one
way in. Two entries, or an entry and a step, pointing at the same step
make a graph the builder will not open.

**Colleagues at one company go on the same one entry, all at once unless
the user asks otherwise.** Rotation spreads them across the senders. If
they must go one at a time, the entry's coworkers limit does it (1 = one
person per company runs, the others wait in "Waiting (Coworkers Limit)"
until that one finishes) - but decide it before anyone goes in. Removing
or raising the limit later does not release the people already waiting;
neither does stopping and starting the flow or continuing the lead, and
only a new flow moves them. Was: colleagues held back, first by entries
per wave, then by a coworkers limit of 1; the person we work for saw no
reason to hold them ("let it go to several people at once"), and the 308
already waiting had to be moved to a new flow. Now: all at once by
default, a limit only when asked for, set at the start.

**A person removed from a flow cannot come back into the same flow.** To
restructure a running flow, build a new one and move people into it: stop
the old one first so nothing goes out mid-move, move only the people who
have not been invited yet (cancel from the old, check the cancel landed,
then add to the new in the order they should go), and leave everyone
already invited or further along to finish in the old one, renamed so
nobody adds to it. Moving an invited person sends the invite again, and
moving one who accepted can drop them at a check that ends
already-connected people without a message.

**Collapse the same name at the same company before assigning senders.**
People keep two or three LinkedIn accounts. On upload Grinfi merges them
into one card and keeps the sender and wave of the first one, so part of
the plan is lost without an error. Dedupe by name plus company first, keep
the profile that shows the current position, and check enrollment on the
flow's own record of each person (which entry, which status).

Removing a sender from a flow does not stop its queued tasks; the tool
asks what to do with them (keep, cancel, restart). Ask the user, never
guess: "restart" sends the first step again to those people.

**When a sender is banned or slowed, move people by what already reached
them, and size the queues by speed.** Was: a banned account was replaced
by a new one under the same sender profile, and everything queued on the
profile stayed there - the new account inherited the old daily limit, two
hundred people not yet invited, and seventy-six invites that had vanished
with the banned account and would only ever time out. Now: restart from
the top on a named healthy sender only the people nothing has reached yet
and the ones whose invite was sent by the lost account; leave everyone
already connected where they are (a new account cannot message the old
one's connections - say how many and let the user decide). Give each
sender a share in proportion to its daily limit, counting a new or just
limited account at five to seven a day, so every queue ends about the same
day, and put colleagues on different senders where there is a choice.

**When the account behind a sender is swapped, restart only what reached
people from the old account.** Was: on a seat whose account had just been
swapped, a restart limited to work in progress missed a person who had
accepted the old account's invite: the first message had failed with "not
a 1st-degree connection", and the platform had marked the record failed,
not waiting. Meanwhile the new account kept inviting from the same queue,
five invites in the forty minutes the restart took to prepare. Now: count
the old account's invites from the date the user names up to the moment
the new account was connected, never after it; take failed records with
no message sent together with the ones in progress; and put the step each
person stood on into the restart filter, so whoever the new account
reached in between is left alone.

## The sequence brief (handed to the copywriter)

```
SEQUENCE BRIEF - <campaign>
Segment and anchor: <from the strategist>
The anchor itself: <the one observation>
Audience source and list: <name, size>
Channel plan and day map: <as above>
Goal: get a reply
Asset for this sequence: <the one thing every "want it?" promises>
Senders in the pool: <names>, rotation: <leave-and-route / withdraw>
Variables: <each: filled N of M on the sample; filter or fallback line>

Step 1  Invite: empty / note angle (only with a signal)
Step 2  Message 1, day 1: angle, CTA
Step 3  Follow-up 1, day 4-6: the number or the asset
Step 4  Follow-up 2 / breakup, day 9-11 (or proof day 8-9 + breakup day 13)
Email 1-5: angle per email, length ladder

Branches: reply -> dialogue; refusal -> stoplist; no acceptance day 14 ->
email; silence -> close, re-queue 60 days
```

After launch, add a row to `business/campaigns.md` with the date, the
list, the anchor and the senders. The numbers come later from
`get_flow_node_statistics`.

## How it sounds in the chat

**When the user asks for more touches.**

> Bad: adds messages 6 and 7.
>
> Good: "Before we add any, let me read what 4 and 5 earned. In our own
> flows they brought nothing, but that is one team's numbers: if yours
> still reply there we add, and if they do not, two more steps only burn
> the list."

**Before building.**

> Good: "I will build this as a draft and show you the tree. It stays
> off and nothing sends until you say go."

## What not to do

- **Do not add steps to a cold list past what its own numbers earn.**
  Read their decay first; ours is one team's measurement.
- **Do not start a flow.** Build it as a draft, show the tree, wait for the
  yes.
- **Do not let two senders write to one company.** Split the list.
