# Vonguul Clarity — Threads Tracker

Account: **@offbahr** on Threads (personal voice, not a brand persona — see note below).
Bio: "The only thing I'm dead to is the nonsense. No horoscopes. No fluff. Just mechanics."

Threads posting is now a standing step in the Vonguul Clarity content process,
alongside Pinterest. Unlike Pinterest (a disposable/anonymous-persona channel)
and Reddit (also a persona account), Threads runs through the real personal
account and voice of the site owner. Content must sound like a specific person
with opinions — first-person, casual, skeptical-but-engaged — not neutral
marketing copy. Match the existing tone in the account's bio and pinned posts
(mechanics over mysticism, direct, occasionally contrarian).

## Format

For each article, post a **mix** of two thread types, same as an organic
personal account would:

1. **Opinion thread** — a specific, first-person take related to the
   article's subject, tied to a real mechanism/fact from the article's
   "worth being direct about" section where one exists. **No link.** This is
   the majority of volume — it builds voice and following without reading as
   an ad.
2. **Article-linked thread** — ties a specific claim or product
   recommendation from the article to a direct link, tagged
   `?src=instagram` (already a supported channel in the site's tracking
   script, same convention as `?src=pinterest` / `?src=reddit`). Use these
   more sparingly than opinion threads — maybe 1 in 3.

**Tracking ID note (2026-09-24):** a dedicated `vgclaritythreads-20`
tracking ID now exists and `threads → vgclaritythreads-20` is in `TAG_MAP`
(`src/layouts/BaseLayout.astro`), mirroring the fix applied to `X-POSTS.md`
and to Vonguul Picks. Clarity Threads keeps using `?src=instagram` for now,
per the deliberate 2026-09-08 decision to merge Threads and Instagram
attribution (same account/audience, see `INSTAGRAM-POSTS.md`) — don't switch
existing or new linked posts to `?src=threads` unless the user asks to split
the two out.

Not every article needs both types on day one; the two can be spread out
across multiple posting sessions like the Pinterest batches are.

## Status

| Article | Opinion thread | Linked thread |
|---|---|---|
| human-design-101-free-chart.md | posted | posted 2026-09-12 |
| astral-projection-getting-started.md | posted | posted |
| hermetic-principles-the-kybalion.md | posted | posted |
| lucid-dreaming-getting-started.md | posted 2026-09-12 | posted |
| tarot-for-beginners.md | posted 2026-09-12 | posted |
| pendulum-dowsing-for-beginners.md | posted | posted |
| crystals-for-beginners.md | posted | posted 2026-09-12 |
| magical-herbs-for-beginners.md | posted | posted 2026-09-12 |
| meditation-for-beginners.md | posted | posted |
| manifestation-law-of-attraction-for-beginners.md | posted | posted |
| moon-phases-lunar-rituals-for-beginners.md | posted | posted |

All 11 original Clarity articles have full Threads coverage (opinion + linked,
22/22 slots). Topic tag used for all five 2026-09-12 posts: **Metaphysics**
(except Human Design 101, which used the existing **HumanDesign** topic).

## New activity (2026-09-13) — first Threads posts for the new-article batches

| Article | Threads post | Topic |
|---|---|---|
| astrology-for-beginners.md | posted | Metaphysics |
| sage-smudging-energy-cleansing.md | posted | Metaphysics |
| numerology-for-beginners.md | posted | Metaphysics |
| sound-healing-singing-bowls-for-beginners.md | posted | Metaphysics |
| feng-shui-basics-for-beginners.md | posted | Metaphysics |
| reiki-self-healing-for-beginners.md | posted | Metaphysics |
| oracle-cards-for-beginners.md | posted | Metaphysics |
| shadow-work-journaling-for-beginners.md | posted | Metaphysics |
| runes-for-beginners.md | posted 2026-09-17 | Metaphysics |
| akashic-records-for-beginners.md | posted 2026-09-17 | Metaphysics |
| aura-reading-cleansing-for-beginners.md | posted 2026-09-17 | Metaphysics |
| candle-magic-for-beginners.md | posted 2026-09-17 | Metaphysics |

One post each (not yet the full opinion+linked pair this tracker's earlier
rows use) — first Threads coverage for 12 of the 14 new articles from this
week's research batches. 2 new articles remain: i-ching, sacred-geometry,
plus a second (linked) post for each of the twelve above.

## Status update (2026-09-22)

| Article | Threads post | Topic |
|---|---|---|
| i-ching-for-beginners.md | posted 2026-09-22 | Metaphysics |
| sacred-geometry-for-beginners.md | posted 2026-09-22 (linked) | Metaphysics |
| astrology-for-beginners.md | posted 2026-09-22 — second (linked) post | Metaphysics |
| gift-ideas-tarot-astrology-human-design.md | posted 2026-09-30 (linked, `?src=instagram`) | Spirituality |
| pendulum-boards-mats-charts.md | posted 2026-10-05 (linked, `?src=instagram`) | Pendulum Divination |

All 25 Clarity articles now have at least one Threads post. 11 articles from
the batch-9-through-23 list still need their second (linked) post.

## How this fits the process for new articles/products

Whenever a new Vonguul Clarity article is drafted (new herb, crystal, practice,
product, etc.), the content process now includes, alongside the Pinterest
board/pin batch:

1. Add the new article as a row in this table (`not posted` / `not posted`).
2. Draft at least one opinion thread and one linked thread in the account's
   established first-person voice — always in an interactive session (same
   as Pinterest/Reddit posting), never fully automated, since this is a real
   personal account and voice, not a persona.
3. Post via threads.com, logged in as @offbahr.
4. Update this table and commit/push.

## Posting notes (from first batch, 2026-09-05)

- Threads' compose modal is sometimes slow to render after clicking
  "What's new?" — wait ~1s and re-screenshot before assuming the click
  failed; a second click on an already-open modal can misfire.
- Link previews take a couple seconds to resolve after typing/pasting a
  URL — wait for the preview card to render (image + title) before hitting
  Post, so a broken/blank preview isn't shipped.
- A newly posted thread can take a few minutes to consistently reflect in
  the profile's own feed view even after appearing to post successfully —
  don't assume a thread failed or was removed just because a same-session
  profile check doesn't show it right away. Confirm directly in the
  Threads app/site before re-posting, to avoid accidental duplicates.

## Posting notes (2026-09-08)

- Starting with the astral-projection batch, every new thread should also
  set the "Community or topic" field in the compose modal (click
  `offbahr > Community or topic`, type a relevant existing topic like
  `Metaphysics`/`HumanDesign`/`Spirituality`, select it from the dropdown).
  This was being skipped before — going forward it's part of the process,
  same as picking Pinterest tagged topics for new pins. Already-posted
  threads are not retroactively editable (Threads has no Edit option on a
  published post) — see the
  `pinterest-threads-tags-not-retroactively-editable` memory note.

## Catch-up 2026-10-17

| Article | Threads post | Topic |
|---|---|---|
| kabbalah-for-beginners.md | posted 2026-10-17 (linked, `?src=instagram`) | Kabbalah |
| recognizing-manipulation-tactics.md | posted 2026-10-17 (linked, `?src=instagram`) | Psychology |

Every listed Clarity article now has at least one Threads post.

## Daily round 2026-10-19

| Article | Threads post | Topic |
|---|---|---|
| flameless-candles-smart-lighting-for-ritual.md | posted 2026-10-19 (linked, `?src=instagram`) | Meditation |
| telescope-stargazing-for-beginners.md | posted 2026-10-19 (linked, `?src=instagram`) | Astronomy |

Both new 2026-10-18 guides now have a Threads post; every listed Clarity article has at least one.

## Daily round 2026-10-20

| Article | Threads post | Topic |
|---|---|---|
| tarot-decks-after-your-first.md | posted 2026-10-20 (linked, `?src=instagram`) | Tarot |

The new 2026-10-19 tarot decks guide now has a Threads post; every listed Clarity article has at least one.

## Daily round 2026-10-21

| Article | Threads post | Topic |
|---|---|---|
| scrying-for-beginners.md | posted 2026-10-21 (linked, `?src=instagram`) | scrying |
| tea-leaf-reading-for-beginners.md | posted 2026-10-21 (linked, `?src=instagram`) | tasseography |
| wheel-of-the-year-yule-for-beginners.md | posted 2026-10-21 (linked, `?src=instagram`) | Winter Solstice |

All three new 2026-10-20 guides now have a Threads post; every listed Clarity article has at least one.

## Daily round 2026-10-22

| Article | Threads post | Topic |
|---|---|---|
| palmistry-for-beginners.md | posted 2026-10-22 (linked, `?src=instagram`) | Palmistry |

The new 2026-10-21 palmistry guide now has a Threads post; every listed Clarity article has at least one.

## Daily round 2026-10-23 (fresh angle, oldest thread first)

| Article | Threads post | Topic |
|---|---|---|
| hermetic-principles-the-kybalion.md | posted 2026-10-23 (linked, `?src=instagram`), fresh angle: the 1908 date and testing the principles against experience | Hermetic Principles |

## Daily round 2026-10-24 (new 2026-10-23 guides)

| Article | Threads post | Topic |
|---|---|---|
| chakras-for-beginners.md | posted 2026-10-24 (linked, `?src=instagram`) | Chakras |
| enneagram-for-beginners.md | posted 2026-10-24 (linked, `?src=instagram`) | Enneagram |
| yoga-gear-for-meditation-practice.md | posted 2026-10-24 (linked, `?src=instagram`) | Meditation |

All three new guides now have a Threads post; every listed Clarity article has at least one.

## Daily round 2026-10-25 (fresh angle, oldest thread first)

| Article | Threads post | Topic |
|---|---|---|
| astral-projection-getting-started.md | posted 2026-10-25 (linked, `?src=instagram`), fresh angle: read Monroe's 1971 account as a record, not proof; sleep paralysis and the hypnagogic state | astral projection |
| pendulum-dowsing-for-beginners.md | posted 2026-10-25 (linked, `?src=instagram`), fresh angle: the blind cup test for the ideomotor effect | Pendulum Divination |

## Daily round 2026-10-26 (new 2026-10-26 guides)

Verified once each on the @offbahr profile. (Picks' 3 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| 2027-astrology-moon-planners-calendars.md | posted 2026-10-26 (linked, `?src=instagram`), tip: free moon-phase calendar first; dates are astronomy, meaning is reflection | Astrology |
| incense-for-beginners-sticks-cones-holders.md | posted 2026-10-26 (linked, `?src=instagram`), tip: variety pack first, a holder that catches the ash, ventilate | Meditation |

Both new guides have a Threads post; every listed Clarity article has at least one.

## Daily round 2026-10-28 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| meditation-for-beginners.md | posted 2026-10-28 (linked, `?src=instagram`), fresh angle: people quit because the seat hurts, not willpower; cushion or kneeling bench | Meditation (community) |
| manifestation-law-of-attraction-for-beginners.md | posted 2026-10-28 (linked, `?src=instagram`), fresh angle: fantasizing about the win can lower effort; mental contrasting and the next concrete step | manifestation |

## Daily round 2026-10-29 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| moon-phases-lunar-rituals-for-beginners.md | posted 2026-10-29 (linked, `?src=instagram`), fresh angle: tides are real physics, the "full moon effect" isn't; a fixed checkpoint every two weeks; look at the real moon with binoculars | moon phases |
| lucid-dreaming-getting-started.md | posted 2026-10-29 (linked, `?src=instagram`), fresh angle: dream recall is the bottleneck; journal by the bed; LaBerge's sleep-lab REM work | Lucid dreaming |

## Daily round 2026-10-30 (new guide, then fresh angle, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| dream-interpretation-books.md | posted 2026-10-30 (linked, `?src=instagram`), tip: dictionaries are folklore; write the dream down and list what each image reminds you of, as reflection | Dreams |
| magical-herbs-for-beginners.md | posted 2026-10-30 (linked, `?src=instagram`), fresh angle: spell-jar herbs aren't food grade; labelled jars away from the kitchen; check the NIH page first | Herbalism |

Every listed Clarity article has at least one Threads post.

## Daily round 2026-11-01 (new guide, then fresh angle, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| jung-archetypes-for-beginners.md | posted 2026-11-01 (linked, `?src=instagram`), first post, tip: archetypes aren't personality types; a name for the pattern; interpretive, not tested science | Psychology |
| human-design-101-free-chart.md | posted 2026-11-01 (linked, `?src=instagram`), fresh angle: not validated, so log strategy and authority on small decisions for a few weeks | Human Design |

Every listed Clarity article has at least one Threads post.

## Daily round 2026-11-02 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| tarot-for-beginners.md | posted 2026-11-02 (linked, `?src=instagram`), fresh angle: no evidence it predicts; a random image shows what you were already thinking | Tarot |
| crystals-for-beginners.md | posted 2026-11-02 (linked, `?src=instagram`), fresh angle: what a stone is said to do vs what it physically is; a field guide | crystals |

Every listed Clarity article has at least one Threads post.

## Daily round 2026-11-03 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| sage-smudging-energy-cleansing.md | posted 2026-11-03 (linked, `?src=instagram`), fresh angle: no evidence it clears energy; white sage harvesting pressure; rosemary or lavender, ventilate, heat-safe holder | Spirituality |
| sound-healing-singing-bowls-for-beginners.md | posted 2026-11-03 (linked, `?src=instagram`), fresh angle: bowl vs fork are different practices; a cushion ring lets a dull bowl ring; not a proven cure | Meditation |

Every listed Clarity article has at least one Threads post.

## Daily round 2026-11-04 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 3 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| feng-shui-basics-for-beginners.md | posted 2026-11-04 (linked, `?src=instagram`), fresh angle: two approaches get mixed up; start room by room; no evidence it changes luck, a clearer room is nicer to live in | Feng shui |
| reiki-self-healing-for-beginners.md | posted 2026-11-04 (linked, `?src=instagram`), fresh angle: know levels I, II and Master before booking a class; no controlled evidence, a relaxation and attention practice | Reiki |

Every listed Clarity article has at least one Threads post.

## Daily round 2026-11-05 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| numerology-for-beginners.md | posted 2026-11-05 (linked, `?src=instagram`), fresh angle: angel numbers aren't classical numerology; noticing 111/444 is an attention effect; reflection, not prediction | Numerology |
| oracle-cards-for-beginners.md | posted 2026-11-05 (linked, `?src=instagram`), fresh angle: tarot is a fixed 78-card system, an oracle deck's own guidebook is the reference | Oracle Cards |

Every listed Clarity article has at least one Threads post. Next oldest: shadow work (2026-09-13), then runes, akashic, aura, candle magic (2026-09-17).

## Daily round 2026-11-06 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| shadow-work-journaling-for-beginners.md | posted 2026-11-06 (linked, `?src=instagram`), fresh angle: Jung's shadow isn't just flaws; what you judge in others; reflection, not therapy | Shadow Work |
| runes-for-beginners.md | posted 2026-11-06 (linked, `?src=instagram`), fresh angle: count the stones, 24 plus a blank; rune divination as sold is largely modern | Runes |

Every listed Clarity article has at least one Threads post. Next oldest: akashic records, aura, candle magic (2026-09-17).

## Daily round 2026-11-07 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| akashic-records-for-beginners.md | posted 2026-11-07 (linked, `?src=instagram`), fresh angle: some teachers frame the records as present-day guidance, not past lives; check a book's framing; a belief system, not a verified record | Spirituality |
| aura-reading-cleansing-for-beginners.md | posted 2026-11-07 (linked, `?src=instagram`), fresh angle: a blank first try is normal; framed as a practice in dim light; nothing can measure an aura, reflection not proof | Spirituality |

Every listed Clarity article has at least one Threads post. Next oldest: candle magic (2026-09-17), then the 2026-09-22 batch.

## Daily round 2026-11-08 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| candle-magic-for-beginners.md | posted 2026-11-08 (linked, `?src=instagram`), fresh angle: a white candle traditionally stands in for any color; dressing is optional; focusing an intention, not a proven effect | Spirituality |
| i-ching-for-beginners.md | posted 2026-11-08 (linked, `?src=instagram`), fresh angle: a card deck is easy for a daily draw but loses the changing lines coins give; reflection, not a forecast | Spirituality (no "I Ching" topic exists; typing it offered only "Tag new topic") |

Every listed Clarity article has at least one Threads post. Next oldest: sacred geometry, astrology (2026-09-22), then the next-oldest repeats.

## Daily round 2026-11-09 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| sacred-geometry-for-beginners.md | posted 2026-11-09 (linked, `?src=instagram`), fresh angle: draw the Flower of Life with a compass once; geometry is math, the meaning is interpretation | Sacred Geometry |
| astrology-for-beginners.md | posted 2026-11-09 (linked, `?src=instagram`), fresh angle: sun sign is one placement; free full chart, read sun/moon/rising together; no better than chance, a vocabulary for reflection | Astrology |

Every listed Clarity article has at least one Threads post. Next oldest: the 2026-09-23 and later batches (see the oldest rows above), then the next-oldest repeats.

## Daily round 2026-11-10 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| gift-ideas-tarot-astrology-human-design.md | posted 2026-11-10 (linked, `?src=instagram`), fresh angle: gifts for the skeptic in the family; binoculars, a geology guide, Jung; interesting whatever you believe | Gift Ideas |
| pendulum-boards-mats-charts.md | posted 2026-11-10 (linked, `?src=instagram`), fresh angle: print a free chart for a couple of weeks before buying a board; a board doesn't make it more accurate, reflection not answers | Pendulum Divination |

Every listed Clarity article has at least one Threads post. Next oldest: Kabbalah, manipulation tactics (2026-10-17), then flameless candles, telescope (2026-10-19).

## Daily round 2026-11-11 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.) The Kabbalah topic list
stayed open after the first pick by `find` ref; a click on the option itself set it, so check the header before posting.

| Article | Threads post | Topic |
|---|---|---|
| kabbalah-for-beginners.md | posted 2026-11-11 (linked, `?src=instagram`), fresh angle: every beginner guide is already an interpretation; read a primary-source anthology with Zohar excerpts after one | Kabbalah |
| recognizing-manipulation-tactics.md | posted 2026-11-11 (linked, `?src=instagram`), fresh angle: Stout's rule of three; one lie or broken promise is data, three is a pattern, especially with appeals for pity | Psychology |

Every listed Clarity article has at least one Threads post. Next oldest: flameless candles, telescope (2026-10-19), then the next-oldest repeats.

## Daily round 2026-11-12 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| flameless-candles-smart-lighting-for-ritual.md | posted 2026-11-12 (linked, `?src=instagram`), fresh angle: the riskiest part of a candle practice is the candle; a flameless pillar or warm lamp keeps the mood; none of it makes a ritual "work", lighting changes mood and routine | Meditation (community) |
| telescope-stargazing-for-beginners.md | posted 2026-11-12 (linked, `?src=instagram`), fresh angle: beginners quit because they can't find anything; pick a scope by who does the finding; seeing Saturn doesn't validate astrology | Astronomy |

Every listed Clarity article has at least one Threads post. Next oldest: tarot decks (2026-10-20), then scrying, tea leaf reading, wheel of the year (2026-10-21).

## Daily round 2026-11-13 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| tarot-decks-after-your-first.md | posted 2026-11-13 (linked, `?src=instagram`), fresh angle: the Smith-Waite tin shows the original 1909 drawings in her muted colors; a new deck won't make readings more accurate, no evidence tarot predicts anything, buy for the art | Tarot |
| scrying-for-beginners.md | posted 2026-11-13 (linked, `?src=instagram`), fresh angle: glass vs reconstituted quartz vs natural quartz; for gazing they behave the same; what you see comes from your own mind, not the future | Scrying |

Every listed Clarity article has at least one Threads post. Next oldest: tea leaf reading, wheel of the year (2026-10-21), then the next-oldest repeats.

## Daily round 2026-11-14 (fresh angles, oldest thread first; logged 2026-11-15)

The 11-14 scheduled run posted these but never logged or committed anything; the 11-15 run found them once each on the @offbahr
profile and logged them from the live text. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| tea-leaf-reading-for-beginners.md | posted 2026-11-14 (linked, `?src=instagram`), fresh angle: look at the shapes before looking anything up; the leaves are random, what you decide they mean says more about your mind than your future | Tasseography |
| wheel-of-the-year-yule-for-beginners.md | posted 2026-11-14 (linked, `?src=instagram`), fresh angle: the eight-festival wheel was put together in the 1950s; the solstice itself is astronomy and marking it needs no belief | Winter Solstice |

## Daily round 2026-11-15 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| palmistry-for-beginners.md | posted 2026-11-15 (linked, `?src=instagram`), fresh angle: reading a friend's hand, ask what they think a line says first; no good evidence the lines predict anything, a conversation not a forecast | Palmistry |
| hermetic-principles-the-kybalion.md | posted 2026-11-15 (linked, `?src=instagram`), fresh angle: public-domain reprints with missing sections and scan errors, get a careful edition; read it as a 1908 framework to test, not an ancient text | Hermetic Principles |

Every listed Clarity article has at least one Threads post. Next oldest: the rest of the 2026-10-23 round, then chakras, enneagram, yoga gear (2026-10-24).

## Daily round 2026-11-16 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| chakras-for-beginners.md | posted 2026-11-16 (linked, `?src=instagram`), fresh angle: once a week write one line per chakra about that part of your life, read back after a month; no evidence they're energy centers, a reflection checklist | Chakras |
| enneagram-for-beginners.md | posted 2026-11-16 (linked, `?src=instagram`), fresh angle: ask someone who knows you which type fits; research support is thin, a vocabulary not a measurement; never use it to hire or diagnose | Enneagram |

Every listed Clarity article has at least one Threads post. Next oldest: yoga gear (2026-10-24), then astral projection, pendulum dowsing (2026-10-25).

## Daily round 2026-11-17 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| yoga-gear-for-meditation-practice.md | posted 2026-11-17 (linked, `?src=instagram`), fresh angle: sitting hurts because of stiff hips and knees; a few minutes of gentle yoga first is what the postures were for, a block under the hips is an instant seat; not a treatment | Meditation |
| astral-projection-getting-started.md | posted 2026-11-17 (linked, `?src=instagram`), fresh angle: skip the paid course, start with Robert Bruce's free Energy Work Primer, then Astral Dynamics; neuroscience hasn't validated leaving the body, the deep-relaxation experiences are what's real | Astral Projection |

Every listed Clarity article has at least one Threads post. Next oldest: pendulum dowsing (2026-10-25), then the 2026-10-26 round.

## Daily round 2026-11-18 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| pendulum-dowsing-for-beginners.md | posted 2026-11-18 (linked, `?src=instagram`), fresh angle: calibrate your own yes and no first, clockwise isn't universal; ideomotor effect, use it to surface what you already feel about a decision | Pendulum Divination |
| 2027-astrology-moon-planners-calendars.md | posted 2026-11-18 (linked, `?src=instagram`), fresh angle: datebook (carry, journal) or wall calendar (household sees the phases); dates are astronomy, the meaning isn't proven, a reason to pause at new and full moons | Astrology |

Every listed Clarity article has at least one Threads post. Next oldest: incense (2026-10-26), then the 2026-10-28 round.

## Daily round 2026-11-19 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| incense-for-beginners-sticks-cones-holders.md | posted 2026-11-19 (linked, `?src=instagram`), fresh angle: Indian style (paste on bamboo, strong and sweet) vs Japanese (no stick, less smoke, quieter); try both, open a window; a ritual cue, not proven to cleanse anything | Meditation (community) |
| meditation-for-beginners.md | posted 2026-11-19 (linked, `?src=instagram`), fresh angle: ten minutes on a basic cushion is fine, forty is where backs complain; a floor seat with back support, supporting your back isn't cheating | Meditation (community) |

Every listed Clarity article has at least one Threads post. Next oldest: manifestation (2026-10-28), then moon phases, lucid dreaming (2026-10-29).

## Daily round 2026-11-20 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| manifestation-law-of-attraction-for-beginners.md | posted 2026-11-20 (linked, `?src=instagram`), fresh angle: a wish on paper doesn't change what you do on Tuesday; specific when/where/how plans beat a general intention; a planner does more than the vision board; no proof thought alone changes anything | Manifestation |
| moon-phases-lunar-rituals-for-beginners.md | posted 2026-11-20 (linked, `?src=instagram`), fresh angle: a moon phase necklace from the real phase on a birthday is a calculable fact about the sky, not a symbol; the "full moon effect" on mood hasn't held up | Moon Phases |

Every listed Clarity article has at least one Threads post. Next oldest: lucid dreaming (2026-10-29), then the 2026-10-30 round (dream interpretation, magical herbs).

## Daily round 2026-11-21 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| lucid-dreaming-getting-started.md | posted 2026-11-21 (linked, `?src=instagram`), fresh angle: the sleep-lab evidence is solid that lucid dreams happen in REM and can be learned; nightmare and creativity claims are less established, read the technique chapters and hold the promises to a lower bar | Lucid Dreaming |
| dream-interpretation-books.md | posted 2026-11-21 (linked, `?src=instagram`), fresh angle: sleep researchers study what dreaming is, not what a dream means; Zadra and Stickgold's loose-memory-links model as a counterweight to dictionaries (folklore); distressing dreams are for a doctor, not decoding | Dreams |

Every listed Clarity article has at least one Threads post. Next oldest: magical herbs (2026-10-30), then the 2026-11-01 round (Jung, feng shui, reiki).

## Daily round 2026-11-22 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| magical-herbs-for-beginners.md | posted 2026-11-22 (linked, `?src=instagram`), fresh angle: rosemary or cedar does the smoke-cleansing job without white sage's overharvesting and cultural problems | Herbalism |
| jung-archetypes-for-beginners.md | posted 2026-11-22 (linked, `?src=instagram`), fresh angle: a reading order (short intro, Memories Dreams Reflections, Four Archetypes, then the full volume); interpretive, not tested science | Psychology |

Every listed Clarity article has at least one Threads post. Next oldest: feng shui, reiki (2026-11-01), then the 2026-11-02 round onward.

## Daily round 2026-11-23 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| feng-shui-basics-for-beginners.md | posted 2026-11-23 (linked, `?src=instagram`), fresh angle: a hanging crystal reliably splits sunlight into moving spots of color; reason enough to hang one, the energy part is tradition, not fact | Feng Shui |
| reiki-self-healing-for-beginners.md | posted 2026-11-23 (linked, `?src=instagram`), fresh angle: the self-treatment hand positions need no attunement; an illustrated guide beats text; no controlled evidence it treats anything, a relaxation practice | Reiki |

Every listed Clarity article has at least one Threads post. Next oldest: the 2026-11-02 round onward.

## Daily round 2026-11-24 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| tarot-for-beginners.md | posted 2026-11-24 (linked, `?src=instagram`), fresh angle: a second guidebook does more than a third deck; two authors on one card show shared tradition vs one writer's view; cloth and pouch last; reflection, not prediction | Tarot |
| crystals-for-beginners.md | posted 2026-11-24 (linked, `?src=instagram`), fresh angle: some minerals fade in sunlight or dislike water, look a stone up in a field guide before a sunny window; a stand changes nothing about the stone | Crystals |

Every listed Clarity article has at least one Threads post. Next oldest: the 2026-11-03 round (sage smudging, sound healing) onward.

## Daily round 2026-11-25 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| sage-smudging-energy-cleansing.md | posted 2026-11-25 (linked, `?src=instagram`), fresh angle: the one thing worth buying once is the holder; no evidence smoke clears "negative energy", the ritual marks a fresh start, so clean and open a window | Spirituality |
| sound-healing-singing-bowls-for-beginners.md | posted 2026-11-25 (linked, `?src=instagram`), fresh angle: crystal bowl listings tie each bowl to a chakra with no evidence; you're buying a clearer, longer tone, worth it for playing for others or long sessions | Sound Healing |

Every listed Clarity article has at least one Threads post. Next oldest: the 2026-11-05 round onward (feng shui and reiki were repeated 2026-11-23; check the dated tables above).

## Daily round 2026-11-26 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| numerology-for-beginners.md | posted 2026-11-26 (linked, `?src=instagram`), fresh angle: work out your life path number by hand once before buying a book, it shows how the system is built; no evidence the number predicts anything, a reflection prompt | Numerology |
| oracle-cards-for-beginners.md | posted 2026-11-26 (linked, `?src=instagram`), fresh angle: general-guidance, archetype, animal and moon-astrology decks work differently; pick by the kind of reflection you want; prompts, not predictions | Oracle Cards |

Every listed Clarity article has at least one Threads post. Next oldest: shadow work, runes (2026-11-06), then the 2026-11-07 round onward.

## Daily round 2026-11-27 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| shadow-work-journaling-for-beginners.md | posted 2026-11-27 (linked, `?src=instagram`), fresh angle: when the workbook runs out, a notebook with numbered pages and an index; patterns only show when you can find what you wrote three months ago; reflection, not therapy | Shadow Work |
| runes-for-beginners.md | posted 2026-11-27 (linked, `?src=instagram`), fresh angle: the set's guidebook isn't the source, read the Poetic Edda; the alphabet is real history, stone-drawing divination is largely modern | Runes |

Every listed Clarity article has at least one Threads post. Next oldest: akashic records, aura reading (2026-11-07), then the 2026-11-08 round onward.

## Daily round 2026-11-28 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| akashic-records-for-beginners.md | posted 2026-11-28 (linked, `?src=instagram`), fresh angle: read a plain overview of the concept before committing to one teacher's ritual; no single agreed method; a belief system to explore, not a verified record | Spirituality |
| aura-reading-cleansing-for-beginners.md | posted 2026-11-28 (linked, `?src=instagram`), fresh angle: colors are only the vocabulary; guides teach the seeing as practice (soft focus, dim light, plain background); nothing can measure an aura, reflection not proof | Spirituality |

Every listed Clarity article has at least one Threads post. Next oldest: candle magic, I Ching (2026-11-08), then the 2026-11-09 round onward.

## Daily round 2026-11-29 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| candle-magic-for-beginners.md | posted 2026-11-29 (linked, `?src=instagram`), fresh angle: before any color chart it's an open flame; snuffer instead of blowing, heatproof holder, never unattended; colors are traditional associations | Spirituality |
| i-ching-for-beginners.md | posted 2026-11-29 (linked, `?src=instagram`), fresh angle: three coins, six tosses, built bottom up; an app skips the slow, deliberate part; a prompt for reflection, not a forecast | Spirituality |

Every listed Clarity article has at least one Threads post. Next oldest: sacred geometry, astrology (2026-11-09), then the 2026-11-10 round onward.

## Daily round 2026-11-30 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| sacred-geometry-for-beginners.md | posted 2026-11-30 (linked, `?src=instagram`), fresh angle: not one system but the same few shapes reinterpreted; the quadrivium was serious study long before crystal grids; the geometry is math, the meaning is interpretation | Sacred Geometry |
| astrology-for-beginners.md | posted 2026-11-30 (linked, `?src=instagram`), fresh angle: skip houses and aspects at first; a method book lets you watch placements turn into meanings; studies don't show charts beat chance, a vocabulary to think with | Astrology |

Every listed Clarity article has at least one Threads post. Next oldest: gift ideas, pendulum boards (2026-11-10), then the 2026-11-11 round onward.

## Daily round 2026-12-01 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.) Human Design (last 2026-11-01)
had been skipped by the earlier "next oldest" notes, so it went before pendulum boards.

| Article | Threads post | Topic |
|---|---|---|
| human-design-101-free-chart.md | posted 2026-12-01 (linked, `?src=instagram`), fresh angle: every book is written around the five types, so pull the free chart before buying one; not validated science, a journaling prompt not a verdict | Human Design |
| gift-ideas-tarot-astrology-human-design.md | posted 2026-12-01 (linked, `?src=instagram`), fresh angle: don't guess at stones for a crystal collector; a reference book or a geology pocket guide, no remedy claims | Gift Ideas |

Every listed Clarity article has at least one Threads post. Next oldest: pendulum boards (2026-11-10), then the 2026-11-11 round onward.

## Daily round 2026-12-02 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| pendulum-boards-mats-charts.md | posted 2026-12-02 (linked, `?src=instagram`), fresh angle: light tumbled-crystal pendulums wobble, hard to read on a chart with small sections, so people move to brass; the swing comes from your own hand, the answers are yours not the board's | Pendulum Divination |
| kabbalah-for-beginners.md | posted 2026-12-02 (linked, `?src=instagram`), fresh angle: not the red string bracelet; a centuries-old interpretive tradition built on the Tree of Life (ten Sefirot, 22 paths); start with a guide that maps them before the older texts | Kabbalah |

Every listed Clarity article has at least one Threads post. Next oldest: manipulation tactics (2026-11-11), then flameless candles, telescope (2026-11-12) onward.

## Daily round 2026-12-03 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| recognizing-manipulation-tactics.md | posted 2026-12-03 (linked, `?src=instagram`), fresh angle: forced teaming from The Gift of Fear, a stranger's "we're in this together"; the risk is talking yourself out of the uneasy feeling because it seems rude | Psychology |
| flameless-candles-smart-lighting-for-ritual.md | posted 2026-12-03 (linked, `?src=instagram`), fresh angle: a moving LED flame that throws light on walls and ceiling is what reads as real; a real flame for symbolism is a personal call; lighting changes mood, doesn't make a ritual work | Meditation (community) |

Every listed Clarity article has at least one Threads post. Next oldest: telescope (2026-11-12), then the 2026-11-13 round onward.

## Daily round 2026-12-04 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| telescope-stargazing-for-beginners.md | posted 2026-12-04 (linked, `?src=instagram`), fresh angle: binoculars and a star chart before any telescope; wide field makes finding easy (Moon's craters, Jupiter's moons, Pleiades); learning where things are matters more than optics; astronomy is science, astrology isn't | Astronomy |
| tarot-decks-after-your-first.md | posted 2026-12-04 (linked, `?src=instagram`), fresh angle: The Wild Unknown swaps scenes for spare animal and nature drawings, less story per card, better as a second or third deck; no deck makes readings more accurate | Tarot |

Every listed Clarity article has at least one Threads post. Next oldest: scrying (2026-11-13), then the 2026-11-14 round (tea leaf reading, Wheel of the Year) onward.

## Daily round 2026-12-05 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| scrying-for-beginners.md | posted 2026-12-05 (linked, `?src=instagram`), fresh angle: try it free first with a dark bowl of water, dim room, candle out of the reflection, 10-15 minutes, write down what you notice; what shows up comes from your own mind, not the future | Scrying |
| tea-leaf-reading-for-beginners.md | posted 2026-12-05 (linked, `?src=instagram`), fresh angle: loose tea, plain white sloping cup, no strainer, swirl three times and turn it over; most symbol meanings were written down by Victorian and Edwardian fortune-tellers; reflection, not a forecast | Tasseography |

Every listed Clarity article has at least one Threads post. Next oldest: Wheel of the Year (2026-11-14), then the 2026-11-15 round onward.

## Daily round 2026-12-06 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| wheel-of-the-year-yule-for-beginners.md | posted 2026-12-06 (linked, `?src=instagram`), fresh angle: a quiet Yule for one: lights off at sunset, one candle, write what to leave behind and what to grow; solstice around December 21, check the exact time; astronomy, no belief required | Winter Solstice |
| palmistry-for-beginners.md | posted 2026-12-06 (linked, `?src=instagram`), fresh angle: look at both palms side by side and notice differences before any meanings; writing hand read as now, the other as what you started with; no good evidence the lines predict anything | Palmistry |

Every listed Clarity article has at least one Threads post. Next oldest: Hermetic Principles (2026-11-15), then the 2026-11-16 round (chakras, enneagram) onward.

## Daily round 2026-12-07 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| hermetic-principles-the-kybalion.md | posted 2026-12-07 (linked, `?src=instagram`), fresh angle: the seven principles come from a 1908 book; the Corpus Hermeticum and Asclepius are much older and don't contain that framework; read them in a good translation and compare | Hermetic Principles |
| chakras-for-beginners.md | posted 2026-12-07 (linked, `?src=instagram`), fresh angle: the rainbow seven-chakra poster was largely shaped by 20th-century Western writers, older Indian texts don't agree on one list; no evidence they're energy centers; useful as a life-area checklist | Chakras |

Every listed Clarity article has at least one Threads post. Next oldest: enneagram (2026-11-16), then the 2026-11-17 round (yoga gear, astral projection) onward.

## Daily round 2026-12-08 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| enneagram-for-beginners.md | posted 2026-12-08 (linked, `?src=instagram`), fresh angle: skip the paid test, read all nine descriptions and notice the ones that make you uncomfortable; the modern system is 20th century, research support thin; a vocabulary, not a measurement | Enneagram |
| yoga-gear-for-meditation-practice.md | posted 2026-12-08 (linked, `?src=instagram`), fresh angle: choosing a mat: thick and soft if you mostly sit, kneel and stretch; firmer if you do standing poses; research supports modest flexibility and balance gains, not treatment claims | Meditation (community) |

Every listed Clarity article has at least one Threads post. Next oldest: astral projection (2026-11-17), then the 2026-11-18 round onward.

## Daily round 2026-12-09 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| astral-projection-getting-started.md | posted 2026-12-09 (linked, `?src=instagram`), fresh angle: sleep researchers link many out-of-body reports with sleep paralysis and the hypnagogic state, normal and harmless; it can be startling, it's common and passes; a dark quiet room and an eye mask are the only gear | Astral Projection |
| pendulum-dowsing-for-beginners.md | posted 2026-12-09 (linked, `?src=instagram`), fresh angle: the blind cup test; something real would beat chance over many tries, if it follows what you expect it drops to chance; free and more telling than any book | Pendulum Divination |

Every listed Clarity article has at least one Threads post. Next oldest: 2027 planners (2026-11-18), then the 2026-11-19 round (incense, meditation) onward.

## Daily round 2026-12-10 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts and the Movement post are in `../vonguul-picks/`.) The planners draft came out at
447 characters; it was replaced (select all, retype) with a 370-character version before posting.

| Article | Threads post | Topic |
|---|---|---|
| 2027-astrology-moon-planners-calendars.md | posted 2026-12-10 (linked, `?src=instagram`), fresh angle: the dates are astronomy and accurate, what a transit means has no controlled evidence; new to it? a moon wall calendar beats a daily planetary guide, a reason to pause at new and full moons | Astrology Threads (community) |
| incense-for-beginners-sticks-cones-holders.md | posted 2026-12-10 (linked, `?src=instagram`), fresh angle: backflow burners only work with cones that have a hole in the base, mostly for the look; open a window, never leave it unattended | Meditation |

Every listed Clarity article has at least one Threads post. Next oldest: meditation (2026-11-19), then the 2026-11-20 round onward.

## Daily round 2026-12-11 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| meditation-for-beginners.md | posted 2026-12-11 (linked, `?src=instagram`), fresh angle: try it free before buying a cushion; UCLA's Mindful Awareness Research Center has free guided meditations, not everyone gets something out of it; if you do and sitting hurts, then fix the seat | Meditation (community) |
| manifestation-law-of-attraction-for-beginners.md | posted 2026-12-11 (linked, `?src=instagram`), fresh angle: affirmations work as self-talk, not a signal to the universe; a mental note is easy to forget, a card you see gets read; the useful test is whether you did the next concrete thing | Manifestation |

Every listed Clarity article has at least one Threads post. Next oldest: moon phases (2026-11-20), then the 2026-11-21 round (lucid dreaming, dream interpretation) onward.

## Daily round 2026-12-13 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.) No 2026-12-12 round was run.

| Article | Threads post | Topic |
|---|---|---|
| moon-phases-lunar-rituals-for-beginners.md | posted 2026-12-13 (linked, `?src=instagram`), fresh angle: moon practices fade after the first month; a guided journal with one reflection prompt per phase keeps a next step; tides are real physics, the mood claims haven't held up; the pause every two weeks is the useful part | Moon Phases |
| lucid-dreaming-getting-started.md | posted 2026-12-13 (linked, `?src=instagram`), fresh angle: costs nothing to start tonight; a reality check (hands, clock twice) done often while awake starts showing up in dreams, often the moment lucidity kicks in; sleep-lab research backs the phenomenon, not the wellness promises | Lucid Dreaming |

Every listed Clarity article has at least one Threads post. Next oldest: dream interpretation (2026-11-21), then the 2026-11-22 round onward.

## Daily round 2026-12-14 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| dream-interpretation-books.md | posted 2026-12-14 (linked, `?src=instagram`), fresh angle: dream books split three ways (dictionaries as folklore, depth psychology, sleep science); none predict anything; as reflection, start with the depth-psychology approach | Dreams |
| magical-herbs-for-beginners.md | posted 2026-12-14 (linked, `?src=instagram`), fresh angle: craft herbs get their own labelled jars, never the spice shelf; craft-grade bags aren't held to food-safety standards, so the point is never mixing one up with a cooking herb | Herbalism |

Every listed Clarity article has at least one Threads post. Next oldest: Jung archetypes (2026-11-22), then the 2026-11-23 round onward.

## Daily round 2026-12-15 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts and the Tuesday Movement post are logged in `../vonguul-picks/`.)

| Article | Threads post | Topic |
|---|---|---|
| jung-archetypes-for-beginners.md | posted 2026-12-15 (linked, `?src=instagram`), fresh angle: the simplest practice is a notebook; pick one story you keep telling about yourself, which figure you play in it and which you never let yourself play; interpretive ideas, not tested science, a vocabulary not a diagnosis | Psychology |
| feng-shui-basics-for-beginners.md | posted 2026-12-15 (linked, `?src=instagram`), fresh angle: no controlled evidence furniture changes luck or money; the practical advice (clear entryway, bed with a view of the door) works as plain design; design habits with a philosophy attached | Feng Shui |

Every listed Clarity article has at least one Threads post. Next oldest: reiki (2026-11-23), then the 2026-11-24 round (tarot, crystals) onward.

## Daily round 2026-12-16 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| reiki-self-healing-for-beginners.md | posted 2026-12-16 (linked, `?src=instagram`), fresh angle: kits add a crystal wand; it's an optional extra for focusing attention, not a substitute for the hand positions, and the practice is traditionally taught with hands alone; no controlled evidence it treats anything, a relaxation practice | Reiki |
| tarot-for-beginners.md | posted 2026-12-16 (linked, `?src=instagram`), fresh angle: before buying a deck, spend time with free card meanings; tarot isn't for everyone; no evidence it predicts, a prompt for reflection; if it clicks, the licensed Rider-Waite, not a knockoff | Tarot |

Every listed Clarity article has at least one Threads post. Next oldest: crystals (2026-11-24), then the 2026-11-25 round onward.

## Daily round 2026-12-17 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts and the Thursday Movement post are logged in `../vonguul-picks/`.)

| Article | Threads post | Topic |
|---|---|---|
| crystals-for-beginners.md | posted 2026-12-17 (linked, `?src=instagram`), fresh angle: before a big collection, start with two (clear quartz and amethyst, on almost every first-crystal list) and notice whether it resonates; no controlled evidence beyond something to hold and focus on, a focus tool not a remedy | Crystals |
| sage-smudging-energy-cleansing.md | posted 2026-12-17 (linked, `?src=instagram`), fresh angle: no open flame in an apartment or dorm? a smoke-free spray isn't a lesser version; the point is deliberately clearing a space (clean, open a window, start fresh); no evidence it removes negative energy, the ritual marks a change | Spiritual Threads (community) |

Every listed Clarity article has at least one Threads post. Next oldest: sound healing (2026-11-25), then the 2026-11-26 round (numerology, oracle cards) onward.

## Daily round 2026-12-18 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.) The numerology post first came to 401
characters; it was retyped shorter (388) before Post.

| Article | Threads post | Topic |
|---|---|---|
| sound-healing-singing-bowls-for-beginners.md | posted 2026-12-18 (linked, `?src=instagram`), fresh angle: a bowl set flat on a hard table deadens its own tone; a cushion ring sized to the base lets it ring, often the difference between a dull and a sustained sound; a pleasant sound that can help you settle, not a cure | Sound Healing |
| numerology-for-beginners.md | posted 2026-12-18 (linked, `?src=instagram`), fresh angle: angel numbers (111, 444) are a newer idea, not classical numerology; no evidence sequences carry messages, noticing them more is an attention effect; a deck as a daily reflection prompt | Numerology |

Every listed Clarity article has at least one Threads post. Next oldest: oracle cards (2026-11-26), then the 2026-11-27 round onward.

## Daily round 2026-12-19 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts and the Saturday Movement post are logged in `../vonguul-picks/`.)

| Article | Threads post | Topic |
|---|---|---|
| oracle-cards-for-beginners.md | posted 2026-12-19 (linked, `?src=instagram`), fresh angle: no fixed 78-card system to memorize; each deck's booklet is the reference, so it's usable on day one; often suggested as a gentler start to card-based reflection; prompts, not predictions | Oracle Cards |
| shadow-work-journaling-for-beginners.md | posted 2026-12-19 (linked, `?src=instagram`), fresh angle: people buy a deep workbook, do one heavy session and stop; a few minutes of prompts a day is easier to keep up; reflection, not therapy, take bigger things to a licensed therapist | Shadow Work |

Every listed Clarity article has at least one Threads post. Next oldest: runes (2026-11-27), then the 2026-11-28 round onward.

## Daily round 2026-12-20 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.) The Akashic post first came to 413
characters; it was retyped shorter (377) before Post.

| Article | Threads post | Topic |
|---|---|---|
| runes-for-beginners.md | posted 2026-12-20 (linked, `?src=instagram`), fresh angle: a traditional set has 25 stones, the 25th blank for the unknowable; a set missing it or never mentioning it usually means the maker didn't look closely at the tradition; divination with stones is largely modern, a reflection tool | Runes |
| akashic-records-for-beginners.md | posted 2026-12-20 (linked, `?src=instagram`), fresh angle: knowing what to do is the hard part; a guide built on guided meditations and prayers gives a first exercise, not just theory; methods differ between teachers, nothing verified outside the belief system | Spirituality |

Every listed Clarity article has at least one Threads post. Next oldest: aura reading (2026-11-28), then the 2026-11-29 round onward.

## Daily round 2026-12-21 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.)

| Article | Threads post | Topic |
|---|---|---|
| aura-reading-cleansing-for-beginners.md | posted 2026-12-21 (linked, `?src=instagram`), fresh angle: read two authors on the same technique; what both describe (soft focus, dim light, plain background) is the shared part, the rest is often one author's own approach; nothing can measure an aura, reflection not proof | Spirituality |
| candle-magic-for-beginners.md | posted 2026-12-21 (linked, `?src=instagram`), fresh angle: beginners stack every layer at once (colors, oils, carving, moon phase, weekday); timing is a layer for once color, intention and fire safety feel comfortable; focusing an intention, not a proven effect | Spirituality |

Every listed Clarity article has at least one Threads post. Next oldest: I Ching (2026-11-29), then the 2026-11-30 round onward.

## Daily round 2026-12-22 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts and the Tuesday Movement post are logged in `../vonguul-picks/`.) The I Ching post first
came to 405 characters; it was retyped shorter (396) before Post.

| Article | Threads post | Topic |
|---|---|---|
| i-ching-for-beginners.md | posted 2026-12-22 (linked, `?src=instagram`), fresh angle: the Wilhelm/Baynes translation is dense and not a how-to; keep a step-by-step guide open next to it for the coin tosses and hexagrams, the old text stays the main read; a prompt for reflection, not a forecast | Spirituality |
| sacred-geometry-for-beginners.md | posted 2026-12-22 (linked, `?src=instagram`), fresh angle: learn four names first (Seed of Life, Flower of Life, Metatron's Cube, golden spiral) so a book or crystal grid is readable, not just pretty; the shapes are math, the meaning is up to people | Sacred Geometry |

Every listed Clarity article has at least one Threads post. Next oldest: astrology (2026-11-30), then the 2026-12-01 round onward.

## Daily round 2026-12-23 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts are in `../vonguul-picks/THREADS-POSTS.md`.) Both drafts first came out over 400
characters (411 and 405) and were retyped shorter (394 and 397) before Post.

| Article | Threads post | Topic |
|---|---|---|
| astrology-for-beginners.md | posted 2026-12-23 (linked, `?src=instagram`), fresh angle: find your birth time before buying a book; a free full chart needs exact date, time and place and every book refers back to it; studies haven't shown charts beat chance, something to think with | Astrology |
| human-design-101-free-chart.md | posted 2026-12-23 (linked, `?src=instagram`), fresh angle: judge a book by what it promises; "a framework to test" is worth reading, "your ideal partner and career" is a prompt at best; not validated science, a chart can suggest a question, not answer it | Human Design |

Every listed Clarity article has at least one Threads post. Next oldest: gift ideas (2026-12-01), then the 2026-12-02 round (pendulum boards, Kabbalah) onward.

## Daily round 2026-12-24 (fresh angles, oldest thread first)

Verified once each on the @offbahr profile. (Picks' 2 posts and the Thursday Movement post are logged in `../vonguul-picks/`.) 389 and 367 characters.

| Article | Threads post | Topic |
|---|---|---|
| gift-ideas-tarot-astrology-human-design.md | posted 2026-12-24 (linked, `?src=instagram`), fresh angle: buying for someone into Human Design, find out which teacher they follow before picking a book; brand new to it, send a free chart site instead; no evidence it predicts anything, a tool for reflection | Human Design |
| pendulum-boards-mats-charts.md | posted 2026-12-24 (linked, `?src=instagram`), fresh angle: one pendulum lives in a pouch, three or more tangle, so hang them; a board doesn't make it more accurate, the swing comes from your own hand, a way to notice what you already lean toward | Pendulum Divination |

Every listed Clarity article has at least one Threads post. Next oldest: Kabbalah (2026-12-02), then the 2026-12-03 round (manipulation tactics, flameless candles) onward.
