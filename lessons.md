# Lessons

What I have learned about my English, grouped by kind. Each entry is a rule with
a made-up example — short enough to reread in full.

## Articles

### `a` or `an` follows the sound, not the letter

`an` goes before a vowel *sound*. A word starting with a vowel letter can begin
with a consonant sound, and the other way round.

- ✗ an mobile app, a hour, an user, an human error
- ✓ a mobile app, an hour, a user, a human error

`user`, `unit`, `one-off` and `European` start with a `y`/`w` sound, so they take
`a`. Initialisms follow how the letter is said: `an SQL query`, `an HTTP header`,
`a URL`.

`h` cuts both ways, and the silent list is the short one. Only `hour`, `honest`,
`heir` and their relatives take `an`; every `h` that is actually pronounced takes
`a` — `a human`, `a hotel`, `a history lesson`, `a hybrid`. A written vowel after
the `h` is not the test.

### A singular countable noun needs an article

Korean has no articles, so they are the easiest thing to drop. Almost every
singular countable noun needs `a`, `an`, `the`, or a possessive in front of it.

- ✗ Send me report before meeting.
- ✓ Send me the report before the meeting.

Use `the` when the listener can identify which one — because it is the only one,
or was already mentioned, or is fixed by the context. Use `a`/`an` when it is one
of several and it does not matter which.

- ✗ Redis is default cache.
- ✓ Redis is the default cache. — the only default there is
- ✗ Pick different font.
- ✓ Pick a different font. — any one will do

Plurals and uncountable nouns are the exception, but only when they mean *any*
or *in general*: *Send me reports* asks for reports of any kind. Once the
listener knows which ones you mean, `the` comes back, and a plural possessive is
no different.

- ✗ The handbook should list teachers' phone numbers. — this school's teachers
- ✓ The handbook should list the teachers' phone numbers.

An `-ing` noun can be either. As an activity it is uncountable: *painting calms
me*. As the thing that comes out of the activity, it is countable and needs the
article.

- ✗ The architect sent us detailed drawing of the kitchen.
- ✓ The architect sent us a detailed drawing of the kitchen. — a sheet of paper
- ✓ Technical drawing is taught in the second year. — the activity

A noun followed by its number is another exception. The number makes it a name,
and a name takes no article. An ordinal in front works the other way round and
does take `the`.

- ✗ The bus leaves from the gate 3.
- ✓ The bus leaves from gate 3. / The bus leaves from the third gate.
- ✓ The answer is on page 12, in chapter 2.

Headline style is the one place articles drop out: commit subjects, ticket
titles, button labels, headlines. A message to a person is ordinary prose, so
the article comes back even when the request copies a commit subject's wording.

- ✓ `Add login button` — as a commit subject
- ✗ Please add login button.
- ✓ Please add a login button.

### Some names still take `the`

Most proper nouns take no article — `Korea`, `Slack`, `Kubernetes`. The exception
is a name for the single thing of its kind rather than a brand: it keeps `the`.

- ✗ The firmware is downloaded over Internet.
- ✓ The firmware is downloaded over the Internet.
- ✗ Web changed how software is distributed.
- ✓ The Web changed how software is distributed.

The same goes for `the cloud`, `the Moon`, `the Pacific`, `the Netherlands`. A
capital letter is not a licence to drop the article.

One catch: when `internet` means connectivity rather than the network itself, it
is an uncountable mass noun, lowercase and with no article — *the café has no
internet*.

### `the` + singular is the normal way to name a kind of thing in general

When a singular noun stands for a whole class rather than one specimen, English
prefers `the`. This is strongest for body parts and organs, species, and
instruments. `a` is not ungrammatical, but it shifts the reading to "some one
example", which is rarely what a general statement means.

- ✗ The exhibit shows how a human ear turns vibration into sound.
- ✓ The exhibit shows how the human ear turns vibration into sound.
- ✗ She has played a cello since she was nine.
- ✓ She has played the cello since she was nine.

A bare plural is the other generic form and is often the most natural of the
three: *human ears turn vibration into sound*. Keep `a` for when you really do
mean any single instance — *if a rib breaks, it usually heals on its own*.

Parts that come as a set on one body keep `the` in the plural too, and in a list
one `the` in front is enough for every item.

- ✗ Smoke irritates eyes, nose and throat.
- ✓ Smoke irritates the eyes, nose and throat.

### A stage of the software process takes no article: `in CI`, `in production`

`CI`, `production`, `staging`, `review` and `development` used as the place
where work happens are treated like `at school` or `in bed`: no article.

- ✗ The flaky test passes locally but fails in the CI.
- ✓ The flaky test passes locally but fails in CI.
- ✗ The fix has been running in the production for a week.
- ✓ The fix has been running in production for a week.

The article comes back with a noun that names one specific thing: *the CI run
for that commit*, *the production database*, *the staging server*.

### `all` goes straight before a number, with no `the`: `all four`

`all` takes `the` before a plural noun: *all the windows*. With a number in
between, or a number alone, `the` drops out.

- ✗ She watered all the four plants.
- ✓ She watered all four plants. / She watered all the plants.
- ✗ There were six cakes, and the children ate all the six.
- ✓ There were six cakes, and the children ate all six.

To say which group you mean, put `of` after the number: *all four of the
plants*, *all four of my plants*. For two, the word is `both`, again with no
`the`: *both plants*.

### `On second thought` is a fixed phrase with no article

The idiom for changing your mind is `on second thought` (British English also
says `on second thoughts`). Adding `a` breaks the fixed phrase.

- ✗ On a second thought, let's take the train instead.
- ✓ On second thought, let's take the train instead.

## Verb forms

### Third person singular takes `-s`

The `-s` goes on the verb when the subject is `he`, `she`, `it`, or any single
thing — even when a long phrase separates them.

- ✗ The script run every hour, and the cache expire after a day.
- ✓ The script runs every hour, and the cache expires after a day.
- ✗ The list of failed jobs get longer every day.
- ✓ The list of failed jobs gets longer every day. — the subject is *list*, not *jobs*

A modal (`can`, `should`, `will`, `must`, `may`) takes the `-s` away: the verb
after it is always the bare form, whatever the subject. `also` or another adverb
in between changes nothing.

- ✗ The app should also supports offline mode.
- ✓ The app should also support offline mode.
- ✗ She can speaks three languages.
- ✓ She can speak three languages.

### Intransitive verbs have no passive

Some verbs describe something the subject simply does, with nothing done to it.
They cannot take `be` + past participle, however natural the passive feels.

- ✗ The coupon has been expired.
- ✓ The coupon has expired.
- ✗ An error was occurred during the upload.
- ✓ An error occurred during the upload.

The common ones: `expire`, `occur`, `happen`, `arrive`, `appear`, `disappear`,
`remain`, `rise`, `result`, `consist`.

### Noun and verb forms are different words

English often changes the spelling between the noun and the verb, and using one
where the other belongs is a grammar error, not a typo. It goes both ways.

- ✗ Please response by Friday.
- ✓ Please respond by Friday. — the noun is *a response*
- ✗ Pack your belongs before checkout.
- ✓ Pack your belongings before checkout. — *belong* is only a verb

The pairs worth memorizing: advice / advise, belief / believe, choice / choose,
loss / lose, proof / prove, success / succeed, breath / breathe, belongings /
belong.

### Some verbs take a person as their object, not a thing

`guide`, `tell`, `inform`, `advise`, `remind`, and `teach` act on a person. What
that person receives goes in a second slot, or in a `that`-clause.

- ✗ I followed all you guided.
- ✓ I followed all your guidance.
- ✓ I did everything you told me to.
- ✗ He informed the deadline.
- ✓ He informed me of the deadline.

### A transitive verb keeps its object, even when the context makes it obvious

Korean drops an object the listener can work out; English keeps it, usually as a
pronoun. `access`, `use`, `enter`, `install`, `update` and `support` need
something after them. If no object fits, switch to a verb that needs none.
The same goes for a verb ending in a preposition — `talk about`, `look at`,
`wait for`: the preposition needs its object unless a question word (`what`,
`who`) has moved to the front to fill that slot.

- ✗ Users who access through the mobile app see the old menu.
- ✓ Users who access it through the mobile app see the old menu.
- ✓ Users who sign in through the mobile app see the old menu.
- ✗ After you install, restart the editor.
- ✓ After you install it, restart the editor.
- ✗ Why is she worried about?
- ✓ Why is she worried about it?
- ✓ What is she worried about?

## Tense

### The present perfect means it is still true

`has been` describes a state that reaches the present moment. For a state that
has already ended, use the simple past — or the past perfect if you are placing
it before some other past point.

- ✗ The server has been down. I restarted it a minute ago.
- ✓ The server was down. I restarted it a minute ago. — it is up now
- ✓ The server has been down since this morning. — it is still down

`had been` is for a state that ended before another past event: *the server had
been down for an hour before anyone noticed*.

For the same reason the present perfect refuses a definite past time. `yesterday`,
`at three`, `last week`, and the question word `when` all point at a finished
moment, so the verb must be simple past.

- ✗ When has the policy changed?
- ✓ When did the policy change?
- ✗ The build has failed yesterday.
- ✓ The build failed yesterday.
- ✓ The build has failed three times this week. — the week is not over

The other side of the same rule: `lately` and `recently`, describing a stretch
of time that runs up to now, want the present perfect, not the simple present.

- ✗ The tests don't pass lately.
- ✓ The tests haven't been passing lately.
- ✓ The tests haven't passed lately.

`yet` belongs here too: it asks about something still not done as of now, so it
wants the present perfect, and in a question it usually wants the negative.

- ✗ Why is the ticket closed yet?
- ✓ Why hasn't the ticket been closed yet?
- ✓ Has the ticket been closed yet? — a neutral check, no complaint

### `used to` says the habit has stopped

`used to` marks a past habit that is over. Using it for something still true, or
for a single recent inconsistency, says the opposite of what is meant.

- ✗ He used to review my pull requests. — implies he no longer does
- ✓ He always reviews my pull requests. — the habit continues
- ✓ He used to review my pull requests, but now someone else does.

For a habit that is still in force, use the simple present with `always`,
`usually`, or `normally`. To point at one departure from it, name the departure:
*you normally do X — why not this time?*

### The simple present says what a thing does; the progressive, what it is doing now

A clause describing what something characteristically or permanently does takes
the simple present. `is -ing` narrows it to this moment, so using it for a fixed
property makes a permanent trait sound like a passing state.

- ✗ I want a badge that is showing the number of unread messages.
- ✓ I want a badge that shows the number of unread messages. — that is its job
- ✗ The lamp has a handle that is folding flat.
- ✓ The lamp has a handle that folds flat.

Keep the progressive when the point really is "right now", and the contrast
survives: *the badge shows unread messages, but it is showing an old count at
the moment.*

### A past expectation looks forward with `would`, or with `expect X to`

After a past `expected` or `hoped`, the `that` clause looks forward from a
moment that is already over, so its verb takes `would`. A bare present tense
there reads as a general fact rather than as what was expected. With `expect`,
the shorter and more natural form is an object plus a `to`-infinitive.

- ✗ We expected that the new oven bakes faster.
- ✓ We expected that the new oven would bake faster.
- ✓ We expected the new oven to bake faster.

`hope` has no object-plus-infinitive form, so it keeps the clause: *we hoped
(that) the rain would stop*, not *we hoped the rain to stop*.

### A plain present states a fact and `could` only suggests; to ask for a change, use `should` or `have`

A simple present sentence about a program or a character says that it already
behaves that way. When you are describing how you want it to behave, the reader
cannot tell the wish from a report, and may think nothing needs doing. `could`
goes wrong the other way: it offers an idea that the reader is free to drop.

- ✗ The shopkeeper also sells umbrellas. *(meant as a request)*
- ✗ The shopkeeper could also sell umbrellas. *(meant as a requirement)*
- ✓ The shopkeeper should also sell umbrellas.
- ✓ Have the shopkeeper sell umbrellas too.

Every wish in the sentence needs it, not only the first: *the umbrellas should be
blue, and they should fold flat*, not *and they fold flat*.

## Word order and modifiers

### A superlative goes in front of the whole noun phrase

`latest`, `newest`, `best` modify the head noun, so they come before the other
words that describe it — not immediately before the head.

- ✗ Install the Python latest version.
- ✓ Install the latest Python version.
- ✓ Install the latest version of Python. — clearest when the modifiers pile up

### Hyphenate a compound modifier before a noun

Two or more words acting as one adjective are joined with a hyphen when they sit
in front of the noun, so the reader knows they belong together.

- ✗ a logged in session, a two hour delay, a well known author
- ✓ a logged-in session, a two-hour delay, a well-known author

After the noun the hyphen disappears, because there is nothing to disambiguate:
*the session is logged in*, *the author is well known*.

### A noun used in front of another noun stays singular

When a noun works as a modifier — alone or inside a hyphenated compound — it
drops its plural, even when the meaning is plural.

- ✗ a dogs-friendly café, a three-years-old child, a shoes store
- ✓ a dog-friendly café, a three-year-old child, a shoe store

The plural returns once the noun is back in its own right: *the café welcomes
dogs*, *the child is three years old*. A few nouns keep their `-s` because the
singular means something else or does not exist: *a sales team*, *a clothes
shop*, *a news app*.

### A phrase of variety goes after the noun, with `of` or `in`

`various sizes`, `different colours` and `many kinds` are noun phrases, not
adjectives, so they cannot sit in front of another noun, and `and` cannot join
one to an adjective there. Put the phrase after the noun with `of` or `in`, or
make the variety the head noun.

- ✗ The shop sells cheaper and various sizes boxes.
- ✓ The shop sells cheaper boxes in various sizes.
- ✓ The shop sells cheaper boxes of various sizes.
- ✓ The shop sells various sizes of cheaper box.

### `again` already contains "this time"

`again` means the thing has happened one more time, so pairing it with `this
time` says the same thing twice. Drop one of them.

- ✗ Why did the build fail this time again?
- ✓ Why did the build fail again?

`this time too` is a different statement — it groups this case with others rather
than counting a repeat — and is worth using only when that grouping is the point:
*the first two builds failed, and this one failed too*.

### Keep an adverb next to the verb it modifies

An adverb pushed to the end of the sentence, past a phrase it has nothing to do
with, attaches itself to whatever it now sits beside. Put it before the trailing
phrase instead.

- ✗ Can the service restart after a crash automatically?
- ✓ Can the service restart automatically after a crash?

The first reads as though the crash is the automatic part. English binds a modifier
to the nearest candidate, so distance from the verb changes the meaning rather than
merely sounding odd.

It bites hardest when the trailing phrase is a clause with a verb of its own,
because then the stranded adverb lands beside a verb it could plausibly modify
and the wrong reading is perfectly grammatical.

- ✗ Write a guide explaining how the engine starts clearly.
- ✓ Write a clear guide explaining how the engine starts.
- ✓ Clearly explain how the engine starts. — if the adverb really modifies *explain*

Moving the adverb in front of the clause rarely helps either; turn it into an
adjective on the thing being produced, or put it before the verb it belongs to.

### `more` goes after the number, not before it

When a number says how many extra things are wanted, the number comes first and
`more` follows it. Putting `more` in front of the number is ungrammatical.

- ✗ Please order more two chairs for the meeting room.
- ✓ Please order two more chairs for the meeting room.
- ✓ Please order another two chairs for the meeting room. — same meaning

`more` does come first when no number follows it — *order more chairs*, *we need
more time*. The rule is only about the collision with a number, and it holds for
the other quantity words too: *two fewer chairs*, *three extra chairs*.

### A rate with `per` follows the number; a bare number takes no modifier

A `per` phrase says how much each one gets, and it goes after the number:
*two per family*, *$10 per person*. The hyphenated form, *per-family* or
*per-person*, is a modifier, so it needs a noun after it: *a per-family limit*.
Neither it nor an ordinary adjective such as `total` can sit on a bare number;
name what the number counts.

- ✗ The parking limit changed from total 50 to per-family 2.
- ✓ The parking limit changed from 50 in total to 2 per family.
- ✓ The total limit of 50 cars became a per-family limit of 2.

### What a thing is for takes a relative clause, not a bare `-ing` modifier

An `-ing` phrase after a noun says what that particular thing happens to be
doing. It does not state what a thing is *for*, so using it to describe a tool,
a product or a role reads as a snapshot rather than a definition.

- ✗ We need a script cleaning the logs.
- ✓ We need a script that cleans the logs.
- ✓ We need a log-cleaning script.
- ✓ We need a script to clean the logs.

The `-ing` form is right when the action really is in progress and is what picks
the thing out: *the script cleaning the logs right now is the old one*.

The `-ing` phrase also makes the noun the one doing the action. When the noun is
a setting where *someone else* acts — a game, an app, a page — use `where` or
`in which`, or the thing ends up doing the user's job.

- ✗ A quiz app naming capital cities. — the app does the naming
- ✓ A quiz app where players name capital cities.
- ✓ A quiz app in which you name each country's capital.

### A long chain of nouns reads better as a clause

English lets a noun modify the next one, but three or four in a row turn into a
puzzle: the reader has to work out which noun does what to which. It is worst
when the chain ends in a gerund or in a noun made from a verb (*-tion*, *-ment*,
*-al*), which hides the action itself. Say it as a clause instead, with the verb
back and, where it matters, who does it and when.

- ✗ Replace weekly password expiry checking with first failed login locking.
- ✓ Instead of checking passwords for expiry every week, lock the account after the first failed login.
- ✗ The new player reward announcement timing is still open.
- ✓ We still have to decide when to announce the rewards for new players.

Two nouns are fine (*a password check*); past that, unpack the chain into
*who does what, when*.

### Adjectives joined by `and` keep the same degree

When one adjective of a pair is comparative, make the other comparative too. A
mixed pair reads as if only the first word compares.

- ✗ We need a better and cheap supplier.
- ✓ We need a better and cheaper supplier.
- ✓ We need a better, cheaper supplier.

### Verbs joined by `and` in one description keep the same form

A clause that describes what you want often holds two verbs. Give both the same
plain form. Switching to `should` for the second one breaks the pair, and the
reader takes it for a separate rule.

- ✗ We want a helmet that protects the neck and should weigh very little.
- ✓ We want a helmet that protects the neck and weighs very little.

The whole description is already a requirement, so `should` adds nothing inside
it. If the second point really is a separate rule, give it its own sentence:
*It should weigh very little.*

## Prepositions

### Things are `on` a screen or a page, but `in` a document

Use `on` for a surface or a device: *on the screen*, *on a phone*, *on a laptop*,
*on a touch screen*, *on a server*. A page is a surface too: *on the settings
page*, *on a website*, *on the dashboard*. Use `in` for something enclosing: *in a
browser*, *in an app*, *in the terminal*, *in a dialog*.

- ✗ Make it work in a touch screen.
- ✓ Make it work on a touch screen.
- ✗ Show the order history in the account page.
- ✓ Show the order history on the account page.

A document or a file holds its words, so what is written there is `in` it: *in
the docs*, *in the README*, *in the manual*, *in the report*. The site or
service that hosts the documents is the surface: *on the wiki*, *on GitHub*.

- ✗ The setup steps are on the manual.
- ✓ The setup steps are in the manual.
- ✓ The manual is on the company wiki. — the site it lives on

The web and the internet are places of the same kind: `on the web`, `online`.

- ✗ The bus times are in the web.
- ✓ The bus times are on the web.

### An island is somewhere you are `on`, not `in`

An island is ground you stand on, so it takes `on`, as a beach, a farm or a
ship does: *on the island*, *on a small island*, *on the beach*. Use `in` for an
area you are enclosed by: *in the forest*, *in the town*, *in the park*.

- ✗ The kids built a treehouse in the island.
- ✓ The kids built a treehouse on the island.
- ✗ Nothing grows in that rocky island.
- ✓ Nothing grows on that rocky island.

An island that is also a country takes `in`, as any country does: *in Japan*,
*in Iceland*.

### A device that supplies the data takes `from`, not `on`

`on` puts something onto a device's surface or display. When the device is where
the data *comes from*, the preposition is `from` — or name the stream it
produces and use `in`.

- ✗ Read the temperature on the sensor every minute.
- ✓ Read the temperature from the sensor every minute.
- ✗ Count the cars on the drone.
- ✓ Count the cars in the drone's video feed.

The same device takes either one, and the choice changes the meaning: *show the
map on the tablet* paints pixels on its screen, while *read the map from the
tablet* pulls the file off it. See [Things are `on` a screen or a page] for
the display sense, and [Do not chain the same preposition] for keeping `from`
reserved for the real source.

### Do not chain the same preposition

Repeating `from` (or `of`, or `in`) down a chain makes each one look like it
attaches to the same thing. Use `in` for the containing relationship and keep
`from` for the actual source.

- ✗ Remove the logs from every server from every region.
- ✓ Remove the logs from every server in every region.
- ✗ Read every note from every folder from every account.
- ✓ Read every note in every folder in every account.

### `by` names the doer only in the passive, and an instrument only before `-ing`

`by` has two jobs and a bare noun after it satisfies neither in an active clause.

**As the doer**, it works only in the passive. In an active clause the subject
is already the doer, so a trailing `by X` has nothing left to mark and gets read
as "by means of X". When X is the party giving the order, say so with `at the
direction of`, `as instructed by`, or `under`, or turn the clause passive.

- ✗ The agent deletes old files by the scheduler.
- ✓ Old files are deleted by the scheduler. — passive, so `by` marks the doer
- ✓ The agent deletes old files as instructed by the scheduler. — active, so name the relation

The same applies to a relative clause: *sites that it blocks by the server* has
to become *sites it blocks on the server's orders*.

**As the instrument**, `by` needs a gerund, not a bare noun. The means is
`with X` or `using X`; `by` marks the *method*, so what follows it is an action.

- ✗ A tool that resizes photos by a neural network.
- ✓ A tool that resizes photos with a neural network. — `with` names the instrument
- ✓ A tool that resizes photos using a neural network. — `using` does the same
- ✓ A tool that resizes photos by upscaling them twice. — `by` + `-ing` names the method

`by hand`, `by email`, `by train` look like counterexamples but are fixed
idioms: no article, and no substituting a similar noun.

How you get or earn something is a method too, so it takes `by` + `-ing`.
`from` names a source, a thing: *points from a quiz*, but *points by solving one*.

- ✗ You win a badge from finishing the course.
- ✓ You win a badge by finishing the course.
- ✓ You win a badge from the course.

### An occasion takes `on` or `in`, not `with`

`with` names an instrument or a companion. A run, an attempt, a build, or a
release is an occasion — *when* something happened, not what it happened by means
of — so it takes `on` or `in`.

- ✗ The retry didn't help with the second attempt.
- ✓ The retry didn't help on the second attempt.
- ✗ Caching was still off with last night's build.
- ✓ Caching was still off in last night's build.

`with` returns as soon as the noun really is the means: *fix it with a retry*.

### A platform hosts the work `on`, not `as`

`as` gives a thing a role or a form — *publish it as a PDF*, *ship it as a
plugin*. The service it is hosted on is a place, not a form, so it takes `on`,
or `to` for the act of sending it there.

- ✗ Deploy the docs as Netlify.
- ✓ Deploy the docs to Netlify.
- ✓ Host the docs on Netlify.

Keep `as` for the shape the work takes: *release it as a single-page site*
describes what it is, *release it on Netlify* names where it lives.

### Comparison words take `as` or `to`, never `with`

`the same`, `similar`, `identical`, `equal` each have a fixed partner, and `with`
is not it. `with` says *accompanied by*, so it turns a comparison into a
description of two things sitting together.

- ✗ I want the same rendering quality with the mobile app.
- ✓ I want the same rendering quality as the mobile app.
- ✗ The output is similar with the old build.
- ✓ The output is similar to the old build.

`the same as`, `similar to`, `identical to`, `equal to`, `different from`. Only
`compare` takes both, with a difference in meaning: *compare X to Y* likens them,
*compare X with Y* examines them side by side.

Do not leave the partner out either. `the same` alone points back to something
already mentioned; when what it should match has not come up yet, name it.

- ✗ Print the new flyer with the same look. — the same as what?
- ✓ Print the new flyer so it looks the same as the old one.

### What you compare with needs `like`, `as` or `unlike` in front of it

A noun that something resembles, or differs from, cannot simply follow the
description: without a comparison word the sentence reads as if the noun were
being described too. Put `like` (or `unlike`, or `as … are`) before it.

- ✗ The new bridge should be steel, not wooden the old ones.
- ✓ The new bridge should be steel, not wooden like the old ones.
- ✓ Unlike the old ones, the new bridge should be steel, not wood.

When the description itself ends in `-like`, rephrase rather than writing
`-like like`: *not boxy as the earlier models were*, or *unlike the boxy earlier
models*.

### A verb takes the adverb, not the adjective: `similarly to`

`similar to` describes a noun (*a bug similar to that one*). After a verb, the
comparison says *how* something is done, so it needs the adverb `similarly`.

- ✗ The new endpoint should be cached similar to the old one.
- ✓ The new endpoint should be cached similarly to the old one.
- ✓ The new endpoint should be cached the same way as the old one.

The test: if the phrase answers *how?* about an action, use the `-ly` form.

### A noun keeps its own preposition

Many nouns are welded to one preposition, and the rest of the sentence does not
change it. `scope` takes `of`, whatever follows.

- ✗ Is recursion within the scope for beginners?
- ✓ Is recursion within the scope of the beginner course?
- ✓ Is recursion in scope for beginners? — `in scope` is a different, fixed phrase

The pairs that come up most: `the scope of`, `a reason for`, `an increase in`,
`a solution to`, `an answer to`, `the effect on`, `a demand for`, `access to`.
A fault sits inside what it is a fault of, so `a bug`, `an error` and `a typo`
take `in`:

- ✗ The crash came from a bug of the date library.
- ✓ The crash came from a bug in the date library.
Verbs behave the same way — see [A relative clause or a question keeps the verb's preposition].

### A relative clause or a question keeps the verb's preposition

When the object of a preposition becomes the head of a relative clause, the
preposition does not disappear with it — it stays behind at the end of the
clause. `work on a branch` still needs its `on` in *the branch you worked on*.

- ✗ Show me the branch you were working.
- ✓ Show me the branch you were working on.
- ✗ The library he depends is unmaintained.
- ✓ The library he depends on is unmaintained.

Formal writing may move the preposition to the front instead — *the library on
which he depends* — but it has to appear in one place or the other. Dropping it
leaves the verb looking transitive and the sentence reads as unfinished.

A question word moved to the front leaves its preposition behind the same way.
That includes the `by` of a passive when the question asks who or what did it.

- ✗ Which server did the request come?
- ✓ Which server did the request come from?
- ✗ What was the build broken?
- ✓ What was the build broken by?
- ✓ What broke the build? — usually better: in the active voice the question word is the subject, so no preposition is left over

### A booking is made `for` the people it covers, not `with` them

`with` names who is coming along. The number a reservation is sized to is what
the booking is *for* — the same `for` as in *a table for two*.

- ✗ Book a room with four people.
- ✓ Book a room for four people.
- ✓ Book a room for four. — the noun is usually dropped

`with` stays correct when accompaniment really is the point: *I travelled with
four friends* says who came, not how many beds were reserved.

### Source material is what you work `from` or `based on`, not `with`

`write it with X` makes X a tool you write with, such as a pen or an app. When X
supplies the content, say `based on X`, `from X` or `using X`.

- ✗ Write a summary with these notes.
- ✓ Write a summary based on these notes. / Write a summary from these notes.
- ✓ Write the summary with a pencil. — a tool, so `with` is right

A text you search through is not a tool either: what you find is `in` it.

- ✗ Find the typos with this paragraph.
- ✓ Find the typos in this paragraph.

### `all` as an object needs a noun or pronoun: `it all`, `everything`

After a verb, a bare `all` sounds cut off. Say `it all`, `them all`,
`everything` or `all of it`.

- ✗ Don't eat all.
- ✓ Don't eat it all. / Don't eat everything.
- ✓ All of it is gone. — fine as a subject with `of it`

### A range takes one marker, not two; an end alone takes `up to`

`from … to`, `through`, and `between … and` each mark a span on their own.
`during` marks one too, so putting it in front of another says the same thing
twice.

- ✗ The sale runs during May 1 through May 7.
- ✓ The sale runs from May 1 to May 7.
- ✓ The sale runs May 1 through May 7. — `through` includes the last day
- ✓ The sale runs during the first week of May. — one named stretch, not two endpoints

Keep `during` for a single period — *during the outage*, *during the holidays* —
and let `from … to` or `through` carry a range that names both ends.

When only the end is named — how far something got — use `up to` or `through`.
A bare `to` wants its `from`.

- ✗ The draft is finished to section 5.
- ✓ The draft is finished up to section 5.
- ✓ The draft is finished through section 5. — says plainly that section 5 is done too

### A distance from a point is `more than N from` it, not `above N from` it

`above` + a number means "more than" on a scale with no direction of its own:
*above 30 degrees*, *above average*. A distance measured `from` a point already
has its direction, and `above` in front of the number adds a second one that
clashes with `from`. Use `more than`, or let `above` name the point instead.

- ✗ The kite is above 30 metres from the ground.
- ✓ The kite is more than 30 metres from the ground.
- ✓ The kite is more than 30 metres above the ground. — `above` takes the point, not the number

### A change starts `from the next X on`, not `from a new X`

`from` marks where a change begins, and a starting point is a particular one:
*the next release*, *this sprint*, *Monday*. With `a`, no particular point is
named, and `from a new X` reads as something coming out of an X. Name the point,
usually with `on` after it, or describe every later X instead.

- ✗ The new pricing applies from a new contract.
- ✓ The new pricing applies from the next contract on.
- ✓ The new pricing applies to new contracts.

### `add` puts a thing `to` the place it joins, not `in` it

`add` is about joining something to a whole, so the whole takes `to`: *add a
column to the table*, *add a park to the town*. `in` is for where something
already is, after it has been added.

- ✗ Add a bench in the garden.
- ✓ Add a bench to the garden.
- ✓ Put a bench in the garden. — `put` places a thing, so `in` is fine

## Sentence patterns

### `Why not` takes a bare verb, not `-ing`

`Why not …?` is a suggestion and is followed by the plain form of the verb.

- ✗ Why not using a cache?
- ✓ Why not use a cache?

To ask for the reason behind something that already happened or is happening,
use a full question instead — the two mean different things:

- ✓ Why aren't you using a cache? — you are not, and I want to know why
- ✓ Why didn't you use a cache? — you did not, and I want to know why

### `allow` needs an object before `to`, or takes `-ing`

`allow` cannot go straight to an infinitive. Either name who is allowed, or turn
the action into a gerund. `enable` and `permit` work the same way.

- ✗ The settings page allows to export the data.
- ✓ The settings page allows users to export the data. — names who
- ✓ The settings page allows exporting the data. — names only the action

### A passive needs a subject the verb can actually act on

Turning a sentence passive moves the object into the subject slot. Put a noun
there that the verb does not act on and the sentence describes something that
never happens — usually because a different verb is the one that takes that noun.

- ✗ The next chapter shouldn't be advanced until the quiz is passed.
- ✓ The next chapter shouldn't open until the quiz is passed. — the chapter opens
- ✓ You shouldn't move on to the next chapter until you pass the quiz. — you advance

`advance` carries a person through the stages; a stage itself `opens` or
`unlocks`. When a passive feels forced, the fix is usually a different verb
rather than a different arrangement of the same one.

### Negative purpose is not `not to`

To say *in order that something does not happen*, `not to` alone does not work.

- ✗ Save the file not to lose the changes.
- ✓ Save the file so you don't lose the changes.
- ✓ Save the file so as not to lose the changes. — more formal

Bare `not to` is correct only as the object of verbs like `tell`, `ask`, or
`decide`: *I told him not to wait*.

### "Unless it is done already" is `if not already`, not `if not yet`

The short conditional drops the verb, and only `already` survives that:
`if not already`. `yet` needs its negative clause back, with a subject and a
verb.

- ✗ Install the driver if not yet.
- ✓ Install the driver if not already installed.
- ✓ Install the driver if it isn't installed yet.
- ✓ Install the driver if you haven't already.

### `helpful to` needs a person; a thing is `helpful for -ing`

`helpful`, `useful` and `hard` take a to-infinitive only when the subject is a
dummy `it` standing for the whole activity, or when a person is doing the
solving. When the subject is the thing that provides the help, name the task
with `for` plus `-ing`, or drop the adjective and use `help`.

- ✗ The legend doesn't seem to be helpful to read the chart.
- ✓ The legend doesn't seem helpful for reading the chart.
- ✓ The legend doesn't seem to help with the chart.
- ✓ It is helpful to read the legend first. — dummy `it`, the activity as a whole

The same split applies to `useful`: *a useful tool for finding leaks*, but *it is
useful to check for leaks*.

### A shortened time clause borrows the main clause's subject

`after`, `once`, `until`, `before`, `when`, and `while` can drop the subject in
front of a participle — but the missing subject is then whatever the main clause
already has. If that is not what was meant, the sentence quietly attaches the
participle to the wrong thing, and in an imperative that wrong thing is *you*.

- ✗ After finished, send me the summary. — reads as "after you are finished"
- ✓ Once it's finished, send me the summary.
- ✓ After finishing it, send me the summary.

An `-ing` participle behaves the same way, and mismatches there are easier to
miss because the phrase sounds complete on its own:

- ✗ The door stays shut until being unlocked. — nothing names what is unlocked
- ✓ The door stays shut until it is unlocked.

Comparisons trip this most often, and they have a ready-made fix: the main
clause's subject is the thing being compared, so the participle is the passive
`compared to` (or `compared with`), not the active `comparing`.

- ✗ The new phone feels heavy when comparing it to the old one. — the phone is not comparing
- ✓ The new phone feels heavy compared to the old one.

The short form is fine when the subjects genuinely match: *once merged, the branch
can be deleted* works, because the branch is the thing merged.

### A fact that should have prevented the other takes `even though`, not `while`

`while` says that two things go on at the same time, or sets two facts side by
side. It does not say that one is surprising because of the other. For that, use
`even though` or `although`.

- ✗ The heater is still on while the room has reached 25 degrees.
- ✓ The heater is still on even though the room has reached 25 degrees.
- ✓ The heater stays on while the shop is open. — at the same time
- ✓ The bedroom is warm, while the kitchen is cold. — two facts side by side

The present perfect is a hint: what *has* already happened is not going on beside
anything, so `while` is rarely the word in front of it.

### An imperative tells the reader to act, so name the doer when it is not them

An English imperative has an understood subject, and that subject is always
*you*. When the thing that should perform the action is a program rather than
the person reading, a bare imperative points at the wrong actor, and the reader
has to guess which was meant.

- ✗ Ring the bell every hour. — an instruction to the reader
- ✓ Make the clock ring the bell every hour.
- ✗ Count the words while typing. — tells the reader to count
- ✓ Have the editor count the words while you type.

`make X do Y` and `have X do Y` are the two everyday patterns for this; `get X to
do Y` adds a sense of persuading something reluctant. A plain imperative is
correct and normal whenever the reader really is the one to act — *run the tests
before pushing* needs no subject at all. The ambiguity appears only when the
sentence describes behaviour to be built rather than a task to be done.

A related trap is a participle clause that borrows a subject it should not — see
[A shortened time clause borrows the main clause's subject].

### A description must add something to the noun it describes

A modifier that repeats the noun it is attached to tells the reader nothing new:
a logging library is already a library that provides logging. Describe the thing
by what the name leaves out, which is usually who uses it or what it is for.

- ✗ Write a logging library providing logging for our apps.
- ✓ Write a logging library for our apps.
- ✓ Write a library that our apps can use to record errors.

The same goes for a relative clause: *a scheduler that schedules jobs* says half
as much as *a scheduler that retries failed jobs overnight*.

An acronym repeats its noun the same way when that noun comes after it again. The
last letter usually is the noun already, so *an LLM model* is *a large language
model model*, like *ATM machine* or *PIN number*.

- ✗ Which LLM model answers fastest?
- ✓ Which LLM answers fastest?
- ✓ Which language model answers fastest?

### `provide` takes a thing, not an activity with its own object, a question or a range

`provide` names what is supplied, so its object is a noun. An `-ing` phrase that
carries an object of its own, such as *tracking your workouts*, is an activity
someone does, and an activity cannot be provided. Say what the thing is for with
`for` plus `-ing`, say who gets to act with `let`, or turn the activity into a
noun.

- ✗ The app provides tracking your workouts.
- ✓ The app is for tracking your workouts.
- ✓ The app lets you track your workouts.
- ✓ The app provides workout tracking.

A bare `-ing` word used as a noun is fine after `provide` — *the plan provides
hosting* — the trouble starts only when it takes an object.

A question clause (*what…*, *how much…*, *which…*) is not a thing either, so it
cannot follow `provide`. Use a verb that takes an answer: `show`, `tell`,
`report`, `list`.

- ✗ The dashboard provides which team spent how much.
- ✓ The dashboard shows how much each team spent.

A `from … to` range is not a thing either: it says where something starts and
ends, not what it is. Name the thing and let the range follow it, or use a verb
that spans, such as `cover` or `go`.

- ✗ The guide provides from setup to deployment.
- ✓ The guide provides steps from setup to deployment.
- ✓ The guide covers everything from setup to deployment.
- ✓ The guide goes from setup to deployment.

### In `for X to do`, X is the one doing it

`for` + a noun + a `to`-infinitive makes that noun the subject of the
infinitive: *a book for the kids to read* means the kids read it. Put a noun
there that cannot do the action and the sentence says something odd. When the
action belongs to you or to the reader, name them with `so … can`.

- ✗ I added a test for every function to check.
- ✓ I added a test for every function, so I can check each one.
- ✓ The logs are on the desk for the auditor to read. — the auditor reads

The noun the phrase hangs on is already the infinitive's object, so that slot
stays empty: no `it` or `them` for it.

- ✗ We built a maze for the kids to explore it.
- ✓ We built a maze for the kids to explore.
- ✗ They left puzzles for the guests to solve them together.
- ✓ They left puzzles for the guests to solve together.

### In `X is easy to do`, X is what gets done

After `easy`, `hard`, `simple` or `difficult`, the subject is the *object* of the
infinitive: *the switch is easy to miss* means people miss the switch. So the
subject has to be the thing that gets missed, read or done, not the situation
around it. Name that thing, or turn the situation into `having to …`.

- ✗ Needing a restart is easy to miss. — what gets missed is the restart
- ✓ The restart is easy to miss.
- ✓ Having to restart is easy to forget.

### `worth` needs an object: `worth it`, `worth the cost`, `worth doing`

`worth` behaves like a preposition, so it is always followed by what the thing is
worth: a noun, an `-ing` form, or `it` for something just mentioned. Ending the
clause at `worth` leaves it unfinished.

- ✗ The long queue was worth.
- ✓ The long queue was worth it.
- ✗ I doubt the upgrade is worth.
- ✓ I doubt the upgrade is worth the cost.
- ✓ I doubt the upgrade is worth doing.

The adjective that can stand alone is `worthwhile`: *the trip was worthwhile*.

### `no point` takes `in` + `-ing`, not `to` + a verb

`point` meaning "purpose" is followed by `in` and an `-ing` form; `what's the
point` also takes `of` + `-ing`. A `to`-infinitive after it is not idiomatic.

- ✗ There is no point to wait for the bus now.
- ✓ There is no point in waiting for the bus now.
- ✗ I don't see the point to learn every shortcut.
- ✓ I don't see the point in learning every shortcut.
- ✓ What's the point of keeping old receipts?

Speech often drops the `in`: *there's no point waiting*. `to` can follow `point`
only before a noun: *there's a point to all this*.

### A possessive stands alone when its noun is understood: `the other shop's`

When a phrase points back to a noun already named, meaning "X's ones", keep the
`'s` and drop the noun. Without the `'s`, X itself becomes one of the things
listed or compared: *including the finance team* puts the team among the late
reports.

- ✗ All the reports are late, including the finance team.
- ✓ All the reports are late, including the finance team's.
- ✗ Our prices are lower than the other shop.
- ✓ Our prices are lower than the other shop's.

### `what` already contains its noun, so nothing goes in front of it

`what` means "the thing that". Putting `all`, `every` or another noun before it
says the noun twice. Use `everything (that)` or `all (that)` instead, or drop
the extra word.

- ✗ Pack all what you need for the trip.
- ✓ Pack everything you need for the trip.
- ✓ Pack all that you need for the trip.
- ✓ Pack what you need for the trip.

### A real yes/no question puts the auxiliary first

Statement word order with a question mark (`you can come?`) is how speech
checks something already assumed or shows surprise. A genuine question in
writing inverts the subject and the auxiliary. After a hypothetical `if`
clause, the auxiliary becomes `could` or `would`.

- ✗ If I lend you the ladder, you can fix the gutter?
- ✓ If I lend you the ladder, could you fix the gutter?
- ✓ You can fix the gutter? — surprise: "really, you can?"

### A yes/no question inside a sentence takes `whether` or `if`, not `what`

`what` asks for a thing. When the embedded question can be answered yes or
no, introduce it with `whether` or `if`. To ask how much something resembles
another, say `how much it looks like`.

- ✗ Tell me what this mushroom is like poisonous.
- ✓ Tell me whether this mushroom looks poisonous.
- ✓ Tell me how much this mushroom looks like a poisonous one.

### `myself` points back to `I`; the doer after a passive `by` is `me`

A reflexive pronoun (`myself`, `yourself`, `themselves`) refers back to a
subject in its own clause. A passive, or a fragment with no `I` in it, gives
it nothing to point to, so the doer after `by` takes the object form: `me`.
To stress that you did something yourself, keep `I` as the subject and add
`myself`. `by myself` on its own means "alone, without help".

- ✗ The invoices were reviewed by myself.
- ✓ The invoices were reviewed by me.
- ✓ I reviewed the invoices myself.
- ✓ I reviewed the invoices by myself. *(alone, with no one helping)*

### To say two things match in degree, use `as … as`, not the adjective with `like`

`like` after a noun or verb says what kind of thing it resembles: *it looks
like marble*. Once there is an adjective and the point is how much of it there
is, wrap the adjective in `as … as`.

- ✗ Make the soup taste spicy like the stew.
- ✓ Make the soup taste as spicy as the stew.
- ✓ Make the soup taste like the stew. — no adjective, so `like` is right

### `as … as possible` and `as … as you can` are two patterns; use one

Each is complete and means "to the greatest degree": *as clear as possible*,
*as clear as you can*. The word being stretched goes between the two `as`.
Chaining the endings (`… as possible as you can`) says it twice.

- ✗ Make the charts clear as possible as you can.
- ✓ Make the charts as clear as possible.
- ✓ Make the charts as clear as you can.

### You update a thing `to` its new version; `to use` names what it works with

After `update X to`, a noun says which version X ends up at. `update X to use Y`
says that X itself uses Y, so Y has to be something else, not a newer X.

- ✗ Update the printer drivers to use their latest ones.
- ✓ Update the printer drivers to their latest versions.
- ✓ Update the office computers to use the latest printer drivers. — the
  computers use the drivers

## Countable and uncountable nouns

### `practice` takes no plural in the "training" sense

`practice` meaning repeated exercise to improve a skill is uncountable, so it
never becomes `practices`.

- ✗ The team needs more practices before the tournament.
- ✓ The team needs more practice before the tournament.

A plural `practices` does exist, but it is effectively a different word meaning
"customary ways of doing things": *safety practices*, *hiring practices*,
*best practices*. Quantify the uncountable sense with a measure word instead —
*two hours of practice*, *a lot of practice*.

### `work` meaning effort or tasks takes no plural

`work` in the sense of labour, or of the tasks someone does, is uncountable, so
it never becomes `works`.

- ✗ The new hires will do real works from their first week.
- ✓ The new hires will do real work from their first week.
- ✓ They finished three pieces of work. — count it with a measure word

`works` exists, but as other words: things an artist or writer made (*the
complete works of Austen*), a factory (*the gas works*), or construction (*road
works*).

### Collective nouns such as `clothing`, `furniture` and `equipment` take no plural

Some nouns name a whole category of things and are uncountable: `clothing`,
`furniture`, `equipment`, `luggage`, `homework`, `advice`. They never take `-s`.
To count, use a countable word for the items, or a measure word.

- ✗ The shop sells new clothings every week.
- ✓ The shop sells new clothes every week. / The shop sells new clothing every week.
- ✗ We bought two furnitures for the hall.
- ✓ We bought two pieces of furniture for the hall. / We bought a bench and a shelf.

`clothes` is the plural-only everyday word, so it takes a plural verb
(*the clothes are dry*). `clothing` is the uncountable category (*warm
clothing is essential*).

### `difficulty` is uncountable when it means "how hard"

In the sense of the level of challenge something presents, `difficulty` takes no
plural. The plural `difficulties` means *troubles, obstacles that were run into*
— a different sense — so pluralizing it changes the request.

- ✗ Compare the two exams and rate their difficulties.
- ✓ Compare the two exams and rate their difficulty.
- ✓ We ran into difficulties migrating the database. — actual troubles

The same split hits `experience` (know-how vs. individual episodes), `damage`
(harm vs. legal damages) and `permission` (consent vs. access rights): *She asked
permission to leave early* is uncountable, while *file permissions* names the
settings.

`challenge` splits the same way: as "how demanding something is" it is
uncountable (*the puzzle needs more challenge*), and the plural names separate
tasks or obstacles. To ask for something to be harder, the adjective is usually
the most natural: *the puzzle should be more challenging*.

`communication` splits the same way. Talking with someone, and how well it goes,
is uncountable: *communication between the teams should be clearer*. The plural
names messages sent or the systems that carry them: *radio communications*. For
how a person or a character talks, the verb is usually the most natural: *the
tour guide should talk more naturally*.

- ✗ The communications with the chatbot feel stiff.
- ✓ Communication with the chatbot feels stiff.
- ✓ The chatbot should talk more naturally.

- ✗ The last level needs more challenges.
- ✓ The last level should be more challenging.

`representation` splits the same way. Being represented, or showing in
general, is uncountable: *fair representation on the board*. A picture,
chart or model of something is countable: *a visual representation of the
results*, *two visual representations*. For pictures in a document,
`visuals`, or naming them, is usually more natural.

- ✗ The report should include visual representation.
- ✓ The report should include visual representations.
- ✓ The report should include charts and diagrams.

### `support` for a feature is uncountable: count the things supported

When a program can work with something, it has `support for` it. This `support`
takes no `a`, no `another` and no plural, and in general it takes no `the`
either: *add support for*, *drop support for*. It belongs to the program. What
you buy, install or set up is the thing itself.

- ✗ I bought another printer support, so please add it.
- ✓ I bought another printer, so please add support for it.
- ✗ The editor dropped the support for tabs.
- ✓ The editor dropped support for tabs.

### A way of communicating takes no plural: `by text and voice`

Named as a channel or mode, `text`, `voice`, `email`, `phone` and `video` are
bare singulars after `by` (or `in`, `over`): *reply by text*, *ask by voice*,
*meet over video*. The plurals name separate things: `texts` are individual
messages, `voices` are different speakers or singers. `through` with the plural
reads as "through some particular messages".

- ✗ The assistant answers through texts and voices.
- ✓ The assistant answers by text and voice.
- ✓ The assistant answers in text or out loud.
- ✓ She sent me three texts. — separate messages

### `lightning` and `thunder` take no plural; count `bolts` and `claps`

`lightning` is the light and `thunder` the sound, as a mass, so neither takes
`-s`. To count them, count the bolts or flashes and the claps or rolls.

- ✗ Three lightnings hit the hill, and the thunders shook the windows.
- ✓ Three bolts of lightning hit the hill, and the thunder shook the windows.
- ✓ Lightning lit up the sky. — the mass needs no count

`lightning bolt` works too, with the noun singular in front (*two lightning
bolts*).

### `one` stands in for a singular noun; a plural takes `ones`

The pronoun `one` repeats a countable noun without naming it again, and it keeps
that noun's number. After a plural, use `ones`, or make the whole sentence
singular.

- ✗ Reuse the existing scripts if there is a good one.
- ✓ Reuse the existing scripts if there are good ones.
- ✓ Reuse an existing script if there is a good one.

### `another` takes a singular noun; a plural takes `other` or `more`

`another` is `an` + `other`, so it carries the article's "one" inside it and
needs a singular countable noun after it. For several more things, drop the
`an`: `other` with a plural, or `more`.

- ✗ Add another color options to the menu.
- ✓ Add another color option to the menu.
- ✓ Add other color options to the menu.
- ✓ Add more color options to the menu.

The exception is a number between them, which makes the group one bundle:
*another two chairs*, *another three days*.

### `any` meaning "whichever one you like" takes a singular noun

In a plain statement, `any` picks one freely from all of them, so a countable
noun after it is singular. The plural belongs to questions and negatives, where
`any` asks whether there are some at all.

- ✗ The charger works with any phones.
- ✓ The charger works with any phone.
- ✓ Do you have any phones that charge faster?
- ✓ We don't sell any phones.

### `as many` counts things; `as much` measures an amount

`as many … as` goes with plural countable nouns and `as much … as` with
uncountable ones, as `many` and `much` do. To ask for the most things, put
`as many` before the noun. After the object, `as much as you can` means "as
far or as often as you can": it suits verbs of activity (*use*, *practise*,
*rest*), not verbs that want a count, such as *add* or *include*.

- ✗ The slides should include charts as much as you can.
- ✓ The slides should include as many charts as you can.
- ✓ Use the projector as much as you can. — how often, not how many
- ✓ Add as much detail as you can. — `detail` is uncountable here

### `the following` never takes `-s`, even for several things

Used on its own as a noun, *the following* stays the same for one thing or many.
Only the verb shows the number: `is` for one thing, `are` for several.

- ✗ The followings are the steps to set it up.
- ✓ The following are the steps to set it up.
- ✓ The following is the one step left.
- ✓ The following steps set it up. — before a noun, as an adjective

`as follows` never changes either: *the steps are as follows*, not *as follow*.

### A plural noun is `they` in the next sentence, not `it`

A pronoun keeps its noun's number, even when the idea behind it is one kind of
thing. To speak of the members one at a time, say `each`.

- ✗ Order three shelves. It can be fixed to the wall.
- ✓ Order three shelves. They can be fixed to the wall.
- ✓ Order three shelves. Each can hold ten books. — one at a time

And the noun has to be there: `they` and `their` point back to a group already
named, so they cannot bring a new one in. When the sentence before names only
the event or the place, name the group itself.

- ✗ I watched the race yesterday. Rank their times.
- ✓ I watched the race yesterday. Rank the runners by their times.

### `each` gives one apiece; `one … one` speaks of a single case

When every member of a group has its own, the sentence needs `each` or `every`.
`One` as the subject reads as just one of them.

- ✗ One chapter ends with one test, so read all of them.
- ✓ Each chapter ends with a test, so read all of them.

## Word choice

### An `-ally` adverb says "with respect to X", not "in an X way"

Adverbs built from a noun of quality — `structurally`, `categorically`,
`logically` — name the dimension a claim is limited to. They do not describe the
manner the action should take, so they cannot ask for the quality itself.

- ✗ Please summarize the meeting structurally.
- ✓ Please summarize the meeting in a structured way.
- ✓ Please give the summary a clear structure.

The adverb is right when the point really is to restrict a claim to one
dimension: *the bridge is structurally sound* means sound as far as its structure
goes, and leaves everything else open.

### School years do not translate by number

`1st grade`, `2nd grade` count from the start of elementary school in English, so
a Korean-style "high school 1st grade" lands six years off. Name the stage
instead, or use the continuous US grade number.

- ✗ a problem set for high school 1st grade students
- ✓ a problem set for first-year high school students
- ✓ a problem set for 10th graders

The order is English too: the year comes first, then the school it belongs to.
Keeping the Korean order reads as a translation even when the number is right.

- ✗ The course covers high school first year math.
- ✓ The course covers first-year high school math.
- ✓ The course covers math from the first year of high school.

`freshman`, `sophomore`, `junior`, `senior` also work for the four high-school
years, but they are US-specific and are used for university years too.

### A nationality after `be` is an adjective, not a plural noun

Most nationality words are both an adjective and a noun. When `be` is describing
who someone is, English takes the adjective, and an adjective has no plural.

- ✗ The new interns are Koreans.
- ✓ The new interns are Korean.
- ✗ Most of our readers are Germans.
- ✓ Most of our readers are German.

The plural noun is for counting people as members of a group: *three Koreans
joined the call*, *the Germans on the team*. Nationalities ending in `-ese` and
`-ish` have no singular countable noun at all, so they need a noun after them:
*a Japanese engineer*, *a British colleague* — never *a Japanese*.

### `map of` takes a territory; an activity takes `guide to` or `roadmap for`

`map` names a picture of a space, so what follows `of` is the thing laid out —
a place, a field, a system. An activity there is understandable but reads as a
mixed metaphor, and English has settled head nouns for that sense.

- ✗ a complete map of learning the guitar
- ✓ a complete map of the guitar repertoire
- ✓ a complete guide to learning the guitar
- ✓ a complete roadmap for learning the guitar

The other picture nouns behave the same way: a `diagram of`, a `chart of` and an
`atlas of` all want the thing, while `instructions for`, `a path to` and `a plan
for` want the activity. The test is whether you could point at what follows
`of` — you can point at a repertoire, not at learning one.

### `conversation` is talking; `conversion` is changing form

The two differ by two letters and both are real words, so a spell-checker passes
the wrong one. `conversation` is people talking; `conversion` is turning
something from one form, unit, or belief into another.

- ✗ We had a long conversion about the budget.
- ✓ We had a long conversation about the budget.
- ✓ The conversion from PDF to plain text lost the tables.

The verbs split the same way: `converse` is to talk, `convert` is to change.

### Name the skill `conversational English`, not `English conversation`

`English conversation` is the word-for-word form of the Korean name for a
speaking course. It is understood, but in running prose it reads as a translated
course title: `conversation` is mostly something you *have* or *hold*, not a
subject you *learn*. Put the language in the noun slot instead.

- ✗ The app helps adults learn English conversation.
- ✓ The app helps adults learn conversational English.
- ✓ The app helps adults learn to speak English.

With a verb of doing, the noun is natural: *hold a conversation in English*,
*get more conversation practice*.

### `easily` is about effort; a clearer explanation is `simply`

`easily` says an action takes little effort for whoever performs it. So
*describe it more easily* is about how hard the describing is for the speaker,
not how clear the result is for the listener. Ask for the result instead.

- ✗ Could you describe the rules more easily?
- ✓ Could you describe the rules more simply?
- ✓ Could you describe the rules in simpler terms?
- ✓ Could you make the rules easier to follow?

`easily` is right when the effort really is the point: *the lid comes off
easily*, *she won the race easily*.

### `a recording` is audio or video; a written entry is `a record`

The verb `record` covers writing information down, but a countable `recording`
— *a recording*, *your recording*, *recordings* — is heard as captured sound or
video. For the written entry say `record` or `note`; for the act of writing it
down, `saving` or `logging` is clearer.

- ✗ I found a mistake in your recording of the expenses.
- ✓ I found a mistake in your record of the expenses.
- ✗ Did your recording of the meeting notes work?
- ✓ Did saving the meeting notes work?

`recording` is right when there is something to play back: *a recording of the
lecture*, *the call recording*.

### A direction like `upwards` goes with a verb of motion, not a comparative

`upwards`, `downwards` and `outwards` say which way something moves, so they
attach to a verb that moves it: `grow`, `extend`, `spread`, `push`. A comparative
such as `taller` or `wider` already names the dimension, and a direction added to
it reads as a mismatch.

- ✗ The new banner makes the header taller upwards.
- ✓ The new banner makes the header grow upwards.
- ✓ The new banner extends the header upwards.

### You save and restore a `state`, not a `status`

`status` is a condition summed up in a word or two, or a progress report: *the
order status is "shipped"*, *check the build status*. Everything captured at a
moment so you can come back to it — every value, position and setting — is the
`state`. Saving, snapshotting and restoring all take `state`.

- ✗ The editor saves the current status of the document every minute.
- ✓ The editor saves the current state of the document every minute.
- ✗ Can we roll the database back to its status from last night?
- ✓ Can we roll the database back to its state from last night?

`status` is right for the short answer to "how is it going?": *the status of the
deploy*, *a status update*, *status: pending*.

### What comes out of the ground is `gems` or `jewels`; `jewelry` is made from them

`jewelry` (British `jewellery`) is the finished things people wear — rings,
necklaces, earrings — and is uncountable. What a miner digs up is the raw stone:
`gems`, `gemstones`, or `jewels` (countable). So you mine, dig or hunt for gems,
and a jeweller turns them into jewelry.

- ✗ The explorers spent a week in the cave mining for jewelry.
- ✓ The explorers spent a week in the cave mining for gems.
- ✓ She made the ruby they found into a piece of jewelry. — one item: `a piece of`

`jewel` sits in between: a single precious stone, often cut, and also a stone set
in jewelry. *Treasure* covers any of them, finished or not.

### `proactively` means without being asked; `actively` means with effort

`actively` is the opposite of `passively`: doing something with effort, or being
engaged in it right now — *an actively maintained library*, *actively looking
for a job*. It says nothing about who starts it. For acting on your own
initiative, before anyone asks, use `proactively`, or say it plainly:
`without being asked`, `unprompted`.

- ✗ Actively tell the team when a release is going to slip.
- ✓ Proactively tell the team when a release is going to slip.
- ✓ Tell the team when a release is going to slip, without waiting to be asked.

### `fancy` means elaborate or upmarket; looking like the real thing is `realistic`

`fancy` describes something decorated, elaborate or expensive-looking: a fancy
cake, a fancy hotel. It says nothing about being true to life. To ask for
something that looks more like the real thing, say `realistic` or `lifelike`.

- ✗ Make the trees in the game fancier, like real trees.
- ✓ Make the trees in the game more realistic, like real trees.
- ✓ Make the menu fancier, with gold borders and a script font. — elaborate, not true to life

### You `watch` a video; you `see` what comes into view

`watch` is for giving attention to something that moves or unfolds over time: a
video, a match, a demo. `see` is for noticing, or for having been to a film or a
show: *I saw that film last year*. As an instruction, `see` mostly means "refer
to": *see page 4*.

- ✗ See the recording and write down each step.
- ✓ Watch the recording and write down each step.
- ✓ See the appendix for the full list. — refer to it

### `opposite` needs something to be opposite to; a thing turned round is `backwards`

On its own, `opposite` leaves the reader asking "opposite of what?". To say a part
faces or sits the wrong way round, use `backwards`, `the wrong way round` or `on
the wrong side`.

- ✗ The handle's position seems opposite.
- ✓ The handle seems to be on the wrong side.
- ✓ The handle is backwards.
- ✓ The handle is on the opposite side from the hinge. — `opposite` with its reference

### An adjective cannot stand alone as an object; give it a noun or `one`

After a verb or preposition, English needs a noun phrase. An adjective such as
`real`, `new` or `big` cannot fill that slot by itself: add the noun, use `one`
or `ones` for a noun already mentioned, or say `the real thing`.

- ✗ The photos in the brochure should show real, not drawings.
- ✓ The photos in the brochure should show real rooms, not drawings.
- ✓ These plastic plants look fake; buy real ones.

### Kinds of one animal are `breeds`; `species` means different animals

All dogs are one species, and so are all cats and all cattle. The kinds people
have bred within one are `breeds`. Keep `species` for animals that are different
altogether, such as lions and tigers.

- ✗ The farm keeps ten species of sheep.
- ✓ The farm keeps ten breeds of sheep.
- ✓ The reserve protects ten species of bird.

### Verbs of growing already mean "more"

`expand`, `extend`, `enlarge`, `increase` and `grow` already say "make
bigger", so adding `more` says it twice. Drop `more`, or keep `more` and use
a plain verb with the thing that grows.

- ✗ We should expand the menu more.
- ✓ We should expand the menu. / We should add more dishes to the menu.

`further` is the word when one expansion follows another: *expand the menu
further*. The same goes for verbs of making better: once a recipe is
improved, *improve it further*, not *improve it more*.

### A `quiz` is the whole test; one item in it is a `question`

In English a `quiz` is a short test made up of questions, so a single item to
answer is a `question` (or a `quiz question`). Calling each item a quiz turns
one test into many.

- ✗ Each quiz in the workbook is worth a point, and a page has twenty quizzes.
- ✓ Each question in the workbook is worth a point, and a page has twenty
  questions.
- ✓ Friday's quiz has twenty questions.

A single brain-teaser asked for fun is a `riddle` or a `puzzle`, not a quiz.

### Spoken sound is `voices`, or said `out loud`: not `speaking`, not `with a speaker`

`speaking` names the act or the skill of talking: *public speaking*, *speaking
practice*. The talk a film, game or video contains is a thing it has, and takes
a noun for that: `voices`, `voice-over` for a narrator, `voice acting`,
`dialogue`. To say the characters should talk aloud, use the verb.

That something is heard rather than read is `out loud` or `aloud`. A speaker is
the device the sound comes `through` (or the person talking), so `say something
with a speaker` says neither.

- ✗ The puppet show would be better with real speaking.
- ✓ The puppet show would be better with real voices.
- ✓ The puppets should actually speak.
- ✓ The slides need a voice-over.
- ✗ The robot should say the answer with a speaker.
- ✓ The robot should say the answer out loud.
- ✓ The answer should play through the speakers.

### `disturbing` means upsetting; a thing that hinders you `gets in the way`

`disturbing` describes something that troubles or shocks you: *a disturbing
news story*, *disturbing images*. Said of a button or a banner, it sounds as if
the thing were upsetting to look at. For something that hinders what you are
trying to do, say it `gets in the way`; for something that pulls your attention
away, `distracting`; for something mildly irritating, `annoying`. The verb
`disturb` is fine for interrupting someone: *Do not disturb.*

- ✗ The pop-up in the corner is disturbing.
- ✓ The pop-up in the corner gets in the way.
- ✓ The blinking banner is distracting.
- ✓ The war photos were disturbing. — upsetting, the sense the word has

### `general` means broad or overall; "the usual kind" is `typical` or `standard`

`general` describes what covers a lot or is not specific: a general rule,
general knowledge, in general. To mean the ordinary kind that most examples of
something share, say `typical`, `standard` or `classic`.

- ✗ She wants a general fantasy cover for her novel, like other bestsellers'.
- ✓ She wants a typical fantasy cover for her novel, like other bestsellers'.
- ✓ The guide gives a general overview of fantasy covers. — broad, not detailed

### To point back to a whole statement or request, use `that`, not `it`

`it` stands for a noun already named. When what you point back to is a whole
statement, request or suggestion, use `that` (or `this`): *in addition to
that*, *on top of that*, *apart from that*, *after that*. With `it`, the reader
looks for a noun it could mean.

- ✗ Fix the leak first. In addition to it, check the other pipes.
- ✓ Fix the leak first. In addition to that, check the other pipes.
- ✓ Fix the leak first. On top of that, check the other pipes.

### `for a start` opens an argument; the first stage of a plan is `to begin with`

`for a start` introduces the first of several reasons, usually in a complaint or
a debate: *for a start, it is too expensive*. To say what a plan or product
covers in its first version, use `to begin with`, `initially`, `at first` or
`for now`.

- ✗ The app will support English and Spanish for a start.
- ✓ The app will support English and Spanish to begin with.
- ✓ Initially, the app will support English and Spanish.
- ✓ I don't like this plan. For a start, it ignores the budget. — first reason

### For a cost beyond what you already pay, say `on top of`, not `not including`

`not including X` labels an amount that leaves X out: *the room is $90 a night,
not including breakfast*. To ask whether something costs more than what you
already pay for, put the extra cost `on top of` that payment, or ask whether it
is billed `separately from` it.

- ✗ Does the parking cost an extra fee, not including the ticket I bought?
- ✓ Does the parking cost extra, on top of the ticket I bought?
- ✓ Is the parking billed separately from the ticket?
- ✓ The ticket is $40, not including parking. *(an amount that leaves something out)*

### `a diagnosis` is the conclusion; `diagnostics` are what lead to it

`diagnosis` is the finding about what is wrong, and it is countable: *a
diagnosis*, *the diagnosis*. The checks, logging and extra output added so
that a problem explains itself are `diagnostics` (plural), or `diagnostic
output`. So what you add to code is diagnostics; what you reach from them is
a diagnosis.

- ✗ Add diagnosis to the backup script so we can see why it stalls.
- ✓ Add diagnostics to the backup script so we can see why it stalls.
- ✓ The extra logging led to a quick diagnosis: the disk was full.

### `a touch` is the act; the thing you touch is a `button` or a `control`

As a noun, `touch` is the act of touching (*a light touch*, *at the touch of a
button*). It does not name the thing on the screen you press, so it cannot
stand beside `key` as a second kind of control. Name the control: `a button`,
`an on-screen button`, `a touch control`; and say where it is with `on touch
screens`.

- ✗ The quiz needs a dedicated key or touch for skipping a question.
- ✓ The quiz needs a dedicated key, or a button on touch screens, for skipping a question.
- ✓ The lights come on at the touch of a button. *(the act of touching)*

### `advanced` means beyond the basics; `advance` before a noun means beforehand

Both come from the verb `advance`, but in front of a noun they say different
things. `advanced` is far along: harder, later, beyond the basics. `advance` as
a modifier means given or done before the event.

- ✗ The workshop ends with advance exercises.
- ✓ The workshop ends with advanced exercises. — harder ones
- ✓ The hotel asks for advance payment. — paid before the stay
- ✓ We got advance notice of the outage. — told before it happened

`basic` pairs with `advanced`: *from basic to advanced topics*.

### A sign of what is about to happen is a `warning`, not a `pre-signal`

`pre-signal`, `pre-notice` and `pre-alarm` are not everyday English. A sign that
comes before the event is a `warning`, or `advance` with a noun: *advance
notice*. The thing that gives the sign follows `warning` directly, not
behind a `with`: `a warning bell`, `a warning light`.

- ✗ The oven gives a pre-signal with a beep before it switches off.
- ✓ The oven gives a warning beep before it switches off.
- ✗ Nobody on our street got a pre-notice about the road works.
- ✓ Nobody on our street got advance notice of the road works.

### `whole` goes with a singular noun; for a plural, use `all`

`the whole` means all of one thing: *the whole book*, *the whole morning*. For
every member of a group, use `all (the)` with the plural, or `every` with the
singular.

- ✗ We repainted the whole rooms on the second floor.
- ✓ We repainted all the rooms on the second floor.
- ✓ We repainted every room on the second floor.
- ✓ We repainted the whole house. — one thing, all of it

### A `screenshot` is the picture you took; what comes up is a `screen`, a `dialog` or a `message`

The thing that appears in an app is a screen, a dialog, a window or an error
message. The screenshot is only your picture of it, so it cannot be what
appears. And something has to do the showing: give `show` the app as its
subject, or say the screen `comes up` or that you `get` it. `X is showing` with
nothing after it means that X can be seen, as in *your price tag is showing*.

- ✗ When I press Save, the following screenshot is showing.
- ✓ When I press Save, this dialog comes up. *(a screenshot attached)*
- ✓ When I press Save, the app shows the error below.
- ✓ When I press Save, I get this screen.
- ✓ Here is a screenshot of what comes up when I press Save.

### A task with no complications is `straightforward`, not `straight`

`straight` is about lines and directness: *a straight road*, *go straight
home*, *a straight answer* (an honest one), *a straight swap* (one thing for
another, nothing added). It does not mean easy. For a job, fix or process that
holds no surprises, say `straightforward`, or simply `simple` or `easy`.

- ✗ Replacing the battery is a straight job.
- ✓ Replacing the battery is a straightforward job.
- ✓ Replacing the battery is a simple job.
- ✓ She gave me a straight answer. — honest and direct

### What can be eaten is `edible`; `eatable` only judges the taste

`edible` says that something is food, or safe to eat: *edible flowers*, *an edible
cup*. `eatable` is rarer and means just about good enough to eat. In everyday
speech, *you can eat it* is the simplest of all.

- ✗ The cake has eatable candles.
- ✓ The cake has edible candles.
- ✓ The cake has candles you can eat.
- ✓ The soup was cold but still eatable. *(not nice, but not too bad to eat)*

### `basically` means "in essence", not "most of the time"

`basically` boils something down to its main point: *it is basically a big
calculator*. For what usually happens, with some exceptions, say `mostly`,
`normally` or `for the most part`.

- ✗ Visitors sometimes get in free, but basically they buy a ticket.
- ✓ Visitors sometimes get in free, but normally they buy a ticket.
- ✓ A museum is basically a library of things. *(in essence)*

## Spelling

### Greek `rh` and `th` survive in English where Romance spellings drop them

Words English took from Greek keep the `h` after `r` and inside `th`, even
though French and Spanish spell the same word without it. Writing the Romance
form is a spelling error, not a variant.

- ✗ The drummer kept a steady rythme.
- ✓ The drummer kept a steady rhythm. — French *rythme*, Spanish *ritmo*

The family: rhythm, rhyme, rhetoric, rhapsody, rheumatism, rhinoceros, and the
`-thm` ending in algorithm and logarithm. Note also that `rhythm` has no vowel
between the `th` and the `m`, which is what makes it easy to mistype.

### An adjective ending in consonant + `-le` makes its adverb by turning `-le` into `-ly`

Most adjectives just take `-ly` on the end, but one that ends in a consonant
and `-le` drops the `-e` and shares the `l`: the `-le` becomes `-ly`. Adding
`-ly` to the whole word gives a spelling no dictionary has.

- ✗ The recipe was simplely too long to follow.
- ✓ The recipe was simply too long to follow.

The same goes for gentle → gently, possible → possibly, terrible → terribly,
humble → humbly and able → ably. A vowel before the `-le` keeps the ordinary
rule: sole → solely, vile → vilely (with whole → wholly the odd one out).

### Product and platform names keep their capitals in prose

Korean has no capital letters, so the capital on a name is the easiest thing to
lose in fast typing. Names of products, platforms, companies and languages are
proper nouns: they start with a capital even in the middle of a sentence.

- ✗ The update is out for android and ios, and the code is on github.
- ✓ The update is out for Android and iOS, and the code is on GitHub.

A brand keeps its own spelling, internal capitals included: GitHub,
JavaScript, YouTube, PostgreSQL — and a lowercase first letter only where the
brand itself has one, as in iPhone and macOS.

Lowercase is right in two places: identifiers such as a folder named `android/`
or a package name, which follow their own rules; and a common noun that shares
the word, as in *the robot in the film is an android*.

### `file` makes `filing`, with one `l`; `filling` comes from `fill`

To hand in something official is to *file* it: a report, a claim, a complaint,
a bug, a patent. A verb ending in a silent `-e` drops it before `-ing` and
doubles nothing, so *file* becomes *filing*. *Filling*, with two, is the
`-ing` form of *fill*, to make full; a form is *filled in* or *filled out*.

- ✗ She is filling a complaint with the airline.
- ✓ She is filing a complaint with the airline.
- ✓ She is filling in the claim form. *(fill: to complete it)*

## Punctuation

### A comma closes a long opening phrase or `if` clause

When a sentence opens with a phrase or an `if`/`when` clause before its
subject, put a comma where that opening ends. Without it, the reader cannot
tell where the condition stops and the main statement starts.

- ✗ Without a map if we took the north trail we would get lost.
- ✓ Without a map, if we took the north trail, we would get lost.

A short opener that cannot be misread may drop the comma: *In June we moved.*

### No comma before `and` when it joins two verbs of the same subject

When `and` links two actions done by one subject — a compound predicate — no
comma goes before it. The comma belongs there only when a second subject starts
a second full clause.

- ✗ The script backs up the database, and uploads the archive.
- ✓ The script backs up the database and uploads the archive. — one subject, two verbs
- ✓ The script backs up the database, and the scheduler uploads the archive. — two clauses

An imperative works the same way, because its unstated subject `you` is shared:

- ✗ Clear the cache, and restart the server.
- ✓ Clear the cache and restart the server.

A list of three or more verbs is a different case: there the commas separate the
items, as in *pull, rebuild, and deploy*.

### `rainy` describes the weather; the thing rain makes takes the noun `rain`

Weather adjectives — `rainy`, `snowy`, `windy`, `sunny` — describe a time or a
place where that weather happens. What the weather itself produces or looks like
takes the noun as a modifier instead.

- ✗ The windy noise kept me awake. I love the snowy smell.
- ✓ The wind noise kept me awake. I love the smell of snow.
- ✓ a rainy afternoon, a windy coast, a snowy village

The test is whether the thing *has* that weather. An afternoon can be rainy; a
sound cannot, because the sound is the rain.

### Weather verbs take `it`: a place where it rains, not a place that rains

`rain`, `snow`, `hail` and `thunder` have no doer, so their subject is the empty
`it`, never the place or the season. Describing a place by its weather therefore
takes `where it …`, and a time takes `when it …`; `that` would make the place
itself do the raining.

- ✗ They moved to a town that hardly ever rains.
- ✓ They moved to a town where it hardly ever rains.
- ✓ April is the month when it hails.

### A relative clause leaves a gap; it does not repeat the noun as a pronoun

In `the X that ... `, the noun X is already the missing object or subject inside
the clause. Putting a pronoun back in its place says it twice.

- ✗ Send me a link that anyone can open it.
- ✓ Send me a link that anyone can open.
- ✗ This is the bug that I told you about it.
- ✓ This is the bug that I told you about.

Korean fills that slot naturally; English leaves it empty. Read the clause
alone — *anyone can open ___* — and the gap is where the noun belongs.

### A place followed by a whole sentence takes `where`, not `that`

`that` stands for the missing subject or object of the clause after it. When
nothing is missing, because the clause is already a complete sentence, `that`
has no job to do. If the noun is a place or a setting, the link is `where` (or
`in which`, `on which`).

- ✗ We stayed in a village that nobody locks their doors.
- ✓ We stayed in a village where nobody locks their doors.
- ✗ She runs a café that every cup is handmade.
- ✓ She runs a café where every cup is handmade.
- ✓ She runs a café that sells handmade cups. — `that` is the subject of `sells`

Read the clause on its own: *nobody locks their doors* is a sentence already, so
it needs `where`; *sells handmade cups* lacks a subject, so `that` fits.

### `who` is for people; a machine, a program or a company takes `that`

A thing stays a thing even when it does a person's job, so the clause that
describes it starts with `that` (or `which` after a comma). The pronoun later in
the text agrees: `that` goes with `it`, `who` with `they`, `he` or `she`.

- ✗ We bought a robot who waters the plants. It runs at night.
- ✓ We bought a robot that waters the plants. It runs at night.
- ✓ We hired a gardener who waters the plants. She comes at night.

### `also`, `always`, `only` and `never` go after the first auxiliary

With a modal or an auxiliary (`should`, `can`, `will`, `has`, `is`), a mid-sentence
adverb like `also` sits right after it, not in front of it. With no auxiliary, it
goes before the main verb — but after `be`. It never goes between a verb and its
object, a slot some languages allow; that holds for a request too, which has no
auxiliary, so `also` comes first or `too` goes at the end.

- ✗ The report also should list the errors.
- ✓ The report should also list the errors.
- ✗ She never has missed a meeting.
- ✓ She has never missed a meeting.
- ✓ The report also lists the errors. — no auxiliary: before the verb
- ✓ The report is also late. — after `be`
- ✗ Please send also the logs.
- ✓ Please also send the logs. / Please send the logs too.

Putting the adverb before the auxiliary is not wrong in every case — it can stress
the auxiliary (*it also **can** be used offline*) — but as the plain order it
reads as off.

### Name a quality's degree with its noun, not "adjective + level"

How rare, how hard or how loud something is has its own noun: `rarity`,
`difficulty`, `loudness`. An adjective followed by `level` is not English.

- ✗ Each card shows the toy's rare level.
- ✓ Each card shows the toy's rarity.
- ✗ Pick the hard level of the quiz.
- ✓ Pick the difficulty of the quiz. / Pick how hard the quiz is.

`level` does follow a noun: *noise level*, *skill level*, *water level*. If the
word before `level` is an adjective, swap in its noun or drop `level`.

### Change something into a new form with `make … into` or `turn … into`, not `make … as`

When one thing becomes another kind of thing, English says `make X into Y` or
`turn X into Y`. `as` names a role, not a result: `use X as Y`, `save X as Y`,
`keep X as Y`.

- ✗ Let's make the recipe card as a poster.
- ✓ Let's make the recipe card into a poster. / Let's turn the recipe card into a poster.
- ✓ Save the drawing as a PNG. — a format it takes, not a new thing it becomes
- ✓ Use the box as a table. — a role, while it stays a box

Nor does `as` give the reason or occasion for doing something. That is `for`.

- ✗ The library closes early as the holiday.
- ✓ The library closes early for the holiday.

### A list of three or more needs `and` (or `or`) before its last item

In English a list joined only by commas reads as unfinished. Put `and` (or
`or`) before the last item. When the list gives examples, `such as` is clearer
than `like`, which can also mean "similar to".

- ✗ Bring snacks, water, a hat.
- ✓ Bring snacks, water and a hat.
- ✗ Add games like chess, checkers, dominoes.
- ✓ Add games such as chess, checkers and dominoes.

Two items take `and` with no comma: *apples and pears*.

### What limits you is `restrictive`; what is limited is `restricted`

`-ive` describes the thing doing the limiting, `-ed` the thing being limited. A
rule, a style or a budget that leaves too little room is *restrictive*.

- ✗ The dress code is too restricted.
- ✓ The dress code is too restrictive.
- ✓ Parking here is restricted. *(it is limited by a rule)*

### After a clause with two people or things in it, name the one that acts

An `it` (or `they`) that comes after a clause naming two nouns makes the reader
guess which one it means, and a sentence that then names the doer again in a
relative clause says the same thing twice. Make the thing that does the action
the subject, and let its verb say what it does.

- ✗ When a guest breaks a glass, it should give a warning that the bartender shouts.
- ✓ When a guest breaks a glass, the bartender should shout a warning.
- ✗ When the dog finds the ball, it should get a treat that the owner gives.
- ✓ When the dog finds the ball, the owner should give it a treat.

### For trying and failing, say `can't seem to`, not `doesn't seem to`

`doesn't seem to` + verb says what appears to be happening; it does not say
anyone is unable to do it. When someone keeps trying and fails, put the
inability in: `can't seem to` + verb, or `doesn't seem (to be) able to` + verb.

- ✗ The goalie doesn't seem to stop the ball.
- ✓ The goalie can't seem to stop the ball.
- ✓ The goalie doesn't seem able to stop the ball.
- ✓ The printer doesn't seem to be working. *(what appears to be happening, no attempt)*

### A weapon that hits from a distance is `ranged`, not `remote`

`remote` means far away or controlled from a distance: a remote village, a
remote control, remote work. For a weapon, an attack or a unit that strikes
from afar, the word is `ranged`; its opposite is `melee` (or `close-range`).

- ✗ The archer is a remote fighter.
- ✓ The archer is a ranged fighter.
- ✓ The drone is flown by remote control. *(controlled from a distance)*

### `explanation` takes `of`, not `on`

An `explanation` or a `description` attaches to its topic with `of`: an
explanation of the rules, a description of how the engine starts. `on` belongs
to nouns for material about a subject (information, advice, a lecture, a
book), not to `explanation`. Often the verb is simpler still: `explain how`.

- ✗ The manual gives a short explanation on how the valve opens.
- ✓ The manual gives a short explanation of how the valve opens.
- ✓ The manual explains how the valve opens.
- ✓ The museum hosts a lecture on how the valve was invented. *(a lecture on a subject)*

### You connect `to` a network; a thing that links two others `connects` them

`connect` takes both ends as its objects: *the walkway connects the two
stations*, *the road connects the village to the coast*. `between` goes with
the noun, or with a verb of position: *a connection between the stations*, *a
walkway between them*, *the road runs between them*. `connected between A and
B` is circuit language, for a part wired across two points; anywhere else it
reads as the two patterns run together.

- ✗ The new walkway is connected between the two stations.
- ✓ The new walkway connects the two stations.
- ✓ The new walkway runs between the two stations.
- ✓ There is now a walkway between the two stations.
- ✓ A resistor is connected between the two terminals. *(wiring a circuit)*

Joining a network, a server or a call is `connect to` it. `connect with` is for
getting in touch with people.

- ✗ My phone won't connect with the hotel Wi-Fi.
- ✓ My phone won't connect to the hotel Wi-Fi.
- ✓ The conference is a good chance to connect with other teachers.

### Your own top folder is your `home folder`, not `root`

`root` is the top of the whole disk, or the administrator account on Unix. The
folder that belongs to one account — `/Users/<name>` on a Mac,
`C:\Users\<name>` on Windows — is its `home folder` (or `home directory`).

- ✗ The photos are in my account's root, under Pictures.
- ✓ The photos are in my home folder, under Pictures.

### `Silent` means no sound at all; too little sound is `quiet`

`silent` is an absolute, like `empty` or `dead`: there is nothing to hear. So a
thing that can be heard, only not well enough, is not `too silent` but `too
quiet`, or its volume is `too low`. The way up is `louder`, not "less silent".

- ✗ The kitchen timer is too silent, so I burnt the bread again.
- ✓ The kitchen timer is too quiet, so I burnt the bread again.
- ✓ The kitchen timer was silent. Its battery had died. *(no sound at all)*
- ✓ Could you make the timer a bit louder?

`too silent` does exist, but for silence that feels wrong: *the forest was too
silent, as if every bird had left*.

### Two users of one thing `share` it; `together` needs both of them in the sentence

`together` describes a group doing something as one, so the sentence has to
name the group: *we cook together*. When the other user is not in the
sentence, `together` has nobody to join. Say `share X with Y`.

- ✗ Can I use the printer together?
- ✓ Can I share the printer with the design team?
- ✓ The design team and I use the printer together.

### `alone` meaning "only this" goes right after its noun

After a noun, `alone` means "this and nothing else counted": *the frame alone
cost a fortune*. At the end of the sentence, away from that noun, it means
"with nobody else" and seems to describe the subject.

- ✗ Forty minutes seems too long alone. *(for the soup)*
- ✓ Forty minutes for the soup alone seems too long.

### To clear up an earlier request, say `I meant`, not `I mean to`

`mean to do` is about intention: *I mean to call her tonight* says you plan to
do it yourself. To explain what an earlier message was asking for, use the past
`I meant`, with a noun, an `-ing` form or a clause after it.

- ✗ I mean to paint the fence, not the door. *(correcting a request to a painter)*
- ✓ I meant the fence, not the door.
- ✓ I meant that you should paint the fence.

### To check what someone meant by a word, ask `By "X", do you mean …?`

The person means something; the word is only what they used. So `you` is the
subject, and the word goes after `by`. What follows `mean` is a noun or an `-ing`
form, because `mean to do` is about intention.

- ✗ Your "later" means to wait until Friday, right?
- ✓ By "later", you mean waiting until Friday, right?
- ✓ By "the usual place", do you mean the café?
