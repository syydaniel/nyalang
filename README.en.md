# Nya, a cat language

<!-- series:head 由 syydaniel/skills 生成，请到那边改 -->
<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/syydaniel/syydaniel/main/assets/banner/nyalang-dark.svg"><img src="https://raw.githubusercontent.com/syydaniel/syydaniel/main/assets/banner/nyalang-light.svg" width="100%" alt="猫猫语：我造的一门猫的语言"></picture>
<!-- /series:head -->

[中文](README.md)

Nya is a language I made up. Every word in it is written as a cat.

[![The translator: a sentence in English comes out as a row of cats](.github/preview.jpg)](https://syydaniel.github.io/nyalang/demo/translate.html)

[Open the translator](https://syydaniel.github.io/nyalang/demo/translate.html), type something in English, and you get a row of cats. It tells you how each one was put together, and it can read the sentence out loud.

It began as a silly mode on my homepage that turns all the text into cats. The dictionary kept growing, so it moved out into its own repository.

## Reading a cat

Take *waro*, river. *Wa* is water and *ro* is flow. The cat has the same two marks on its forehead, a wave and an arrow.

There are sixteen of these marks. Plastic is *maninu*: made, not, life. Put "small" in front and you have *pimaninu*, microplastic. Home is *pone*, a place with feeling.

The other parts mean something too:

- the ears are the first consonant
- the eyes are the first vowel
- the whiskers count the syllables
- a curled tail means it already happened
- a line across the face means "not"

The one with its eyes closed is *nya*, the purr. It goes at the end of every sentence.

## A sentence

```
I study water in rivers.
Mi re   waromi ni   wa o        wimi   nya.
I SUBJ  rivers in   water OBJ   study  purr
```

The verb comes last. Cats have four paws, so Nya counts in base 4. There 6 is written 12, so you say "one two", *wun-nyu*.

The full grammar, all sixteen marks and how to add words are in [GRAMMAR.md](GRAMMAR.md). There is also a [dictionary](https://syydaniel.github.io/nyalang/demo/dictionary.html) with 3,200 cats in it.

## Using it

It isn't on npm. Copy the `nya/` folder into your project. It has no dependencies.

```js
import { translate } from './nya/nya.mjs';
import { renderCatText } from './nya/script.mjs';

translate('Research journey');       // "Romi o wimu"
renderCatText('Research journey');   // a row of cats, as SVG
```

To run the demo pages locally, `npm run demo` and open `http://localhost:8080/demo/`.

MIT. Have fun.
