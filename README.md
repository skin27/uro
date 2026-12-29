# Uro

A constructed language for Europe

## Rules

The basic rules for the construction of new words is as follows

1. Use the international form if available.
2. Otherwise use the common root from European languages
3. Otherwise use a familiar word (commonly known)
4. Otherwise use the English word

### Orthography & Phonetics

Each letter or digraph (`ch`, `sh`) always has the same sound, so a word is read as it is written. A few letters have one accepted alternative, such as `w` (/w/ or /v/) and `z` (/ts/ or /z/). See **[`grammar/pronunciation.md`](grammar/pronunciation.md)** for the full letter-to-sound table, stress rule and spelling rules.

- **`k` vs `c`**: Always use `k` for the hard `/k/` sound (e.g. `kalendar`, `klub`, `koktail`, `blanko`). Use `s` for `/s/` (e.g. `sol`, `sistem`). A Latin `c` before *e* or *i* becomes `z`, pronounced /ts/ or /z/ (e.g. `ziti`, `dezember`, `zigarete`, `sozial`). `c` is only used in `ch` for `/tʃ/` (e.g. `chiko`, `chika`).
- **`i` vs `y`**: Do not use `y` for vowel sounds; use `i` instead, both at the end of words (e.g. `famili`, `ziti`, `enemi`, `universiti`, `wiski`) and internally (e.g. `sistem`).
- **Stress**: always on the second-to-last syllable (`VI-der`, `ka-LEN-dar`).

### Grammar & Morphology (Max 2 Variants)

Unlike strictly schematic languages such as Esperanto that enforce a single artificial suffix for every part of speech, Uro intentionally preserves a natural European feel by allowing **at most two valid variants** for morphological and syntactic forms.

See **[`grammar/grammar.md`](grammar/grammar.md)** for the full grammar specification (including EBNF syntax rules). Where there are two variants, the default is what courses, tables and texts use:

- **Word Order**: `SVO` (Subject–Verb–Object) in statements, while questions can invert (see below), with invariant adjectives always before the noun (`novo dom`).
- **Articles**: Invariant `un` (a/an) and `de` (the).
- **Noun Plurals (2 variants)**: `-s` by default (`libres`, `ninios`), or `-i` (`brati`, `domi`).
- **Pronouns & Possessives**: Personal pronouns ([`pronoun/personal_pronoun.md`](pronoun/personal_pronoun.md)), object pronouns `me`/`nos` and reflexive `se` ([`pronoun/object_pronoun.md`](pronoun/object_pronoun.md)), and possessives ([`pronoun/possessive_pronoun.md`](pronoun/possessive_pronoun.md)).
- **Verbs & Tenses (2 variants)**:
  - Base forms use either bare roots (`hor`, `go`, `work`) or `-er` (`vider`, `parler`, `speler`, `jester`).
  - Past: `haf vider` by default, or `videred` (`ared`, `hafed`, `kaned` for *was*, *had*, *could*). Future: `wil vider` by default, or `go vider`. Conditional: `wud vider`.
  - Modals take a bare verb (`Je voler go.`); `las` + object + verb means *let* (`Las nos go!`); the imperative is the base form (`Go!`).
  - Passive: `ar` + verb stem + `-ado` (`De libre ar skribado`), or `oni` + verb (2 variants). *There is* is `to haf`.
- **Adverbs & Comparison**: `-li` by default, or the bare adjective (`rapidli` / `rapid`); `plus` / `de plus` / `min` / `minst` + adjective, `niz` = than.
- **Prepositions**: `in`, `fon` (of), `od` (from), `a` (to), `op` (on), `mit` / `bez` (with/without), `pro` (for), `pre` / `post` (before/after), `trans` (across), `vers` (toward), `trots` (despite), …
- **Conjunctions**: `i`, `o`, `ale`, `if`, `dat` (that), `ke` (which, who) and `niz` (than); compounds such as `mem if` (although) and `durant ke` (while).
- **Negation**: `not` placed before the verb (`je not vider`); the answer is `no`. Negative words such as `nulting` and `nikdi` replace `not` by default (`je vider nulting`), or can keep it (2 variants).
- **Questions (2 variants)**: yes/no questions use `SVO?` by default (`Ju parler Uro?`), or inversion (`Parler ju Uro?`). After a question word the default is inversion (`Wo ar de stazion?`), unless the question word is the object (`Ki ju vider?`). Question words `ki`, `ke`, `wo`, `kando`, `komo`, `kuanto`, `kual`, `pro ke`.
- **Word Formation**: international affixes (`-ist`, `-zion`, `-iti`, `-ik`, `non-`, `re-`, …) and a conversion table for international words; compounds are two words, or one when both parts are short (`gastdom`); see [`grammar/word_formation.md`](grammar/word_formation.md).

The language is versioned; see [`grammar/changelog.md`](grammar/changelog.md) and the plan for version 0.8 in [`plans/v0.8.md`](plans/v0.8.md). Sample texts with English translations are in [`texts/`](texts/): [*The North Wind and the Sun*](texts/north_wind_and_sun.md), [*The King and the Beggar*](texts/king_and_beggar.md), [*A Day at Grandfather's*](texts/day_at_grandfathers.md), [*Bean Soup*](texts/bean_soup.md), [*The Exhibition in the Old Factory*](texts/old_factory.md) and [*A Night Without Light*](texts/night_without_light.md). Ten newer texts show news reports, letters, instructions, dialogues and stories: [*Storm in the Old Town*](texts/storm_in_the_old_town.md), [*The Night Train Is Back*](texts/night_train.md), [*My New Flat*](texts/my_new_flat.md), [*A Letter from the Mountains*](texts/letter_from_the_mountains.md), [*The Washing Machine*](texts/washing_machine.md), [*How to Mend a Tyre*](texts/flat_tyre.md), [*At the Doctor*](texts/at_the_doctor.md), [*At the Town Hall*](texts/at_the_town_hall.md), [*The Lighthouse Keeper*](texts/the_lighthouse_keeper.md) and [*The Baker's Apprentice*](texts/the_bakers_apprentice.md).

## Learn Uro

The starter kit is in [`learn/`](learn/):

- [`learn/grammar.md`](learn/grammar.md): Uro on one page, using the default forms
- [`learn/words.md`](learn/words.md): the 1000 most common words, most frequent first
- [`learn/texts.md`](learn/texts.md): five graded texts, side by side with English, Dutch, Portuguese and Polish

Uro is a work in progress. The grammar and core words aren't stable before 1.0, so the kit can change with them.

## Tools

This repository contains only the language. New words are made with [uro-word-generator](https://github.com/skin27/uro-word-generator), which reads the rules and tables here, proposes words for review and adds the accepted ones. It also checks the spelling of all words, measures how many common English words Uro covers, and rebuilds [`learn/words.md`](learn/words.md).

## Vocabulary

Examples of the vocabulary can be found in the various markdown files:

- **Basics**:
  - [`basic/basic.md`](basic/basic.md) — Core everyday vocabulary
  - [`basic/international.md`](basic/international.md) — International words
  - [`basic/everyday.md`](basic/everyday.md) — Everyday nouns (person, thing, place, money, language…)
  - [`basic/travel.md`](basic/travel.md) — Travel & services
  - [`basic/people.md`](basic/people.md) — People & roles
  - [`basic/home.md`](basic/home.md) — Home, things & materials
  - [`basic/places.md`](basic/places.md) — Places & directions
  - [`basic/health.md`](basic/health.md) — Health
  - [`basic/society.md`](basic/society.md) — Society, politics & law
  - [`basic/work.md`](basic/work.md) — Business, money & work
  - [`basic/media.md`](basic/media.md) — Knowledge, media & technology
  - [`basic/leisure.md`](basic/leisure.md) — Arts, sport & leisure
  - [`basic/abstract.md`](basic/abstract.md) — Abstract nouns
  - [`basic/phrases.md`](basic/phrases.md) — Greetings & useful phrases
  - [`basic/adjectives.md`](basic/adjectives.md) — Common adjectives & opposites
  - [`basic/adjectives_international.md`](basic/adjectives_international.md) — International adjectives (`-al`, `-ik`, `-iv`, …)
  - [`basic/adverbs.md`](basic/adverbs.md) — Adverbs of time, place & degree; yes/no
  - [`basic/prepositions.md`](basic/prepositions.md) — Prepositions
  - [`basic/conjunctions.md`](basic/conjunctions.md) — Conjunctions
  - [`basic/questions.md`](basic/questions.md) — Question words
  - [`basic/nature_time.md`](basic/nature_time.md) — Time, nature, animals & world
  - [`basic/food_body.md`](basic/food_body.md) — Food, drink & body parts
  - [`basic/colours.md`](basic/colours.md) — Colours
  - [`basic/family.md`](basic/family.md) — Family & kinship
  - [`basic/daysofweek.md`](basic/daysofweek.md) — Days of the week
  - [`basic/months.md`](basic/months.md) — Months of the year
  - [`basic/seasons.md`](basic/seasons.md) — Seasons
- **Pronouns**:
  - [`pronoun/personal_pronoun.md`](pronoun/personal_pronoun.md) — Personal pronouns
  - [`pronoun/object_pronoun.md`](pronoun/object_pronoun.md) — Object & reflexive pronouns
  - [`pronoun/possessive_pronoun.md`](pronoun/possessive_pronoun.md) — Possessive pronouns
  - [`pronoun/demonstrative.md`](pronoun/demonstrative.md) — Demonstratives & quantifiers
- **Verbs**:
  - [`verbs/verbs.md`](verbs/verbs.md) — Common core verbs
  - [`verbs/to_be.md`](verbs/to_be.md) — Present conjugation of *to be* (`ar`)
  - [`verbs/to_have.md`](verbs/to_have.md) — Present conjugation of *to have* (`haf`)
- **Numbers**:
  - [`numbers/numbers.md`](numbers/numbers.md) — Numerals, tens, hundreds & ordinals

These files contain:

1. **English** word
2. **Uro (M)** — **Canonical specification** (Manually curated pan-European vocabulary)
3. **Uro (AI)** — Historical/comparative baseline (AI-generated via ChatGPT)
4. **Other languages** — Reference comparison across 16 European languages (Germanic, Romance, and Slavic)
