# 猫猫语 Nya

<!-- series:head 由 syydaniel/skills 生成，请到那边改 -->
<picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/syydaniel/syydaniel/main/assets/banner/nyalang-dark.svg"><img src="https://raw.githubusercontent.com/syydaniel/syydaniel/main/assets/banner/nyalang-light.svg" width="100%" alt="猫猫语：我造的一门猫的语言"></picture>
<!-- /series:head -->

[English](README.en.md)

猫猫语是我造的一门语言，一个词写出来就是一只猫。

[![翻译页：打一句英文，出来一排猫](.github/preview.jpg)](https://syydaniel.github.io/nyalang/demo/translate.html)

[打开翻译页](https://syydaniel.github.io/nyalang/demo/translate.html)，打一句英文，它就变成一排猫，下面还会告诉你每只猫是怎么来的，也能念给你听。

我最早是给自己的个人主页做着玩的，那边有个「猫语」模式，切过去整页的字都变成猫。后来词越加越多，就单独拿出来放在这里了。

## 怎么认一只猫

拿「河」来说，猫猫语念 *waro*。*wa* 是水，*ro* 是流动，会流动的水就是河。它脑门上画的也是这两个记号：一道波浪，一个箭头。

这样的记号一共十六个。塑料是「做出来的、没有生命的东西」，念 *maninu*；前面加一个「小」，*pimaninu*，就是微塑料。家是「有感情的地方」，*pone*。

别的地方也有讲究：

- 耳朵的形状，是这个词的第一个辅音
- 眼睛，是第一个元音
- 胡子有几根，就有几个音节
- 尾巴卷起来，说的是过去的事
- 脸上划一道斜线，是「不」

闭着眼睛的那只出现在句子最后，念 *nya*。每句话说完都要呼噜一声。

## 说一句试试

```
I study water in rivers.
Mi re     waromi ni   wa o      wimi   nya.
我（主语） 河     里   水（宾语） 研究   呼噜
```

动词放在最后，这点有点像日语。猫有四只爪子，所以数数是四进制的。6 写成四进制是 12，就念「一二」，*wun-nyu*。

完整的语法、十六个记号和怎么加新词，都写在 [GRAMMAR.md](GRAMMAR.md)（英文）。也可以直接翻[词典](https://syydaniel.github.io/nyalang/demo/dictionary.html)，里面有三千二百只猫。

## 用在自己的网页里

没有发到 npm，把 `nya/` 这个文件夹拷过去就能用，不需要装别的东西：

```js
import { translate } from './nya/nya.mjs';
import { renderCatText } from './nya/script.mjs';

translate('Research journey');       // "Romi o wimu"
renderCatText('Research journey');   // 一排猫，SVG
```

想在自己电脑上看演示页，在仓库里跑 `npm run demo`，再打开 `http://localhost:8080/demo/`。

许可是 MIT。
