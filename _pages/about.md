---
permalink: /
title: "Iuliia Zaitova"
excerpt: "AI Research Engineer working on post-training and evaluation of multilingual speech and language models. PhD candidate in Computational Linguistics at Saarland University."
seo_title: "Iuliia Zaitova, Speech, NLP, and AI Research"
author_profile: true
layout: accordion
redirect_from:
  - /about/
  - /about.html
---

I am Iuliia (you-lee-yah) Zaitova, an AI Research Engineer and a PhD candidate in Computational Linguistics at [Saarland University](https://www.uni-saarland.de/en/department/lst.html) (thesis submitted, awaiting defense). I post-train and evaluate multilingual speech and language models with SFT, RL, and DPO, and I design the evaluation that checks whether those changes improve behavior, not just metrics. The work focuses on multilingual representations and on non-compositional and figurative language. Previously I was an Applied Scientist intern at Amazon (Alexa TTS), where I post-trained a production multilingual TTS model and built the evaluation framework used to validate the resulting behavioral changes.

## Research

- **Post-training and evaluation** of generative speech and language models (SFT, RL, DPO; pairwise and ablation-based checks that behavior actually changed). [Idiom speech translation](/projects/idiom-s2t/) (ACL 2025).
- **Multilingual and cross-lingual representation learning.** [Attention on multiword expressions](https://aclanthology.org/2025.findings-naacl.228/) (NAACL 2025).
- **Non-compositional and figurative language,** especially in speech-to-text. [idiom_s2t](https://github.com/IuliiaZaitova/idiom_s2t).

## News

- **June 2026.** Joined Diabolocom as AI Research Engineer.
- **May 2026.** PhD thesis submitted: *Cross-Linguistic Analysis of Microsyntactic Units in Slavic Languages: Computational and Empirical Perspectives*.
- **January 2026.** Completed an Applied Scientist internship at Amazon (Alexa TTS), July 2025–January 2026: post-trained a production multilingual TTS model (SFT then RL) and designed the evaluation framework used to check behavioral change.
- **2025.** [It's Not a Walk in the Park! Challenges of Idiom Translation in Speech-to-text Systems](https://aclanthology.org/2025.acl-long.1512/) at ACL 2025.
- **2025.** [Attention on Multiword Expressions: A Multilingual Study of BERT-based Models with Regard to Idiomaticity and Microsyntax](https://aclanthology.org/2025.findings-naacl.228/) in Findings of NAACL 2025.

## Work

**AI Research Engineer (speech / TTS), [Diabolocom](https://www.diabolocom.com)**, June 2026–present. I benchmark open multilingual TTS systems for call-center synthesis, focusing on dialogue-turn consistency, voice cloning, and inference-time pronunciation correction for named entities. I am extending language coverage with supervised fine-tuning, followed by RL-based post-training.

**Applied Scientist Intern, Amazon (Alexa TTS)**, July 2025–January 2026. Post-trained a production multilingual TTS model (SFT then RL) and designed the evaluation framework used to check behavioral change.

## Selected work

<div class="work-cards">
  <article class="work-card">
    <h3>Did it get the idiom? Meaning-aware GRPO for German to English translation</h3>
    <p>Meaning-aware GRPO for idiom translation (Qwen3-4B, custom Halo environment, rule + LLM-judge reward): idiom meaning accuracy 66% → 74% on held-out idioms; public models, data and eval.</p>
    <p><a href="https://huggingface.co/spaces/izaitova/halo-idiom-rl">Demo</a> <a href="https://huggingface.co/izaitova/Qwen3-4B-Instruct-2507-idiom-grpo">GRPO</a> <a href="https://huggingface.co/izaitova/Qwen3-4B-Instruct-2507-idiom-sft">SFT</a> <a href="https://huggingface.co/datasets/izaitova/halo-idiom-de-en">Dataset</a> <a href="https://github.com/IuliiaZaitova/halo/tree/work/idiom_rl_project">Code</a></p>
  </article>
  <article class="work-card">
    <h3><a href="/projects/idiom-s2t/">Idiom speech translation — evaluating ST systems on non-compositional language (ACL 2025)</a></h3>
    <p>Speech-to-text systems drop sharply on idioms and often fall back to literal translations, even when text MT and LLMs do not.</p>
    <p><a href="/projects/idiom-s2t/">Project</a> <a href="https://aclanthology.org/2025.acl-long.1512/">Paper</a> <a href="https://github.com/IuliiaZaitova/idiom_s2t">Code</a></p>
  </article>
  <article class="work-card">
    <h3>Multilingual TTS post-training (Amazon, Alexa TTS)</h3>
    <p>Post-trained a production multilingual TTS model (SFT then RL) and designed the evaluation framework used to check behavioral change.</p>
  </article>
  <article class="work-card">
    <h3>Attention on multiword expressions — how fine-tuning shifts BERT attention to idioms and microsyntax (NAACL 2025)</h3>
    <p>Fine-tuned multilingual BERT models for part-of-speech tagging, dependency relations, named entity recognition, and topic classification, then measured how that fine-tuning changes attention to multiword expressions. English checkpoints are linked here; the repository lists the German, Dutch, Polish, Russian, and Ukrainian models.</p>
    <p><a href="https://aclanthology.org/2025.findings-naacl.228/">Paper</a> <a href="https://github.com/IuliiaZaitova/mwe-attention">Code</a> <a href="https://huggingface.co/izaitova/bert-large-cased-upos">UPOS</a> <a href="https://huggingface.co/izaitova/bert-large-cased_deprel">DepRel</a> <a href="https://huggingface.co/izaitova/bert-large-cased_ner">NER</a> <a href="https://huggingface.co/izaitova/bert-large-cased-topic_classification">Topic</a></p>
  </article>
  <article class="work-card">
    <h3>Slavic fixed expressions — a cross-lingual inventory of non-compositional units</h3>
    <p>A cross-lingual inventory of non-compositional microsyntactic units in six Slavic languages.</p>
    <p><a href="https://huggingface.co/datasets/izaitova/slavic_fixed_expressions">Dataset</a></p>
  </article>
</div>

All papers are on the [publications](/publications/) page.
