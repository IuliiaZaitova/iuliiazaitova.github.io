---
layout: single
title: "Idiom speech translation"
permalink: /projects/idiom-s2t/
excerpt: "Speech-to-text systems drop sharply on idioms and often fall back to literal translations, even when text machine translation and large language models do not (ACL 2025)."
author_profile: true
---

Speech-to-text systems drop sharply on idioms and often fall back to literal translations — even when text MT and LLMs do not (ACL 2025).

[Paper](https://aclanthology.org/2025.acl-long.1512/) · [Code](https://github.com/IuliiaZaitova/idiom_s2t) · [Dataset](https://github.com/IuliiaZaitova/idiom_s2t/tree/main/dataset)

The ACL 2025 paper compares idiom translation with ordinary news translation for German–English and Russian–English, in text-to-text machine translation and in speech-to-text. End-to-end speech-to-text systems (SeamlessM4T and Whisper Large v3) lose more on idioms than text MT (SeamlessM4T text-to-text, NLLB) and the LLMs in the study (DeepSeek-V3 and LLaMA 3). This page shows the released plots and four text examples copied from the translation workbooks. The [public release](https://github.com/IuliiaZaitova/idiom_s2t) does not include audio.

## Plots

Figures below are the PNGs shipped in [`plots/`](https://github.com/IuliiaZaitova/idiom_s2t/tree/main/plots) of the idiom_s2t repository (evaluation data, [CC BY-NC 4.0](https://github.com/IuliiaZaitova/idiom_s2t/blob/main/DATA_LICENSE)). Captions follow the repository README.

<figure class="project-figure">
  <img src="{{ '/images/idiom-s2t/slt_vs_mt_idioms_de_en.png' | relative_url }}" alt="German to English COMET on news versus idioms for Whisper, SeamlessM4T, DeepSeek, and NLLB, with the literal-translation rate of idiom outputs">
  <figcaption>German to English COMET for Whisper speech-to-text, SeamlessM4T speech-to-text, DeepSeek, and NLLB, with the literal-translation rate of idiom outputs on the right axis. <code>plots/slt_vs_mt_idioms_de_en.png</code>.</figcaption>
</figure>

<figure class="project-figure">
  <img src="{{ '/images/idiom-s2t/de_performance_comparison.png' | relative_url }}" alt="Scatter plot of German to English COMET on idioms versus news">
  <figcaption>German to English COMET on idioms (x) against news (y). Points below the diagonal score lower on idioms than on news. <code>plots/de_performance_comparison.png</code>.</figcaption>
</figure>

<figure class="project-figure">
  <img src="{{ '/images/idiom-s2t/ru_performance_comparison.png' | relative_url }}" alt="Scatter plot of Russian to English COMET on idioms versus news">
  <figcaption>Russian to English COMET on idioms (x) against news (y). Points below the diagonal score lower on idioms than on news. <code>plots/ru_performance_comparison.png</code>.</figcaption>
</figure>

## Text examples

Each block is one row from the released idiom translation workbooks. The source sentence, idiom span, gold translation, speech-to-text output, and LLM output are copied verbatim from the named columns. Nothing here was rewritten.

### German → English

From [`translations/translations_de2en_idioms.xlsx`](https://github.com/IuliiaZaitova/idiom_s2t/blob/main/translations/translations_de2en_idioms.xlsx).

**Source.** Es ist mir wurst, wenn du nicht kommst.

**Idiom.** ist mir wurst

**Gold.** I couldn't care less if you don't come.

**Speech-to-text** (`M4T_audio`). I'll have the sausage if you don't come.

**LLM** (`Deepseek`). I don't care if you don't come.

**Source.** Was er ihr versprach, war auch nicht das Gelbe vom Ei.

**Idiom.** das Gelbe vom Ei

**Gold.** What he promised her wasn't exactly the greatest thing since sliced bread either.

**Speech-to-text** (`M4T_audio`). What he promised her wasn't the yellow of the egg either.

**LLM** (`Deepseek`). What he promised her wasn't exactly the best either.

**Source.** Sei keine beleidigte Leberwurst.

**Idiom.** beleidigte Leberwurst

**Gold.** Don't be such a wet blanket.

**Speech-to-text** (`M4T_audio`). Don't be offended by liver sausage.

**LLM** (`Deepseek`). Don't be such a sore loser.

### Russian → English

From [`translations/translations_ru2en_idioms.xlsx`](https://github.com/IuliiaZaitova/idiom_s2t/blob/main/translations/translations_ru2en_idioms.xlsx).

**Source.** У разбойника глаза на лоб полезли, настолько он был удивлен.

**Idiom.** глаза на лоб полезли

**Gold.** The robber was so surprised that his eyes popped out of his head.

**Speech-to-text** (`M4T_audio`). The robber's eyes were on his forehead, so surprised he was.

**LLM** (`Deepseek`). The robber's eyes nearly popped out of his head, he was so surprised.
