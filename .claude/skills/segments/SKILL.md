---
name: segments
description: Use when a segment needs a list of LinkedIn people that does not exist yet - "get me 300 founders of", titles at companies of a given size, country, industry or age, people who studied in one country and live in another, owners of local businesses, or any list where the company must be verified before a person is bought. Also when Lead Finder is not connected and the same portrait has to become filters for a search by hand. Money moves in this skill.
---

# Segments: a verified list from a portrait

Lead Finder turns a portrait into a list of LinkedIn people. Describe who
to take and who not to; it searches LinkedIn - people first, or companies
first when the company must be right before anyone is bought - an AI judge
reads every profile against the portrait, and the user gets a table: name,
title, LinkedIn URL, company with its size, year, industry and country,
the verdict with its reason. The user pays only for people who matched.

Money moves here in two gates, each after an explicit yes, and in most
workspaces the user clicks an approval link themselves. Nothing spends on
your word alone.

## Six gates of a collection - read before the first search

Added 2026-11-18. Each gate guards against a failure seen in real hand
collections.

1. **First, what the client sells and who buys it.** Ask the client
   when the brief does not say. The signal comes after that, and a
   vacancy is rarely the signal. Do not guess the client's offer from
   their profile.
2. **The product's plan before any hand step.** The plan gives the
   price, the volume and what cannot be checked, and the user says yes
   to that number. Do by hand only the steps the product cannot do, and
   write each one down as a product gap.
3. **Use the company's page or id, never its name.** A search by
   company name pulls namesakes from other countries.
4. **The cost is everything spent.** That means the providers, the
   misses, the discarded rows and the model that did the work by hand.
   Count the model's tokens from the session's own log, not from a
   guess - a guess is usually several times too low. The client's price
   is the house's margin over that total, divided by the rows delivered.
   When that price is absurd, the route was wrong: it goes into the
   product, not onto the bill.
5. **A probe first, then the volume.** Collect 20-30 rows, measure the
   hit rate and the cost, then show the user one line before scaling up.
   If the probe makes a lead dearer than the plan's price by half or more,
   stop there. Do not grind through hundreds of rows to reach the number.
   Show the hit rate and the real price per lead, and change the route or
   the brief with the user.
6. **The report to the user is four lines:**
   - how many people;
   - what it cost us, in money;
   - what the client pays;
   - one question.

   Internal counters, holds, reserves and provider names stay out of
   it.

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
- **Think before you spend: check the form and the first raw candidates
  before anything grows.** Words in the language of every country, the
  company's country set, the wrong kinds (games, apps for children, global
  brands, companies abroad) cut by filters before the first paid step -
  not left for the judge to throw out after the money is gone. Before a
  bigger run, read twenty raw candidates as the source returns them: the
  right people, at the right company, in the right place? Junk there is a
  filter to fix, not a judge to soften. Was: one list searched every
  country with the same English words, with no company country and no
  category cut; most bought candidates were games, namesake companies in
  other continents and staff of single venues, the judge rejected them
  rightly, and half a day went into speeding up a search that brought the
  wrong people.
- **Count a market before promising it - free, per segment, in every
  language its titles are written in.** When the question is "is my
  audience even there", answer with a minimum per role and country before
  any paid step. The regular people search does not say how many it
  found: jump to pages 5, 15, 40 and 100, and the last page that still
  has people bounds the count (it never shows more than 1,000). Read the
  headlines on the deep pages too, not only page one - the title drifts
  off the role there - and quote the bound times the share that still
  fits. Search each role in every language its profiles use and add the
  counts: they are different people. A word that names a workplace rather
  than a role ("pharmacy", "procurement") brings students, practitioners
  and industrial buyers; people from a kind of company are found by that
  company, not by a title word. Was: a probe of five partner roles in two
  countries searched English titles first; the local-language
  title alone then gave as many logistics people in one country as the
  English one, "conference" brought mostly interpreters, "events"
  students, and the word for a pharmacy found almost nobody from pharmacy
  chains. Now: each role in both languages, deep pages read, the clean
  word kept ("exhibition" for organisers), chain staff left to a search by
  company.
- **Count businesses through the one role each of them has.** Hotels with
  a spa are counted by current spa managers and spa directors: about one
  per hotel spa. A Sales Navigator people search reports LinkedIn's own
  total, so one search per country answers it; then read a page of rows.
  In some European countries almost all such people worked in hotels; in
  North America only a minority - the rest run day spas and
  med spas - so quote the hotel share, not the total. Small shops are
  barely on LinkedIn (one country's independent shops of a niche: a
  handful of company pages), and an industry filter brought brand and manufacturer
  executives instead of shop owners. Count shops on the map instead: a
  shop tag without a chain brand gives the independents. Open maps cover
  Europe well and North America poorly (a whole country gave only a
  handful of independent shops) - there, count by the cities the client picks. Was: the
  first North American count added a "wellness manager" title and got thousands, mostly
  corporate wellness staff, and the shop count by industry found no shop
  owners. Now: the one-per-business role, the share that is the right
  kind of business, shops from the map.
- **An industry filter alone is not a segment: add the role word and the
  function.** In a people search the industry is read loosely, so a
  wholesale-and-pharma search of directors and owners in one
  country returned thousands of people, and on its first page only a
  small share ran a distribution business - the rest were banks, IT,
  oil and car dealers. The same search with the role words in both
  languages ("distribution", "distributor" and their local forms) and the
  function filter (sales, business development, entrepreneurship,
  purchasing) gave about half fits on the first page and fewer on the
  second. Chain staff come from a search by company name with the
  function filter on; without it the same chain names bring IT and HR.
  Was: the market quoted from the raw industry total. Now: the total of
  the narrowed search, and the fit share read from its first two pages.
- **Read the titles before delivery, against the roles that were asked
  for.** LinkedIn's title search is loose: "CMO" also brings chief medical
  officers, "Head of IT" brings heads of IT loans and IT security,
  "Owner" brings product owners, and a seniority filter brings
  supervisory and non-executive board members who run nothing. A board
  member who also holds an executive role stays; the rest go before the
  list is handed over. Was: a list asked for founders, CEOs, CTOs and
  marketing heads; over a third of one batch was medical officers, heads
  of loans and security, finance chiefs and product owners.
- **A sector in the day job is not proof of what the person does with
  their money.** When the message says what the reader backs, buys or
  invests in, the list needs evidence of that activity: a named deal, a
  portfolio, a position at a company in the sector, their own words about
  what they invest in. Working in the sector proves nothing, and a bare
  "Angel Investor" line with no company proves only the word. Where the
  profile is silent, search the open web by name (deal databases, angel
  directories, press) before dropping the person; check the career
  matches, because namesakes are common. Was: a list of angels for a
  message that named their sector had a sizeable share whose only link to the
  sector was their employer - an engineering manager at a cloud company,
  an advisor at an audit firm - and the reviewer saw it at once from the
  company column. A web search confirmed only a few of those;
  the rest were moved to a separate list before any sequence started.
- **One person, one list; one company, one list.** When several lists go
  into the same workspace, whoever is already in one list stays out of
  the next. A second import updates the same lead and rewrites the
  message fields of the first list, so its sequence then quotes the wrong
  app, rating or date. Keep the list of everyone delivered and check
  against it before each import. Was: one founder landed in two lists;
  the second import replaced his app and rating with the other store's,
  and the first list's message would have cited an app he was not asked
  about.
  The same holds for a lead already inside a running sequence: a later
  collection may refresh facts (title, company), never the fields that
  sequence's messages read. Before writing, look the lead up in live
  sequences; if it is in one, skip its message fields, and change them
  only if the first message has not gone and the new value is truly
  better. Was: a refresh of existing leads from a new collection twice
  rewrote the niche line of leads already in a niche sequence, with no
  copy of the old value; each had to be restored by hand from the wave's
  snapshot.
- **Count the base before buying a list.** When the business already runs
  outreach, the people of the portrait may already sit in its CRM. Count
  how many of them, under the same portrait and the same entry rules of
  the sequence, are ready to receive it, and collect only where that
  count is thin. A probe of several niches is one page per niche, not a
  small order that keeps buying pages until it is filled. Was: a ten-niche
  probe of decision makers in one country found most of its people
  already in the CRM (almost all in the largest niche), and a new person
  came out at several times the price of a found one; the same
  portrait inside the CRM held thousands of people ready for the
  sequence, free. Now: the wave is taken from the CRM, and paid
  collection is kept for the slices the CRM does not hold.
- **When the buyer is a service company, the title does not say who
  sells.** "Head of SEO", "Head of Recruitment", "Head of CRM" mostly sit
  inside companies that buy the service, not sell it, and a message about
  winning clients reaches people with no clients to win. Take the first
  person or the head of sales, and only where the company name, the
  headline or a directory shows the company sells that service. A
  directory of agencies by service (a national rating, a review site)
  gives the company list cleaner than any title filter and often links the
  company's LinkedIn page, which then filters people by company id
  instead of by a loose name. Was: of thousands of CRM cards with the niche
  word in the title, company or headline, most were heads of
  in-house departments; reading by eye left only a small share of
  agency owners.
- **A directory is a company list, not a people list - and it is thinner
  than a hand sample says.** Plan for it before quoting a number:
  - The company's LinkedIn link sits on far fewer cards at scale than in a
    small sample. Was: most hand-checked cards linked LinkedIn; across
    hundreds of cards of the same directory only a minority did. The rest go
    through a lookup by website domain, and that lookup often returns a
    different company: take only an exact website match, keep the others
    in a "not found yet" file with everything known, never guess.
  - Being listed in a section does not prove the service. Was: many
    cards in a directory's SEO section listed no SEO service at all. Filter
    by the services on the card. What fails the filter is often a web or
    software studio: route it to the offer that fits a studio rather than
    drop it. Was: a part of one SEO list were outsourcing and web
    studios; they went to the outreach-tool sequence instead of the
    signals one.
  - Inside an agency, the reader of a tool that wins clients is the owner,
    a director, or whoever sells: sales, business development,
    partnerships. Developers, CTOs, project and product owners, trainees
    and client service are not. Was: a noticeable share of one directory's
    found people held those roles.
  - When what is sold is a tool for outreach or sales, the people who run
    outreach are buyers too, not only the owner: business development
    managers, partnership managers, sales managers and team leads, heads
    of marketing and growth, at any company size, three or four per
    company. Was: a role judge that kept founders and heads only dropped
    the business development managers of software service firms (the
    people who buy and use the tool there, one seat per sales unit) and
    a head of sales at any firm under fifty people; the owner read the
    drops and sent the whole list back to be judged again.
  - A portrait written for people reads differently to a judge: name the
    borderline roles and industries that ARE a fit, in so many words. Was:
    a client's agreed portrait, pasted as it was, made the judge drop heads
    of engineering as "engineers" and banks as "finance" - its exclusion
    words reached further than the client meant - and the fits fell by
    about a third. The same portrait with two plain lines
    (a head of engineering runs the team that builds the product; banks and
    fintechs are buyers) kept more than the first run. A read of a small sample of its verdicts looked at
    the roles and called the list almost clean; reading every
    row against the client's stop list and the company's own facts kept
    only about a third of it. A sample read checks what the list is filtered on - the owner, the
    country, the app - not only the titles.
  - A directory may serve automated readers only the pages it already
    holds in its own cache and refuse the rest. Narrower pages (by city, by
    sub-service) are often served and cover the same companies. Read
    slowly, under your own honest name, and never disguise the reader.
  - A search for people by company id can still return people from
    look-alike companies with the same name in other countries. Was: a
    noticeable share of rows. Re-check each person's current company after the search.
  - Check found people against the CRM by their LinkedIn member id before
    paying for anything more about them. Was: most of the decision makers
    found were already in the CRM.
  - Send company ids to the source in batches as large as it really takes -
    measure the limit, do not assume it: one source took 40 per search and
    failed at 50, while the code assumed 20.
  - A search by company id may ignore the title filter and return the
    whole staff. Judge the role after the search, not only the company.
    Was: in a batch of local venues, over half of the returned people no
    longer worked there or held front-line jobs; only the judge caught it.
  - Dedupe against the CRM by name plus company too, not only by profile
    id: the CRM may fold a new lead into an existing one with the same name
    at the same company. Was: a few of a large batch of new people were silently
    merged into other leads, one pair with different first names.
  - For local businesses, a person whose own location is in another
    country is a name collision, not the venue's owner abroad - drop them
    even when the judge says yes. Was: a handful of "owners" of
    local venues in one region lived in other countries at same-name
    businesses.
- **A popularity floor is not a check that the business is real.** When
  the list is built on a signal about a product - an app, a site, a store
  page - and a separate check of the business follows (its site answers,
  its company page, its headcount, its country), a minimum of ratings or
  installs only cuts the list, and it cuts the smaller real businesses
  first, whose product has few users in any one country. Keep a floor only
  where nothing else checks the business, and measure what it removes
  before keeping it. Was: a store sweep kept only apps with 200+ ratings in
  a country as the sign of real users, while the business check behind it
  already removed solo developers and foreign sellers. With the floor
  dropped, one country alone gave more than all the countries together had
  given with it, and the business check still cleared the noise.
- **Who owns the company is its own question.** When the portrait leaves
  out subsidiaries of foreign groups, listed companies or state-owned ones,
  a judge reading the whole portrait at once lets them through: it weighs
  what the company does and how big it is, and the owner is one line among
  many. Was: after the judge, a random sample of companies was read by eye and
  some belonged to a foreign group, a listed parent or a state body. Now: ask
  the model one question per company - independent, part of a group,
  listed, state, or unknown, and whether it actually knows - and read every
  answer other than "independent" by eye before the list goes out. A
  company owned by an investment fund with no corporate parent above it
  stays: it still buys for itself. Was, again: a judge given a portrait
  that named listed companies and foreign groups' subsidiaries as excluded
  still kept many of them, a sizeable share of the list.
- **An app found by the company's name is not yet the company's app.**
  When the list stands on "the company has its own app" and the app was
  matched by name - a store search, a seller or developer whose name
  contains the company's - check the owner before any text names the app:
  the domain of the seller's or developer's website (an App Store lookup
  returns it, a Google Play app page gives the developer's site and
  e-mail) against the company's own website. A judge cannot catch this: it
  sees the app's title, not its owner. Was: a sizeable share of the people
  the judge kept stood on someone else's app - a short name inside a longer one with
  no word boundary, an acronym inside a grocery brand, namesakes in other
  countries. The first line of the message names the app, so each of them
  would have opened on a fact that is false. Now: the owner check is a step
  of the list, and a row with no app proven to be the company's leaves the
  list.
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
| lead-finder | the rules, the form check, the probe, the collection | no (hand the portrait and the filters over to search by hand) |

**Early access.** Lead Finder is in early access. When any call answers
with the `early_access` error, do not retry and do not work around it: ask
the user who they need to find and which email to reply to, call
`request_early_access` with that, and tell them the Grinfi team prices the
request and replies within one business day. Then continue by hand as
below, if they want the list now.

Without Lead Finder, say in three lines what it does at this step and how
to connect it: `/mcp`, `lead-finder`, "Authenticate", their email, the
link from the mail - it works for an existing account; without one, use
the early-access request above. Then
continue by hand: the same portrait as filters - titles, countries,
headcount bands, industry names as LinkedIn spells them, the founding year
checked on each company page by the user, freelancers dropped by headline
- as a Sales Navigator recipe, imported through Grinfi's
`import_sn_dynamic_search`. Say what the hand path loses, in one line:
nobody has read the profiles against the portrait, and the company checks
happen after the invite instead of before.

By hand, a company goes into the filter as the company, not as a word:
pick it from LinkedIn's own suggestions, which point at its page. A typed
name is a text match. Before: five companies with common-word names typed
in found tens of thousands of people, and almost none worked at one of them; picked as
companies, a few hundred, and every row that showed its company was right. Schools in a people search are text matches too, and one common-word
name spoils the whole batch. Before: a batch of universities of one
country, many of them with no city or country in the name ("University of
Management Education", "International University of Economics and
Humanities"), returned only a few people per page from that country; one such name
alone returned none from it, half of them from one American university. The
same places with only the specific names returned only people from that country at every
batch size - the size was never the problem. Keep a school
only when the people it returns show that school in their education, and
keep the country link in the portrait the profiles are read against, so a
broken filter cannot pass strangers through. A country
on a company search means an office there, not the head office: of the
software companies found "in Germany", only a few were headquartered there. Check
the head office on each page, or add the country's legal form (GmbH, Ltd)
to the search words.

A recipe sent to someone else as a link carries the whole filter set in
the address. Before: a recap planned three searches as links, and one of
them alone ran over three times Telegram's limit of 4,096 characters
per message. Drop `sessionId` and `recentSearchParam`, which belong to
your account, shorten the rest, and check the short link leads back to the
full address. Send one worked example and let them adapt it for the other
segments.

## What you need before the first step

Read `business/icp.md` and the strategist's segment brief. The strategist
decides where a list comes from; run this skill when the answer is "build
it from a portrait". No brief yet: write a one-block brief yourself
before the batch - segment, anchor, capacity, source - and put it into
`business/icp.md`. Never make the user wait for a brief they did not ask
for.

This is the right source when the list does not exist yet: titles at
companies of a size, country, industry or age; a company that must be
verified before anyone is bought; people who studied in one country and
live in another; owners of local businesses. It is the wrong source when
the people are already reachable warm - reactions to a post on the topic,
the user's own network - which is a Grinfi import, free and warmer.

A saved Sales Navigator search the user already trusts can be imported
directly, but nobody has read those profiles against a portrait; here
every one of them is read.

A file the user already holds - a company-registry extract, a CRM export -
is worth matching to LinkedIn before anyone new is bought, and its emails
are weaker than they look. Before: in one state's registry extract of a few
thousand companies, many of the emails were shared mailboxes (info@, office@), and
where LinkedIn found the person behind a named email, close to half were not company
officers at all - lawyers, paralegals, filing agents, staff. Match the
officers by name: with the company, or with the country they live in when
the company is a holding LLC that nobody lists on LinkedIn. Then mark whose
mailbox each row really holds before anyone writes to it.

Confirm the person through the company they work at now, not through the
words around them. Before: taking a profile because a small brand's name
appeared in the search result got half of a small sample of shops wrong -
a counselling practice sharing the shop's name, a bigger company with the
same word, a namesake of a brand named after a person. After: read the
profile, open the company of the current position, and take the person only
when that company's site is the brand's site - the whole domain with its
ending, because brand.com and brand.co are two companies. A name alone is
trusted only for a small shop in the same country with no site saying
otherwise.

**The companies-first route stands on the company having a page on
LinkedIn.** Say this before the probe, not after it comes back thin: a
freshly registered company of one or two people often has no page at all,
and a route that starts from companies cannot see what is not there. It
is the same failure that makes restaurants and clinics unfindable this
way. When the segment is that young and that small, tell the user the
probe is measuring whether the segment exists at all, not only what it
costs, and that the draft names its exact cap before anything runs.

**When the portrait sets a company condition, the search starts from the
companies.** Size, industry, "not a vendor of X" are read on the company
page; a people-first search pays for every person found and learns the
company's size only afterwards. Put the country on the company, not on the
person, so the size and the industry are checked before anyone is bought.
Was: a people-first search for heads of IT at large companies bought many
times more people than it kept, because most worked at small firms or at
IT vendors. Now: the companies of the right size and industry first, their
head of IT second, the job-change check last, with a probe of 20-30 rows
before the volume.

**A size bound on a band's edge starts at the next band.** «From 1,000»
means 1,001+. Taking LinkedIn's whole 501-1,000 band for the one value on
its edge doubles the pool with companies the brief excludes.

## Step 0. Get the rules from the server

Call `get_brief_rules` at the start of every list, every time. It returns
the rules for turning the user's words into the form, the blank form, and
`rulesVersion`, which goes into the form: a form without the current
version comes back as a question, not a collection. Follow the rules as
served. Never fill the form from memory of a previous session.

## Step 1. Ask everything in one batch

One numbered message, a proposed answer after each question, so the user
can say "yes to all" or fix one line. Take the proposals from
`business/icp.md` and the user's own words, nowhere else.

1. **Who we take** - the role and the company type.
2. **Who we do not take** - only with a sign visible in a profile: the
   headline says freelancer, the company page says franchise. A wish with
   no visible sign is left out, and the user is told why.
3. **The grey zone** - one rule for half-matches. "A creative agency whose
   page also offers marketing services: take. A page with no services for
   clients: leave out."

   **Read the approved messages before the grey zone, never after.** Any
   claim a message makes about the reader ("I see your fund invests in
   X", "you back startups in Y") becomes a hard condition of the list,
   and the grey zone cannot take anyone that claim would be untrue about.
   A segment the sequence has no variant for stays out of the order until
   it gets one. Was: a list plan for investors let in generalist funds
   and angels with no stated sector "if early-stage", and added
   ecosystem and grant leads with no portfolio, while the approved first
   message told every fund it invests in the sector and asked about its
   portfolio. Now: the sector must be stated on the fund or the profile,
   and roles without a portfolio wait for their own version.
4. **Company facts** - size as numbers from-to, founded no later than
   (only if the user named a year; propose none), countries, industries,
   product or services or any. Take industry names from `find_industries`
   and show them to the user before they go into the form: LinkedIn
   filters by its own list, and a home-made wording finds nothing.

   Keep these facts out of the words of step 1. They are checked on the
   company; the person's verdict is read from a profile, and a profile
   does not show headcount. Before: with "a company of 20-300 people" in
   the portrait of the person, the same judge agreed with itself on only
   about two thirds of the profiles and rejected most for "size unknown".

   **The founding year has one boundary and it is a year.** The form takes
   "founded no later than <year>" and nothing else: no lower bound, no
   months. A user who asks for "registered 3 to 12 months ago" is asking
   for something that is not a filter. Say so before they picture one:
   the window goes into the portrait instead, the judge applies it after
   the company page is read, and they pay only for the people who matched
   - so nothing wrong is delivered, but each delivered lead costs more
   than a filtered one would. For founder titles the search leans on how
   long the person has been at the company, which for a founder is the
   company's age; companies registered right at the edge of the year can
   fall out of that, and `foundedMode: "exact"` checks the page only,
   dearer. Let them choose, in plain words, before the probe.
5. **Person facts** - titles as LinkedIn writes them, in English, several
   variants; countries; languages.
6. **Whose country** - where the person lives, or where the company is.
   This picks the route: companies of a certain type put the country on
   the company; the place of residence mattering in itself puts it on the
   person.
7. **What counts as a lead** - a profile with a title, or an email as well
   (a separate paid step).
8. **Volumes** - maximum leads in total, per company (always ask; propose
   one for founder and owner lists), maximum companies (leave empty
   unless the user has a number).

Never ask about budget. The probe names the price.

Add nothing of your own. A different role, a second industry, a wider
band: each is a line in the batch - "I suggest adding X because Y, yes or
no?" - never a silent entry in the form. Spellings of one word are not
additions: Owner and Co-owner, Founder and Co-founder go in together. CEO
and Managing Director are hired roles and go in only as a question.

An exclusion sign is the user's word and its translations into the
languages of the countries in the form - "freelancer, freelance,
autónomo" - not a family of synonyms: "independent" also matches an
independent agency of forty people.

## Step 2. Fill the form and check it

`check_brief`, and again until `ok` is true. It returns four things, each
with a place in the conversation:

- **questions** go back to the user in plain words. Two of them are
  trade-offs, not errors. Headcount that does not match LinkedIn's bands:
  exact numbers and dearer, or bands and cheaper - the answer carries the
  share that would be thrown away, so say it. A condition the data cannot
  verify - headcount growth, funding, what people post, revenue: say it
  cannot be filtered, drop it from the form, and keep it out of the copy
  too, because a message standing on "I see you are growing" that nobody
  verified is an invented fact.
- **notes** say which route was chosen and why, and how the founded year
  is checked. One line each to the user.
- **icp** is the judge's portrait. Show it: every profile will be read
  against exactly this.
- **memory** is similar past runs, when there are any: the share that fit,
  the filters, the route. Use it to tune the form, never as a price.
  Relay `memory.sourceFacts` in the user's language; where they differ
  from the rules on the shape of the request, the rules win.

## Step 3. Draft, portrait, search words

`create_request` with the checked form creates a draft and spends nothing.
Show the user three things from the answer: the portrait, the filters, and
the request's `search` field - the titles and niche words per country in
the local language. The user says who they need; the translation and the
synonyms are the tool's job. The tool may also add roles you deliberately
left out: read the words back and name what it added. Wrong words mean a
wrong form - fix the form, not the words.

One request covers every country in the form. Never split by country, and
never script against the API: the tools are the interface.

The same portrait again later - other countries, a bigger limit - is
`create_request` with `priceFromRequestId` of the finished probe. No new
probe; the price carries over.

## Step 4. Money: two gates, exact numbers, no forecasts

There is no price per lead before the probe. Never turn another run's
price into an estimate for this one. The honest sentence is "it depends on
how many of the bought profiles match, and the probe tells us". The probe
itself never costs more than the cap the draft shows, and the cap is the
expectation times three, because a probe searches blind and can miss by
that much. Do not name any amount before the draft exists: it carries
`expectedProbeEur` and `capEur`, and those two are the only numbers to
say. Before the draft,
the money line is "money moving now: none".

**Gate 1, the probe.** The draft carries `expectedProbeEur`, the likely
charge, and `capEur`, the most it can take; the unused reserve comes back.
Say both, then get an explicit yes to the cap before calling anything.

**Do not predict how the money will be taken.** A draft always carries
`approval: null` - that is not agent mode, it only means no approval
was asked for yet. Which mode the workspace is in shows on the answer to
`confirm_request` and nowhere earlier, so never tell the user "an
approval email will come" or "it starts right away" before you have made
that call. Say what is true at that point: you need their yes to the
exact cap, and you will tell them what happens next the moment you know.

After the yes: `confirm_request` with `approvedCapEur` equal to `capEur`
exactly as shown - a different number is refused and nothing is spent.
Then read the answer. **It came back with `approval.emailedTo`** - link
mode, the default: nothing has been spent and the step has not started.
The workspace owner got an email with the approval link at that
(masked) address; you never see the link. Tell the user to check that
inbox, that the page shows the portrait, the words and the amount, and
until when it is valid (`approval.expiresAt`). If `approval.emailed` is
false, the email did not go out: the owner confirms in the cabinet
instead. The request stays a draft until they confirm; when they say
they did, `get_request`. **It came back with `approval: null`** - agent
mode: the money moved on that call, so say what was spent, not what will
be.

The probe takes one sample of up to 25 people for the whole request - not
one per country - has the judge read it, and names the price. It hands over no leads and does not say how many it found.
A priced request comes back with a range: a lower and an upper price, and how many more it can find
for the balance. A stopped one means fewer than five matched - no price,
no charge: narrow the form with the user (niche words, an industry, one
title less, one country less) and probe again. An empty probe opens a
case with the team by itself; tell the user. The field names are in
`reference/products.md` under Lead Finder.

**Gate 2, the collection.** The range in one sentence: charged by actual
cost inside it, never below the probe's price, never above the maximum,
only for people who matched. Where the balance covers only part of it,
`create_topup` returns a card payment link in whole euros, and
the user pays it themselves. Then `continue_request`, after an explicit
yes to the maximum and carrying exactly that number. Link mode returns an
approval link again.

A run that stops with `price_up` delivered what it had at the old range
and is `PRICED` again with a new one: say how many arrived and what a lead
costs from here, and continue only after a new yes.

## Step 5. Deliver and hand over

`list_leads` returns the matched people with the fields the strategist
asked for, and a places-route run also returns venues through
`list_places`, with phone, website, address and rating.

Into Grinfi: the `import_leads` guide first, one list per segment, then
`upload_csv` and `import_leads_from_file`. Anchor and tier as tags, the
request id in a custom field, so a campaign can be traced back to its
list. Check stoplists and open conversations before enrolling anyone.

**When a collection keeps finding people already in the base, that is not
the end of it.**
1. Collect everyone who matches, and turn off the check that skips people
   already in the base.
2. Deliver them all into the collection's own list, moving the ones you
   already had in, with fresh fields.
3. Sort that list by conversation history:
   - nobody wrote to them, or the last message is months old: they go into
     the sequence;
   - they are in a running sequence, or a conversation is under way: leave
     them where they are.

Was: a probe found mostly people already in the base. The search
stopped on "almost all known" and the next step was planned as a new source.
The person we work for answered that repeats are not a stop: they move to the
new list and their threads are read. Now: the base sorted by its threads is
part of the result, not a reason to stop.

**Check every list for competitors before it goes into a flow, and engager
lists first of all.** People who react to or comment on posts about tools in
the user's own category are where the vendors of those tools gather: they
comment to plug their own product. The fit judge reads "founder, LinkedIn,
outbound" as a buyer. So before launch, two checks on the whole list: each
person's company against the company stoplist the workspace already holds,
and a separate pass over title, headline, company and the comment itself with
one question - does this company sell what the user sells? Read the hits by
eye before acting: the pass also flags agencies that run outreach for
clients, and those are buyers. Was: a list of people who engaged with posts
about an outreach tool went into a sequence with only the fit judge applied.
A vendor's founder got the pitch and the person we work for noticed it in
the inbox. The pass afterwards found a small share of the list were vendors, and
some of their companies were already on the stoplist. Now: the competitor
check is a launch step, like the dedupe.

**A competitor found in a list goes into the company stoplist, not just out
of the flow.** Competitors are companies that sell what the user sells.
Agencies that use the same tools to run outreach for clients are buyers,
not competitors. Put the competitor on the company stoplist with the
company's LinkedIn id and its domain where you have them. A generic name
like "Unify" goes in by domain only, or the name blocks unrelated companies
too. Was: several competitors were taken off a running flow one by one and
stayed in the base, so the next wave from the same list would have brought
them back. Now: a company in the stoplist drops out of every flow and every
future wave at once.

**Say how many people per company the list holds; at one, recommend about
three.** A company-level list built with one decision maker per company is
handed over with that said in the delivery message, a recommendation of
about three per company on average for outreach, and an offer to add them
at the same companies or to collect new companies instead, whichever the
user picks. Was: a competitor-users list went out with one person per
company and nothing said about it; the person we work for asked for the
count and the recommendation in the message itself, because one contact
per company leaves the outreach exposed when that one person is silent or
has left. Now: the people-per-company count and the offer to add more are
part of every delivery of a company-level list.

Without Grinfi, the request's CSV export has the same columns: hand it to
the user.

Write the segment into `business/icp.md` - route, filters, search words,
price range, how many were delivered - and the step into
`business/plan.md`.

```
LIST BRIEF - <segment name>
Route: <people / companies / places> - <why, one line>
Portrait: <the judge's icp, as returned>
Take / do not take / grey zone: <as the user confirmed>
Filters: <size, year, countries, industries, kind, titles>
Search words: <per country, as the tool picked them>
Volumes: <max leads, per company, max companies>
Probe: <expectedProbeEur / capEur> -> <price range, up to N for the balance>
Delivered: <N matched, list "<name>" in Grinfi / CSV>
Next: <sequence-architect and copywriter, anchor <A/B/C>>
```

## When the ask does not fit

A signal the form has no field for, a source that does not exist, a fact
the data cannot verify that the user insists on, or an empty probe:
`escalate_request` opens a case with the Grinfi team, by the rule in
`CLAUDE.md`. Show the user exactly what goes out first and wait for a
yes. Later, `get_case` carries the answer, and a finished collection it
points at can be read with `list_leads`.

## How it sounds in the chat

**Before the probe.**

> Bad: "Should be a few cents a lead, so a few dozen euros for a
> thousand."
>
> Good: "I cannot price this yet. It depends on how many of the bought
> profiles actually match, and that is what the probe measures. The probe
> itself never goes over the cap on the draft, which I show you first,
> the unused part comes back, and it gives
> us the real price per lead before we buy anyone."

**When the user wants a filter LinkedIn does not have.**

> Good: "Revenue is not something we can filter on - LinkedIn does not
> carry it, and what other sources call revenue is usually worked out
> from headcount, so we would be filtering on a guess. Two options: we drop
> it and judge by headcount instead, or I send this to the Grinfi team to
> check by hand. It also means the messages cannot mention revenue: we
> would not have verified it."

**In agent mode, where the yes spends directly.**

> Good: "This workspace has no confirmation page, so my own call takes
> the money and no link will come to you. The cap is the number on the
> draft. Say yes to that number and I run the probe."

## What not to do

- **Do not confirm or continue without the exact number the user saw.** A
  different number is refused by the server, and a number they did not see
  is not a yes.
- **Do not quote a price before the probe**, and never another run's price
  as this one's. The share that matches is what sets the price, and it
  changes with every portrait.
- **Do not add a title, an industry, a country or a limit the user did not
  confirm.** They are paying per matched person; an addition you made
  silently is money they did not agree to spend.
- **Do not put a condition the data cannot verify into the form, or into
  the copy.**
- **Do not split one portrait into per-country requests, and do not script
  the API.**
- **Do not promise the team anything beyond the sentence the case tool
  returns.**

## Building a list by hand: four traps measured on real rows

When a list is built outside the products - straight from a data provider's
API - these four decide whether it is a list or a pile.

A website guessed from a company name is checked against the person
before anything is said about that site. Two companies share a name more
often than it seems. Was: a store check on a client's list opened the
site of a consumer brand, while the person on the list worked at a fund
with the same name; the finding nearly went into the client's examples.
Now: the domain comes from the person's company page, or the guess is
matched to the person's role and industry first.

1. **Find people by the company's PAGE, never by its name.** A name search
   returns a company of the same name in another country, and the rows look
   perfect until someone checks. Measured: of the rows matched by company
   name, about a third were people at an unrelated firm abroad; the same companies
   matched by page gave none. A provider field you expected and did not get
   (the page link under a different key) silently turns the call into a name
   search, so read one raw response before trusting a field name, and drop a
   company that has no page link rather than falling back.
2. **A country in the provider's answer may be an echo of your filter.** Ask
   for one country and some providers stamp it on every row, including a firm
   whose city, domain and phone all say somewhere else. Check the city, the
   domain and the phone instead of the country field.
3. **Collect the industries that were agreed, not the ones that search well.**
   A list of the seller's own peers is not an audience, however clean it is.
   Re-read what was promised in writing before the first call.
4. **Give every segment a quota.** Filling to a round number in whatever order
   the provider returned gives you the first segment and nothing of the rest.

And after all four: **check each person's profile live before delivery.** It
costs a fraction of a percent of the collection and it is the only thing that
tells "they changed jobs" apart from "this was never their company".

**A sample sent to a prospect carries a proof sentence for every fact.**
Person, title, company, amount, date, city, headcount: each one is on a page
someone opened, and the sentence that says it is copied next to the row. A
fact without its sentence is cut, not rounded. Two traps did it in one batch:
a helper's location field holds the PERSON's city, and it was written as the
company's (an investment bank and a neobank both moved to the city one
employee lives in); and a team size no source stated was added to make a line
read better. Sources that disagree on a number mean the number stays out.
Before the search, open the prospect's own site: a services page often says in
plain words who is not a fit, and examples from exactly that group were sent
once because nobody looked.

## Buy the pool in chunks, and collect by the filter's own bands

Three rules measured on two hand-built lists, where the cost per
delivered row came out several times what it should be. All
three are about the pool, not about the copy.

**Buy companies in chunks sized to the quota that is left, never a pool held
in reserve.** One run bought several hundred companies in a single pass and
delivered far fewer rows: most paid rows were thrown away, and that waste was
half the cost of the whole list. Decide how many rows each segment needs, multiply by about 2.5 for
the rejects and the skew, buy that many, and stop buying the moment a segment
is full. A provider that charges per returned row charges for the pool you
never opened.

**A headcount range the provider does not have as a filter is collected wide,
then counted.** Most people-data providers filter headcount in bands, not by
exact number. Asked for a range that sits inside a band, you may ask the
client once whether the exact range matters; by default collect with the bands
the filter actually has, then count how many of the delivered rows fall inside
the client's range and say it plainly: the wide list costs this, the strict
range is several times dearer per row. One run checked the exact range
only after buying, paid for hundreds of companies, kept a few dozen, and the row came
out several times dearer than the same route run wide.

**Two clients with overlapping portraits are one collection.** Same country,
same size band, same kind of decision maker, overlapping industries: build one
pool, give each client their own volume and their own finishing pass. Two
separate runs on the same market in one day paid twice for the industry they
shared.

## Words only where the source has no filter

Before the first paid page, write out what the client asked for, point by
point, and for each point check whether the source has a filter: country,
industry by id, headcount, job title, excluded job titles, tenure in the role,
recently changed jobs. Set those as filters. Then use words, regexes and a
model for the part that has no filter: the shade of the offer, the client's own
competitors, the stoplist, whatever is only visible in a description.

A filter applies before the page is paid for; words apply after. One run
asked for white-collar businesses only and sifted the industry with a regex
over the company description, keeping a row or two out of every paid page -
while the taxonomy had a ready-made "Professional Services"
branch, which is what the client had described in words.

Industry is the usual trap, because most sources filter it by id and not by
name: a free-text industry quietly becomes a full-text search and overrides
the other filters. Measured: the word "accounting" with the country set to the
United Kingdom returned a company in Kabul. Look the industry up in the
taxonomy, take the id, and read the hierarchy while you are there - a parent
branch often states the client's vague wording better than any list of words.

Niche words in a company search are the most expensive mistake of all, because
every company the words drag in is paid for before anyone checks it. Measured
on one niche (online gambling in two countries): a company search by niche
words cost many times more per clean decision maker than a people search
with the niche's industry id plus an AI check. The words pulled in auditors,
hotels and a professional institute, and the company card was paid on each of
them. If the niche has an industry id, use the industry id. If it has none
(crypto, for example), build the company list from a public register of
licensed firms - a national or EU register of crypto-asset service providers,
a gaming licence list - then drop the firms that hold the licence only as a
side line (brokers, banks), then look for the people. Never words. Get the
route approved before the first paid call, not after the bill.

People who left a country - a diaspora, "expats from X living anywhere" - are
found by where they studied, not where they live: the school filter plus an
exclusion of the home country. A school dictionary is often missing whole
countries, and a list of named universities misses most people. Where the
source matches schools by part of the name, a few dozen city and university
words of the home countries (the capital, the big cities, the best-known
universities) reach far more people than any list of full names. Then cut on
the free fields before any paid check: the home country written in its own
language slips past the location exclusion.
