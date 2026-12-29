# Uro Changelog

Uro follows [semantic versioning](https://semver.org/) (`MAJOR.MINOR.PATCH`), as proposed in the design blog:

- **MAJOR**: breaking changes to grammar or core vocabulary.
- **MINOR**: new grammar or vocabulary that is backwards compatible.
- **PATCH**: fixes to spelling or tables, with no change in meaning.

While Uro is below `1.0`, any minor version may still contain breaking changes.

---

## Unreleased (0.8.0)

Goal: grow the vocabulary to at least 3000 different forms, and cover everything that Toki Pona, Basic English and Globish can say (see [`plans/v0.8.md`](../plans/v0.8.md)). It went from 2467 to 3027.

### Vocabulary

- 200 more English words lead to a Uro word that existed already, such as *rescue* (`salver`), *jail* (`prizon`), *disaster* (`katastrof`) and *wealthy* (`rich`).
- 571 new words, reviewed in [`plans/review_0.8.md`](../plans/review_0.8.md): 539 proposed forms kept, 32 changed. Uro now covers all words of Basic English, Globish and the *New General Service List* 1.2, and the main meaning of every Toki Pona word.
  - The body, nature, materials, things, properties and the metric units, such as `skelet`, `klada` (log), `zigel` (brick), `guma` (rubber), `ostriza` (blade), `kilometer`, `mild` (gentle) and `lepki` (sticky).
  - Actions, communication, society and conflict, such as `reager` (react), `zabaver` (entertain), `milost` (mercy), `burgmester` (mayor), `teritori`, `kugel` (bullet) and `vrak` (wreck).
  - Actions and properties from the *New General Service List*, such as `meriter` (deserve), `overwin` (overcome), `valoros` (valuable), `visibel`, `fiabel` (reliable) and `rojal`.
  - Ideas, society and things from the same list, such as `eksepzion` (exception), `tempo` (pace), `handwork` (craft), `mebel` (furniture), `kuvert` (envelope) and `turnir`.
  - Everyday words that ten new texts needed, for the house, health, repairs, nature and stories, such as `balkon`, `katar` (a cold), `skruklav` (spanner), `ventil` (valve), `hagel` (hail), `faro` (lighthouse) and `rukav` (sleeve).
- `operazion` now also means *surgery*.

### Grammar

- **Until**: `til` also joins two clauses (`Wait til je kom.`).
- **So … that**: `so` + adjective or adverb + `dat` (`To ar so kold dat we rester in de dom.`).

### Word formation

- New prefix `stif-` for step-relatives: `stifson` (stepson), `stifmama` (stepmother).

### Texts

- Ten new sample texts in `texts/`, two of each kind: news reports (`storm_in_the_old_town.md`, `night_train.md`), letters (`my_new_flat.md`, `letter_from_the_mountains.md`), instructions (`washing_machine.md`, `flat_tyre.md`), dialogues (`at_the_doctor.md`, `at_the_town_hall.md`) and stories (`the_lighthouse_keeper.md`, `the_bakers_apprentice.md`). They use all 140 words that they brought in.

---

## 0.7.0 (2026-12-29)

Goals: fill the gaps in the language specification, make the existing words follow it, and add the missing words of the 2000 most common English words (see [`plans/v0.7.md`](../plans/v0.7.md)). The vocabulary went from 1996 to 2467 different forms.

### Grammar

- **Participle and passive**: `-ado` on a verb stem makes an adjective for the resulting state (`skribado`, `brekado`), and `ar` + `-ado` makes the passive, with `per` for who did it. The variant is `oni` + verb. Eight words had the ending already, without a rule.
- **There is, there are**: `to haf`.
- **Relative clause with a preposition**: preposition + `ki` for people and `kual` for things (`de man mit ki je work`).
- **Mine, yours**: a possessive can stand alone (`Dis libre ar mi.`).
- **Clock times and dates**: `tri ur triti` (3:30), `op fif mai`. A noun after a number is plural, so `pre tri ano` in the examples became `pre tri anos`.
- **Compounds**: one word when both parts are nouns or verb roots of one syllable (`gastdom`, `slaprom`) or when the whole word is a loan (`regenbog`), otherwise two (`skola bus`). The rule used to say two words always.
- `komo`, `genug` and `ever` are now on the list of reserved words.
- The EBNF covers a subordinate clause at the start, indirect questions, compounds, `papa i mama`, `o … o`, `not … not`, `ambo … i`, participles and relative clauses with a preposition.
- Corrected: *again* is `od novo` in `grammar.md` §13 too; `-li` is the default adverb, not the optional one; the texts use the default `nos` after a preposition (`Ki fon nos`).

### Spelling

- **Breaking**: `zh` is gone. /ʒ/ is written `z`, as in `bagaz`.
- *qu* is always `ku`, with `kwestia` as the one exception.
- A *g* pronounced /dʒ/ stays `g` (`gin`, `mesage`); only a *j* pronounced /dʒ/ becomes `dj` (`djez`).
- `chemia` and `psichologi` keep their `ch`, as named exceptions.
- An *s* pronounced /z/ stays `s` in new words (`museum`, `president`). Older words with `z`, such as `muzik`, don't change.
- `cent` keeps its *c*, as the one exception.
- Capital letters are only for the start of a sentence and for names. Days, months and nationalities have a small letter.

### Vocabulary

- **Breaking**: 20 existing words changed, so that they follow the rules (see [`plans/review_0.7.md`](../plans/review_0.7.md)):
  - spelling: `kvitanz` → `kuitanz`, `etazh` → `etaz`, `zhaba` → `zaba`, `budjet` → `budget`, `manajement` → `management`, `manejor` → `manager`, `bransh` → `branch`, `sandvich` → `sandwich`
  - compounds: `bus stop` → `busstop`, `gast dom` → `gastdom`, `led krem` → `ledkrem`, `temp plan` → `tempplan`, `walk weg` → `walkweg`
  - verbs: `klimer` → `klim`, `floter` → `flot`, `protekter` → `proteger`, `elekter` → `eleger`
  - other: `naturli` → `naturalli`, `multi dank` → `mult dank`, `dolorios` → `doloros`
- 166 more English words lead to a Uro word that existed already, such as *purchase* (`kuper`), *journey* (`travel`) and *soil* (`tera`).
- 483 new words from the New General Service List, such as `pausa`, `limit`, `funkzion`, `inkom`, `znak`, `wunderbar`, `transport`, `reklama`, `vera`, `fabrik`, `atmosfera`, `krome`, `vistava` and `kern`. Uro now covers the whole list, apart from one word that is skipped on purpose.
- Two new sample texts in `texts/` that use the new rules: `old_factory.md` (dates, the passive, *there is*, *mine*) and `night_without_light.md` (clock times and the past).

---

## 0.6.0 (2026-12-28)

Goal: grow the vocabulary by theme, with words that most Europeans recognize. It went from 1543 to 1996 different forms.

### New words

501 new rows made with [uro-word-generator](https://github.com/skin27/uro-word-generator) and reviewed one by one in [`plans/review_0.6.md`](../plans/review_0.6.md): 443 proposed forms kept, 58 changed.

- 100 everyday words: `kapusta` (cabbage), `komar` (mosquito), `biziklet` (bicycle), `pasword`, `biblioteka` (library), and more.
- 100 international words: `internet`, `mikrofon`, `demokrazi`, `matematik`, `organizer` (organize), and more.
- 101 words for food and drinks: `salmon`, `malina` (raspberry), `pasta`, `led krem` (ice cream), `mineral water`, and more.
- 100 words for travel: `flug` (flight), `visa`, `gast dom` (guesthouse), `kamion` (truck), `vid karta` (postcard), and more.
- 100 words and short phrases for conversation: `hej` (hi), `multi plezant` (nice to meet you), `famili nom` (surname), `kolega` (colleague), `prezenter` (introduce), and more.

### Repository

- The tools moved to their own repository, [uro-word-generator](https://github.com/skin27/uro-word-generator): `tools/coverage.py`, `tools/lint.py`, `tools/kit.py` and the word lists. Mentions of `tools/` below and in `plans/` refer to the old place. `python -m uro_words` in that repository replaces them.

### Spelling

- `pizza` keeps its double letter, as a named exception next to `zoo` (see [`pronunciation.md`](pronunciation.md)).

---

## 0.5.0 (2026-11-01)

Goals: cover the Swadesh 207-word list, make the rules and the words agree, and grow the vocabulary to at least 1500 words (see [`plans/v0.5.md`](../plans/v0.5.md)). `python tools/coverage.py tools/swadesh207.txt` went from 66.3% to 100%.

### New words

- 100 new rows chosen from *A Conlanger's Thesaurus* (Annis 2014), reviewed in [`plans/review_0.5.md`](../plans/review_0.5.md): `kaval` (horse), `klima` (weather), `kniv` (knife), `brekfast`, `kral` (king), and more.
- 100 more rows from the same source, also reviewed: `wolf`, `barba` (beard), `lunch`, `kandel` (candle), and more.
- 100 more rows from the same source, also reviewed: `widow`, `leder` (leather), `tempel`, `tower`, and more.
- 100 more rows from the same source and from everyday gaps, also reviewed: `ketel` (kettle), `regal` (shelf), `weding`, `strega` (witch), and more.
- 100 more rows of everyday words, also reviewed: `silenz` (quiet), `botel` (bottle), `zhaba` (frog), `medsestra` (nurse), `plaja` (beach), and more. The vocabulary is now 1543 different forms, past the goal of 1500.
- Three new sample texts in `texts/` that use 83 of the new words: `king_and_beggar.md`, `day_at_grandfathers.md`, `bean_soup.md`. `tools/kit.py` now checks the sample texts against the tables too.

### Rule pass

- **Breaking, spelling**: `ie` is no longer /i/, and `ije` is gone; `ie` is now two syllables, like other vowel pairs (`pazient` = *pa-zi-ent*). `dinsden`, `klient`, `eksperienz`, `proprietar`, `seria`, `sientia`, `sientist`, `sozieti`.
- **Breaking, double letters**: a double letter is single, unless two word parts meet (`realli`). `halo`, `jelow`, `kener`, `kenis`, `rekener`, `ader`, `mesage`, `moni`, `tera`, `vanila`, `zigarete`. *call* is now `klamer`, because `appel` sounded like `apel` (apple).
- **Breaking, verbs**: the bare root is only for short Germanic verbs that English shares, and auxiliaries. Every other verb takes `-er`, apart from the named exceptions `dar` and `dir`. `admiter`, `permiter`, `eksister`, `failer`, `traveler`, `pusher`, `sercher`, `blaser`, `kapturer` (catch), `krazer`, `sorger`, `sparer`, `steker`, `trefer`, `treker`; and bare `slap` (sleep), `shek` (shake). The nouns `fail`, `travel`, `serch` and `tref` stay.
- **Words from English**: keep the English spelling when Uro can read every letter of it, otherwise spell by sound. `wik` (week).
- **Noun endings**: keep `-o`, `-a` or `-e` when the shared form has it and it helps people recognize the word.
- **One form, two meanings** is now allowed for all words, not only verbs, when a main language family does the same or the word class tells them apart.
- **`-er` for people**: the rule now covers nouns made from a Uro verb. Whole loans such as `lider` and `partner` keep their form.
- Other words: `akzion`, `teater`, `wiski`, `djez` (jazz), `dan` (then, was `then`), `duti` (20, was `vinti`), so the tens are now regular. `zoo` and `ja` stay, which closes those open points from 0.3.
- Corrected in `pronunciation.md`: `win` and `vin` can sound alike; the `sh` and `zh` notes; the source-spelling rows. The open points section is gone.
- The *cigarette* row had the language columns of *tobacco*.
- A negative order is `Not go!`; `grammar.md` still had `Ne go!`, from before `ne` was removed.
- New `tools/lint.py` checks the mechanical spelling rules.

### Swadesh list

- New `tools/swadesh207.txt`.
- 70 new words in `nature_time.md`, `food_body.md`, `home.md`, `adjectives.md` and `verbs.md`, reviewed one by one in [`plans/review_0.5.md`](../plans/review_0.5.md): 61 proposed forms kept, 9 changed: `kosti` (bone), `koleno` (knee), `grizer` (bite), `spit` (spit), `numerer` (count), `lago` (lake), `led` (ice), `bruler` (burn), `rund` (round).
- `rund` is both *around* and *round*, the one exception to the reserved list.
- `lingua` now means both *language* and *tongue*. `dors` is *back* as a body part; `retur` stays the adverb.

---

## 0.4.0 review (2026-10-31)

A word-by-word review of the 0.4 vocabulary, logged in [`plans/review_0.4.md`](../plans/review_0.4.md).

- **Default forms**: where the grammar allows two variants, the first is now the default used in courses, tables and texts; the second stays correct. Plural `-s`; past `haf` + verb (but `ared`, `hafed`, `kaned`); future `wil` + verb; adverb `-li`; possessives `tu`, `su`, `nos`; yes/no questions in `SVO` order; inversion after a question word, unless it is the object (`Wo ar de stazion?`, but `Ki ju vider?`); negative words replace `not` (`Je vider nulting.`). The sample text and examples follow.
- Out-of-date examples fixed: `bon matin`, `bon noht`, `dis noht`, `nul monni`, `durant de noht`.
- Core word pass: `rekenner` (recognize; know, knowledge and recognize now share a root), `konstrukzion` (building, like `konstruer`), `ekologi` (environment, pairs with `ekologik`; `medio` is now only *middle*), `kwestia` (question), `message` (message), `reserch` (research), `wrong` (wrong; *false* stays `fals`).
- New starter kit in `learn/`: a one-page grammar, the 1000 common words in frequency order, and five graded texts with Dutch, Portuguese and Polish beside them. `tools/kit.py` builds the word list and checks the kit against the tables.

- Nouns: `aktion` (action, was `aksion`), `suma` (amount, was `kuantiti`), `analisis` (analysis, was `analiz`), `pristup` (approach, was `aproch`).
- Verbs: `admit` (was `admiter`), `influer` (affect, was `afekter`), `permit` (allow, was `permiter`), `demander` (ask, was `frager`), `asumer` (assume, was `suposer`). *Wonder* follows *ask*: `demander se` (was `frager se`).
- Function words: `skoro` (almost, was `kuasi`), `langs` (along, was `long`; `long` stays the adjective), `tambjen` (also, was `auk`), `jak` (as, like, was `komo`; *as … as* is now `so … jak`, and `komo` stays *how*). The reserved list and the EBNF are updated.
- Nouns: `kondukt` (behavior, was `komportament`), `budova` (building, was `edifisio`), `kura` (care, was `sorg`; *worry* stays `sorg`).
- Verbs: `biter` (beat, hit, was `bater`), `devener` (become, was `werd`), `verer` (believe, was `kreder`).
- Adjective: `rodjen` (born, was `nat`).
- Conjunction: `ale` (but, however, was `ma`). The reserved list and the EBNF are updated.
- **Breaking spelling rule**: a Latin *c* before *e* or *i* is now written `z`, and `z` is pronounced /ts/ (as in German *Zentrum*, Italian *grazie*) or /z/. About 60 words were respelled, among them `ziti` (city, town), `zentrum`, `zentral`, `zivil`, `zitadin`, `dezember`, `zigarette`, `poliz`, `sozial`, `spezial`, `prozes`, `kapaziti`, `akzepter`, `dezider` / `dezision`, `produzer`, `reziver`, `plaz` (place, site; `in plaz fon`), `priz`, `serviz`, `zent` (100), `konduzer` (drive, lead). *sc* (`sijensa`) is unchanged.
- Other words: `kariera` (career, was `karijera`), `zenturi` (century, was `sekul`), `zertan` (certain, was `sert`), `stul` (chair, was `stol`), `okasion` (chance, was `shans`), `lader` (charge, was `lad`), `reklamer` (claim, was `afirmer`), `fermer` (close, was `kloz`).
- `delikt` (crime, was `krimen`), `rezer` (cut, was `tajer`), `design` (design, was `dizain`), `trots` (despite, was `malgre`; the reserved list and the EBNF are updated).
- `hund` (dog, was `dog`), `drop` (drop, was `las fal`), `emploje` (employee; *worker* stays `workor`), `enter` (enter, was `entrer`), `entero` (entire; *whole* stays `hel`), `medio` (environment, was `ambijent`), `ekologik` (environmental, was `ambijental`), `etabler` (establish, was `stabiler`), `ever` (ever, was `unka`), `eksist` (exist, was `eksister`).
- `pole` (field, was `kamp`), `flai` (fly, was `flig`), `sleder` (follow, was `folg`), `reziper` (get, receive, was `reziver`), `government` (was `guvern`), `terra` (ground, earth, was `tera`), `viser` (hang, was `hang`), `herz` (heart, was `kord`).
- New preposition `od` (from); `fon` now means only *of*. `od kando` (since) and `od novo` (again) follow. The reserved list and the EBNF are updated.
- `improver` (improve, was `meliorer`), `interviu` (was `intervju`), `problem` (issue, was `kestion`), `kuchnia` (kitchen, was `kuchin`), `kenner` (know, was `znar`; *recognize* is `rekenner`), `kennis` (knowledge, was `znanje`), `leger` (lay, put, set, was `leg`), `lider` (leader, was `shef`), `nivo` (level, was `nivel`), `liger` (lie, was `lig`), `multi` (a lot, was `mult`), `amer` (love, was `luber`).
- **Breaking**: the ending *-tion* / *-sion* is now `-zion` (`nazion`, `nazional`, `informazion`, `dezizion`, `stazion`, `televizion`, `internazional`, …), like Italian *-zione* and German *-tion*. word_formation.md and pronunciation.md are updated.
- **Breaking, comparison**: `plus` (more) and `de plus` (most), like French *plus / le plus* and Italian *più / il più*: `plus bon` (better), `de plus bon` (best), `plus tard` (later). `mer` and `mest` are gone; `min` / `minst` stay.
- **Breaking, negation**: `not` before the verb (`Je not vider.`), `no` as the answer, `not … not` for *neither … nor*. `ne` is gone. `nikdi` (never, was `nunka`).
- `mashina` (machine), `magazin` (magazine), `manajement` (management), `matrimonio` (marriage), `afer` (matter), `messager` (message), `monni` (money), `monat` (month), `matin` (morning), `noht` (night), `biuro` (office).
- `festa` (party), `pazient` (patient), `performer` / `performanz` (perform, performance), `fizikal` (physical), `plaza` (place, site; `in plaza fon`), `polizia` (police), `properti` (property), `objektiv` (purpose, the same word as goal).
- `pronto` (ready), `rekonozer` (recognize), `resercher` (research), `resurs` (resource), `rich` (rich), `strada` (road; *way* stays `weg`), `dir` (say, tell, was `sag`), `skena` (scene, stage), `sijentia` / `sijentist` (science, scientist), `shaker` (shake).
- `skin` (skin, was `pel`), `klang` (sound, was `zvuk`), `surza` (source), `etapa` (stage, phase), `ankora` (still, yet).
- **Breaking, subordinate clauses**: `dat` (that, like Dutch *dat*), `niz` (than, like Polish *niż*); `ke` stays for relative clauses, *what* and the compounds `pro ke`, `durant ke`, `al ke`. The reserved list and the EBNF are updated.
- `zu` (too, was `trop`), `multi` (very; *many, much* stay `mult`), `travel` (travel, trip, was `reis`), `krig` (war, was `vojna`), `watch` (watch, was `luk`), `breit` (wide, was `larg`), `win` (win, was `vinzer`), `okno` (window, was `fenestra`), `ano` (year, was `jar`).

---

## 0.4.0

Goal: cover the 1000 most common English words (see [`plans/v0.4.md`](../plans/v0.4.md)). Coverage is measured with `python tools/coverage.py`.

| Milestone | Coverage |
|-----------|---------:|
| 0.3.0 baseline | 30.9% |
| M1 function words | 37.5% |
| M2 verbs | 51.5% |
| M3 adjectives & adverbs | 62.9% |
| M4 everyday nouns | 76.2% |
| M5 international nouns | 98.8% |

The remaining 12 words are left out on purpose (*American, Congress, Democrat, Republican, attorney, yard, PM, Mr, Mrs, oh, yeah, ok*).

### Tooling (M0)
- New `tools/coverage.py` and `tools/top1000.txt` (the EF top 1000 English words).

### Grammar (M1)
- Conditional: `wud` + bare verb (`je wud go`, `je wud haf go`, `je wud kan go`). `if` clauses take the past for an unreal condition.
- `las` + object + bare verb (let): `Las nos go!`
- *Any* has no words of its own: `som` in questions and `if` clauses, `nul` with negation, `kada` for "any you like". `whatever` = `al ke`, `another` = `un alter`, `else` = `alter` after a pronoun.
- Negative words (`nul`, `nulting`, `nulun`, `nunka`) can be used with or without `ne` (2 variants); two negatives never cancel out. *Neither … nor* = `ne … ne`.
- New quantifiers `ambo` (both) and `vari` (several); adjectives `idem` (same), `tal` (such), `propri` (own).
- Degree words: `trop` (too), `genug` (quite, rather), `kuasi` (almost), `mem` (even).
- New prepositions: `trans` (across, beyond), `long` (along), `vers` (toward), `malgre` (despite), `segun` (according to), `inklusiv` (including), `in plas fon` (instead of). `in` / `eks` also mean *inside* / *outside*; `inter` also means *among*; `pre` + time means *ago*.
- Direction adverbs: `op` (up), `ab` (down, off), `weg` (away), `retur` (back), `avant` (ahead, forward).
- New conjunctions: `mem if` (although), `durant ke` (while), `fon kando` (since), `if` (whether), `o … o`, `ne … ne`, `ambo … i`.
- Question words: `ki` is also *whom*; `fon ki` is *whose*.
- Other adverbs: `unka` (ever, pairs with `nunka`), `just` (just), `un temp` (once), `samen` (together), `solo` (alone, also *only*), `bon` / `bonli` (well).
- The reserved word list and the EBNF include all new function words.

### International nouns (M5)
- New tables: [`society.md`](../basic/society.md) (35), [`work.md`](../basic/work.md) (26), [`media.md`](../basic/media.md) (42), [`leisure.md`](../basic/leisure.md) (17) and [`abstract.md`](../basic/abstract.md) (104), plus `kolor` in `colours.md`.
- Most words follow [`word_formation.md`](word_formation.md) §4: `informasion`, `sekuriti`, `teknologi`, `sistem`, `rezultat`, `kultur`.
- Nouns from Uro verbs by §3 (drop `-er`): `kres` (growth), `perd` (loss), `pens` (thought), `strel` (shot), `vid` (view), `spel` (game), `reserch` (research, *re-* + `serch`).
- Shared with an existing word, as in the main languages: `politik` (politics, policy, political), `histori` (history, story), `proses` (process, trial), `eleksion` (election, choice), `mir` (world, peace, like Russian *mir*), `film` (film, movie), `work` (work, job), `sorg` (worry, care), `problem` (problem, trouble).
- Two rows for two meanings: *party* (`parti` / `fest`), *race* (`korsa` / `rasa`), *rest* (`rest` / `repos`).
- New spelling rule in [`pronunciation.md`](pronunciation.md): *i* + *e* in two syllables is written `ije`, because `ie` is /i/. Earlier words were respelled: `klijent`, `pasijent`, `sijensist`, `proprijetar`, `ambijental`; new words use it too (`sosijeti`, `eksperijens`, `karijera`, `serija`).
- Fixed the 0.3 open point on Cyrillic letters in Latin transliterations (`[vrag]`, `[sestra]`, `[nikagda]`, `[togda]`, `[polovina]`).

### Everyday nouns (M4)
- New tables: [`people.md`](../basic/people.md) (44 rows), [`home.md`](../basic/home.md) (28), [`places.md`](../basic/places.md) (30) and [`health.md`](../basic/health.md) (10). Time words go to `nature_time.md` (13), body parts to `food_body.md` (6), and `sentiment`, `kalor`, `tref`, `peso` to `everyday.md`.
- Agent nouns take `-or` on the verb stem: `spelor` (player), `workor` (worker, employee), `trenor` (coach), `manejor` (manager). International ones keep their form: `direktor`, `profesor`, `instruktor`, `autor`.
- Like German *Mann* / *Frau*, Dutch *man* / *vrouw* and French *homme* / *femme*, `man` and `woman` also mean *husband* and *wife*.
- Compass points: `nord`, `sud`, `ost`, `west`; as modifiers they make the adjectives (`sud Europa`).
- Words shared with an existing meaning: `dom` (house, home), `karta` (map, card), `weg` (way, road), `siti` (city, town), `mort` (dead, death), `sena` (scene, stage), `publik` (public, audience), `personal` (personal, staff).
- Two meanings, two rows: *floor* (`pod`, surface / `etazh`, storey), *stage* (`sena` / `faza`), *drug* (`medikament` / `narkotik`).

### Adjectives & adverbs (M3)
- 36 new rows in `adjectives.md` and a new [`adjectives_international.md`](../basic/adjectives_international.md) with 62 international adjectives (`nasional`, `sosial`, `politik`, `publik`, `modern`, `posibel`, …).
- Pairs: `alto` / `bas` (high / low), `rano` / `tard` (early / late), `levo` / `pravo` (left / right), `ver` / `fals` (true / false, wrong), `korekt` (right, correct).
- One adjective where the families share one: `sekur` (safe, sure: German *sicher*, Swedish *säker*, Spanish *seguro*), `grand` (big, large, great), `hard` (hard, tough), `hel` (whole, entire).
- `aktual` means *current*, as in German *aktuell*, Polish *aktualny*, French *actuel* and Spanish *actual* (not English *actual*).
- *-ly* adverbs come from the adjective by grammar.md §6 (`klarli`, `normalli`). New adverb rows only for the irregular ones: `realli` (actually), `spesialli` (especially), `in efekt` (indeed), `kan ar` (perhaps), `mer tard` (later), `in kort` (soon), `dis nok` (tonight).
- `tools/coverage.py` counts an *-ly* adverb as covered when its adjective is in an adjectives table.

### Verbs (M2)
- 142 new rows in `verbs.md` (140 verbs; *lie* and *save* have two rows each, one per meaning).
- New [`word_formation.md`](word_formation.md) §5: Latin verbs take the shared Romance stem + `-er` (`aksepter`, `desider`, `ekspliker`, `kreater`, `identifiker`, `realizer`).
- Where the main language families use one verb for two English verbs, Uro does too: `porter` (carry, wear), `hold` (hold, keep), `leg` (put, lay, set), `konduser` (drive, lead), `paser` (pass, happen), `prober` (try, prove), `bater` (beat, hit), `aparer` (appear, seem), `kontroler` (control, check), `luk` (look, watch), `rester` (stay, remain), `treb` (need, require). Earlier verbs are reused for *talk* (`parler`), *tell* (`sag`) and *respond* (`responder`).
- Verb phrases: `las fal` (drop), `lever se` (rise), `frager se` (wonder), `ariver a` (reach). Derived verbs: `reznar` (recognize, from `znar`), `plener` (fill, from `plen`), `diskover` (discover, from `kover`), `remover` (remove, from `mover`).

### Vocabulary (M1)
- 54 new rows in `verbs.md`, `demonstrative.md`, `questions.md`, `conjunctions.md`, `prepositions.md` and `adverbs.md`.
- Existing rows now also list *these*, *those*, *somebody*, *everybody*, *thus*, *into*, *onto*, *upon* and *out*.

---

## 0.3.0

### Grammar
- New [`pronunciation.md`](pronunciation.md): letter-to-sound table, stress on the second-to-last syllable, and spelling rules for new words.
- New [`word_formation.md`](word_formation.md): affixes (`-ist`, `-or`, `-sion`, `-iti`, `-ism`, `-logi`, `-al`, `-ik`, `-iv`, `-li`, `non-`, `re-`, …), compounds, and a conversion table for international words.
- Object pronouns (`je` → `me`, `we` → `nos`; all others unchanged) and the reflexive `se`.
- Demonstratives `dis` / `dat` and quantifiers (`al`, `som`, `mult`, `poko`, `nul`, `kada`, `alter`).
- Adverbs: the bare adjective **or** `-li` (2 variants).
- Comparison: `mer` / `mest` / `min` / `minst` + adjective; `ke` (than); `so … komo` (as … as).
- Prepositions (`in`, `fon`, `a`, `op`, `mit`, `bez`, `pro`, `pre`, `post`, `eks`, …).
- Conjunctions: `i`, `o`, `ma`, `if`, `kando`, `komo`, and the universal subordinator `ke` (that / which / than).
- Question words: `ki`, `ke`, `wo`, `kando`, `komo`, `kuanto`, `kual`, `pro ke`; answers `ja` / `ne`.
- Verbs: a modal takes a bare verb (`je voler go`); causative `fakter` + object + verb; the imperative is the base form; the past of `ar` and `haf` is defined.
- Sample text: [`texts/north_wind_and_sun.md`](../texts/north_wind_and_sun.md).
- **Breaking**: the future suffix `-al` is removed (it clashed with the adjective suffix `-al` and created words like `goal` and `kanal`). The second future variant is now `go + verb`.
- **Breaking**: `on` is the default (gender-neutral) third-person singular; `ona` is the optional feminine form.
- Plural edge cases: nouns ending in `-s`/`-ks`/`-z`/`-sh`/`-ch` take `-es`, and nouns ending in `-i` take only `-s`.
- A list of reserved function words, so that new words do not clash with them.

### Vocabulary
- New tables: object pronouns, demonstratives & quantifiers, prepositions, conjunctions, question words, adverbs, phrases, everyday nouns, and travel & services.
- Verbs: 37 new verbs added.
- Numbers: tens (`triti` … `ninti`), `sent`, `mil`, `milion`, `miliard`, and ordinals (`prim`, `sekund`, then `-de`).
- **Breaking**: these words were changed to remove clashes:
  - `nos` (nose) → `nas`, because `nos` also means *our*.
  - `nein` (nine) → `nin`, because German speakers read *nein* as "no"; likewise `neinten` → `ninten`.
  - `ni` (never) → `nunka`, because it was too close to `ne` (not).
- **Breaking**: `c` is now used only in `ch`, so these spellings changed: `citi` → `siti`, `december` → `desember`, `dificil` → `difisil`, `facil` → `fasil`.
- `kneipe` (café) → `kafe`: rule 1 prefers the international word.

### Open points
- `jez`, `theater`, `whiski` and `zoo` do not yet follow the spelling rules (see [`pronunciation.md`](pronunciation.md)).
- Several existing tables have Cyrillic letters mixed into the Latin transliteration, e.g. `[vrаg]` in `basic.md` and `[sestrа]` in `family.md`.
- `ja` (yes) sits close to `je` (I) and `ju` (you), and Polish, Czech and Russian speakers read *ja* as "I". `da` (Slavic, Romanian) is the alternative.
- `vinti` (20) breaks the regular `-ti` pattern of the tens (`triti`, `firti`, …). `duti` is the regular alternative.

---

## 0.2.0 (repository, 2023–2026)

- Grammar specification with an EBNF ([`grammar.md`](grammar.md)).
- "At most two variants" principle.
- Plurals `-s` or `-i`.
- Past tense `haf + verb` or `-ed`; future tense `wil + verb` or `-al`.
- Pronouns `je`, `ju`, `on`, `ona`, `to`, `we`, `oni` and possessives.
- Verb classes: bare root or `-er`.
- Vocabulary tables with comparisons across European languages.

## 0.1.0 (design blog, January 2023)

The first design, published in the Medium series *URO: A new language for Europe*:

- 26-letter alphabet; spelling rules (`x` → `ks`, `q` → `ku`, `y` → `i`/`j`, `-le` → `-el`, no double final letters).
- SVO word order; articles `de` and `un`; gender-neutral by default.
- Plural `-s`/`-es`; invariant adjectives before the noun.
- Adverbs end in `-li` (`happi` → `happili`).
- Past tense `-id`, future tense `-os`.
- Capital letters only for names.
- Numbers `un` … `ten`.
- Word derivation rules: international word, then common root, then a familiar word, then English.
