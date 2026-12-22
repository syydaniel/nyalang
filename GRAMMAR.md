# Nya grammar

Everything here is what [`nya/nya.mjs`](nya/nya.mjs) actually does. If the two ever disagree, trust the code.

## Sounds

Consonants are `m n p r w y`, with the clusters `ny mr pr`. Vowels are `a i u e o`. A syllable is `(C)V`, sometimes closed by `n` or `r`. That is enough to sound like a cat that has just been fed.

## Sixteen marks

A content word is built from one or more of these. Each mark has a drawing, which goes on the cat's forehead, and a syllable, which goes into the word.

| mark | syllable | mark | syllable |
| --- | --- | --- | --- |
| self | mi | place, ground | po |
| water | wa | life, plant | nu |
| flow, move | ro | change, time | pe |
| big | wo | many | mu |
| small | pi | speak, sound | pa |
| see, know | wi | heart, feeling | ne |
| light | ri | being, cat | mau |
| made | ma | not | ni |

Put them side by side and you get words:

```
river         water + flow                 waro
world         big + place                  wopo
study         see + self                   wimi
research      see + many                   wimu
journey       flow + self                  romi
home          place + feeling              pone
photograph    light + made                 rima
plastic       made + not + life            maninu
microplastic  small + made + not + life    pimaninu
```

Small closed-class words (`I`, `the`, `and`, `in`, `not`, question words) and `hello` are irregular and have to be learned: *mi, na, pa, ni, nim, nyao*. `Cat` is *mau* because of course it is.

About 900 words in the dictionary have a composition written by hand. The rest are split up automatically from Latin and Greek roots and common affixes. If a word can't be split, its sound is derived from its spelling, so the same English word always gives the same Nya word. Near-synonyms can end up sounding the same.

## Word order

The verb goes last. The subject takes *re*, the object takes *o*, and English prepositions move behind the noun.

```
I study water in rivers.
Mi re   waromi ni   wa o        wimi   nya.
I SUBJ  rivers in   water OBJ   study  purr
```

| | rule | example |
| --- | --- | --- |
| articles | *a* and *an* are dropped. *The* is dropped in a sentence and kept in a label | The world is big → *wopo wo*, "The world" → *na wopo* |
| plural | *-mi* on the noun | cats → *maumi* |
| "to be" | dropped | the cat is big → *mau wo* |
| negation | *ni-* on the verb | I do not study → *mi re niwimi* |
| end of sentence | the purr, *nya* | |

Labels and titles without a verb keep the English order. A phrase like "Research journey" counts as having one, because *research* can be a verb.

## Numbers

Base 4, one paw per digit, zero to three toes showing. The digits are *pim, wun, nyu, pri*.

```
1  wun        4  wun-pim
2  nyu        6  wun-nyu
3  pri        9  nyu-wun
```

## Writing

Each word is one cat, drawn by [`nya/script.mjs`](nya/script.mjs).

| part | what it says |
| --- | --- |
| ears | first consonant |
| eyes | first vowel |
| whiskers | number of syllables |
| forehead | the marks above |
| tail | tense: up for now, curled for past, straight for future, a flick for ongoing |
| a second kitten | plural |
| a raised paw | question |
| a line across the face | negation |

Names aren't turned into cats. They are spelled out in the NyaGlyph font, where every letter is a small cat drawing.

## Adding words

Put the composition in `CONCEPTS` in [`nya/logogram.mjs`](nya/logogram.mjs), then rebuild the dictionary. It samples the word list that ships with macOS, so run it on a Mac if you want the same 3,200 entries.

```bash
npm run lexicon
```

To rebuild the font you need fontTools:

```bash
pip install fonttools brotli
npm run font
```

## Files

```
nya/nya.mjs            words, grammar, translate()
nya/logogram.mjs       the sixteen marks and what each word is made of
nya/script.mjs         draws the cats
nya/lexicon.json       the dictionary, generated
nya/build-lexicon.mjs  generates it
font/                  the letter font and its build script
demo/                  translator, dictionary, a small playground
```
