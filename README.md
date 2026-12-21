<!-- benchmarks:begin -->
<!-- Generated from the benchmark data; do not edit by hand. -->

<a id="top"></a>

<h1>Leading AI in <br>Predictive, Generative, and Agentic AI.</h1>

Benchmark data read on December 21, 2026; FutureX and Social Simulation Arena on December 18, 2026.

[Overview](#overview-cards) · [Featured](#featured) · [fev-bench](#fev-bench) · [EnergyBench by Foretec](#energybench) · [ImageJevBench](#imagejevbench) · [ImageJevBench Box Track](#imagejevbench-box-track) · [JevBench](#jevbench) · [TabH2O](#tabh2o) · [FutureX](#futurex) · [Social Simulation Arena](#social-simulation-arena)

<a id="overview-cards"></a>

## Overview

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="readme/carousel-8-overview-dark.png">
  <img src="readme/carousel-8-overview.png" alt="All benchmark results as cards">
</picture>

| Category | Rank | Benchmark | Model |
| --- | --- | --- | --- |
| Generative | #1 | JevBench | H2O-Lightning-27B |
| Generative | #1 | ImageJevBench | H2O-Lightning-31B |
| Agentic | #1 | Social Simulation Arena | H2O AI Super Agent |
| Agentic | #3 | Social Simulation Arena | H2O AI Marina |
| Predictive | #4 | fev-bench | TimeH2O-v1 |
| Agentic | #5 | FutureX | H2O AI Super Agent |
| Predictive | #5 | TALENT | TabH2O |
| Predictive | #7 | TabArena | TabH2O |

<a id="featured"></a>

## H2O vs Major AI Labs

### #1 JevBench

*Generative AI · Decision models*

**H2O-Lightning-27B**

<table width="560">
<tr><td colspan="3" width="560">Decision models get a situation and typed questions and must return calibrated answers, scored on intelligence, calibration, speed and cost. A 27B model with open weights, in its JevBench mode.</td></tr>
<tr>
<td width="186" align="center" valign="top"><b><code>91.34</code></b><br><sub>CAPABILITY SCORE</sub></td>
<td width="186" align="center" valign="top"><b><code>0.32s</code></b><br><sub>LATENCY INCL. NETWORK</sub></td>
<td width="186" align="center" valign="top"><b><code>$0.046</code></b><br><sub>PER 1,000 DECISIONS</sub></td>
</tr>
<tr><td colspan="3" width="560"><a href="https://benchmarkheaven.com/jev-models">Leaderboard</a> · <a href="https://benchmarkheaven.com/jev-models/methodology">How it scores</a> · <a href="https://h2o.ai/blog/2026/h2o-lightning-jevbench">H2O blog post</a> · <a href="https://huggingface.co/h2oai/h2o-lightning-27b">Model card</a></td></tr>
</table>

**Capability** · Higher is better

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="readme/carousel-1-jevbench-dark.png">
  <img src="readme/carousel-1-jevbench.png" alt="JevBench capability by model" width="560">
</picture>

| Rank | Company | Model | Capability |
| ---: | --- | --- | ---: |
| **1** | **H2O.ai** | **H2O-Lightning-27B v2.0** | **91.34** |
| 1 | AWS | Strands Decider v2 31B | 90.40 |
| 1 | TypeSafe AI | Jev 1.16.0 | 89.40 |
| 27 | Perplexity | pplx-decider-v1.3 | 84.40 |
| 64 | Liquid AI | d1-ultra | 80.50 |
| 103 | Cloudflare | Clef | 75.30 |
| 301 | Qwen | Qwen3-Reranker-4B | 44.70 |

### #1 ImageJevBench

*Generative AI · Image decision models*

**H2O-Lightning-31B**

<table width="560">
<tr><td colspan="3" width="560">Image decision models answer typed questions about a picture and must return calibrated answers, scored on intelligence, calibration, speed and cost. An open-weights model.</td></tr>
<tr>
<td width="186" align="center" valign="top"><b><code>80.88</code></b><br><sub>CAPABILITY SCORE</sub></td>
<td width="186" align="center" valign="top"><b><code>0.59s</code></b><br><sub>LATENCY INCL. NETWORK</sub></td>
<td width="186" align="center" valign="top"><b><code>$0.075</code></b><br><sub>PER 1,000 DECISIONS</sub></td>
</tr>
<tr><td colspan="3" width="560"><a href="https://benchmarkheaven.com/image-jev-bench">Leaderboard</a> · <a href="https://benchmarkheaven.com/jev-models/methodology">How it scores</a> · <a href="https://huggingface.co/h2oai/h2o-lightning-31b">Model card</a></td></tr>
</table>

**Capability** · Higher is better

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="readme/carousel-2-imagejevbench-dark.png">
  <img src="readme/carousel-2-imagejevbench.png" alt="ImageJevBench capability by model" width="560">
</picture>

| Rank | Company | Model | Capability |
| ---: | --- | --- | ---: |
| **1** | **H2O.ai** | **H2O-Lightning-31B** | **80.88** |
| 8 | TypeSafe AI | Jev 1.13.0 + images | 72.44 |
| 15 | OpenAI | GPT-6 Luna | 62.90 |
| 23 | Cloudflare | Clef | 58.10 |
| 25 | Qwen | Visual-Jev (Qwen3.5-4B) | 56.70 |
| 36 | Liquid AI | d1-3B | 47.80 |

### #1 Social Simulation Arena

*Agentic AI · Social forecasting*

**H2O AI Super Agent** · **#3 H2O AI Marina**

<table width="560">
<tr><td colspan="3" width="560">Entrants forecast the next public release of poll, sentiment and attention series. Forecasts are locked before the answer exists and scored against the published number.</td></tr>
<tr>
<td width="186" align="center" valign="top"><b><code>68.27</code></b><br><sub>PAIRWISE WIN RATE</sub></td>
<td width="186" align="center" valign="top"><b><code>87</code></b><br><sub>QUESTIONS ANSWERED</sub></td>
<td width="186" align="center" valign="top"><b><code>+29.28</code></b><br><sub>AHEAD OF ANTHROPIC</sub></td>
</tr>
<tr><td colspan="3" width="560"><a href="https://social-simulation-arena.com/#leaderboard">Leaderboard</a> · <a href="https://h2o.ai/products/h2ogpte">Enterprise h2oGPTe</a> · <a href="https://h2oai.github.io/marina/">H2O AI Marina</a></td></tr>
</table>

**Pairwise win rate** · Higher is better

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="readme/carousel-3-social-simulation-arena-dark.png">
  <img src="readme/carousel-3-social-simulation-arena.png" alt="Social Simulation Arena pairwise win rate by model" width="560">
</picture>

| Rank | Company | Model | Pairwise win rate |
| ---: | --- | --- | ---: |
| **1** | **H2O.ai** | **H2O AI Super Agent** | **68.27** |
| 2 | Apodex | Apodex-FutureFlow | 67.83 |
| **3** | **H2O.ai** | **H2O AI Marina** | **61.42** |
| 9 | Anthropic | Claude Sonnet 5 · web+sfc | 38.99 |
| 10 | Google | Gemini 3.1 Pro · web | 37.75 |
| 13 | OpenAI | GPT-5.6 Luna · web+sfc | 35.53 |
| 14 | DeepSeek | DeepSeek V4 Pro · web+sfc | 34.43 |

### #2 EnergyBench by Foretec

*Predictive AI · Energy forecasting*

**TimeH2O-v1**

<table width="560">
<tr><td colspan="3" width="560">Day-ahead electricity forecasting in six European zones, scored every day against the grid operators&#x27; own figures. Ranked by Elo on the board&#x27;s default view (all zones, all four targets) over 80 live days to December 21. Data and scores: CC BY 4.0.</td></tr>
<tr>
<td width="186" align="center" valign="top"><b><code>1183</code></b><br><sub>ELO</sub></td>
<td width="186" align="center" valign="top"><b><code>73.80%</code></b><br><sub>WIN RATE</sub></td>
<td width="186" align="center" valign="top"><b><code>67.80%</code></b><br><sub>SKILL SCORE</sub></td>
</tr>
<tr><td colspan="3" width="560"><a href="https://energybench.live/">Leaderboard</a> · <a href="https://energybench.live/methodology.html">How it scores</a> · <a href="https://huggingface.co/h2oai/timeh2o-v1">Model card</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></td></tr>
</table>

**Elo** · Higher is better

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="readme/carousel-4-energybench-dark.png">
  <img src="readme/carousel-4-energybench.png" alt="EnergyBench Elo by model" width="560">
</picture>

| Rank | Company | Model | Elo |
| ---: | --- | --- | ---: |
| 1 | AWS | Chronos-3 (Small) + covariates | 1230.00 |
| **2** | **H2O.ai** | **TimeH2O-v1 + covariates** | **1183.00** |
| 3 | The Forecasting Company | t0-gamma + covariates | 1176.00 |
| 4 | Google | TimesFM 3 + covariates | 1161.00 |
| 5 | Mistral AI | Timestral + covariates | 1158.00 |
| 12 | NX-AI | TiRex-2 + covariates | 1084.00 |
| 26 | Datadog | Toto 2.0 (1B) | 966.00 |

### #3 ImageJevBench Box Track

*Generative AI · Image boxes*

**H2O-Lightning-4B v1.4.1**

<table width="560">
<tr><td colspan="3" width="560">Models answer with a bounding box and a confidence. Ranks are among 20 ranked systems, scored on 300 public items (546 sealed items are held back for official runs). A preview track: it does not change ImageJevBench&#x27;s own ranking.</td></tr>
<tr>
<td width="186" align="center" valign="top"><b><code>84.90</code></b><br><sub>CAPABILITY</sub></td>
<td width="186" align="center" valign="top"><b><code>0.28s</code></b><br><sub>MEDIAN LATENCY</sub></td>
<td width="186" align="center" valign="top"><b><code>$0.096</code></b><br><sub>PER 1,000 BOXES</sub></td>
</tr>
<tr><td colspan="3" width="560"><a href="https://benchmarkheaven.com/image-jev-bench#box-track">Leaderboard</a> · <a href="https://benchmarkheaven.com/jev-models/methodology">How it scores</a> · <a href="https://huggingface.co/h2oai/h2o-lightning-4b">Model card</a></td></tr>
</table>

**Capability** · Higher is better

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="readme/carousel-5-imagejevbench-box-track-dark.png">
  <img src="readme/carousel-5-imagejevbench-box-track.png" alt="ImageJevBench Box Track Capability by model" width="560">
</picture>

| Rank | Company | Model | Capability |
| ---: | --- | --- | ---: |
| 1 | Z.ai | GLM-4.6V | 89.47 |
| 2 | Qwen | Qwen3-VL-32B Instruct | 85.27 |
| **3** | **H2O.ai** | **H2O-Lightning-4B v1.4.1** | **84.90** |
| 4 | Anthropic | Claude Haiku 5.5 | 78.81 |
| 5 | Google | Gemma 4 31B IT | 76.44 |
| 8 | TypeSafe AI | Jev 1.14.0 | 75.71 |
| 11 | OpenAI | GPT-6 Luna | 70.70 |
| 19 | Microsoft | Florence-2-large | 28.95 |

### #4 fev-bench

*Predictive AI · Time-series forecasting*

**TimeH2O-v1**

<table width="560">
<tr><td colspan="3" width="560">Zero-shot forecasting on real time series across many domains and frequencies, scored by probabilistic accuracy against a seasonal-naive baseline. 108.8M parameters.</td></tr>
<tr>
<td width="186" align="center" valign="top"><b><code>84.30%</code></b><br><sub>WIN RATE</sub></td>
<td width="186" align="center" valign="top"><b><code>50.80%</code></b><br><sub>SKILL SCORE</sub></td>
<td width="186" align="center" valign="top"><b><code>108.8M</code></b><br><sub>PARAMETERS</sub></td>
</tr>
<tr><td colspan="3" width="560"><a href="https://huggingface.co/spaces/autogluon/fev-bench">Leaderboard</a> · <a href="https://arxiv.org/abs/2509.26468">fev-bench paper</a> · <a href="https://huggingface.co/h2oai/timeh2o-v1">Model card</a></td></tr>
</table>

**Win rate** · Higher is better

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="readme/carousel-6-fev-bench-dark.png">
  <img src="readme/carousel-6-fev-bench.png" alt="fev-bench win rate by model" width="560">
</picture>

| Rank | Company | Model | Win rate |
| ---: | --- | --- | ---: |
| 1 | AWS | Chronos-3 (Large) | 94.50% |
| **4** | **H2O.ai** | **TimeH2O-v1** | **84.30%** |
| 6 | Mistral AI | Timestral-209M | 81.40% |
| 8 | The Forecasting Company | t0-gamma | 78.40% |
| 10 | Google | TimesFM-3 | 73.50% |
| 14 | Datadog | Toto-2.0-2.5B | 63.00% |
| 24 | IBM | FlowState | 46.30% |
| 27 | Salesforce | Moirai-2.0 | 40.40% |

### #5 FutureX

*Agentic AI · Future prediction*

**H2O AI Super Agent**

<table width="560">
<tr><td colspan="4" width="560">Agents predict real-world events before they resolve, with a new board every week, scored once the answers are known. H2O AI Super Agent has earned 28 FutureX medals (11 first places) across 49 weekly boards entered.</td></tr>
<tr>
<td width="140" align="center" valign="top"><b><code>#5</code></b><br><sub>2026 DEC. WEEK 1</sub></td>
<td width="140" align="center" valign="top"><b><code>28</code></b><br><sub>FUTUREX MEDALS</sub></td>
<td width="140" align="center" valign="top"><b><code>11</code></b><br><sub>FIRST PLACES</sub></td>
<td width="140" align="center" valign="top"><b><code>21 / 49</code></b><br><sub>BOARDS WITH A MEDAL</sub></td>
</tr>
<tr><td colspan="4" width="560"><a href="https://futurex.live/">Leaderboard</a> · <a href="https://arxiv.org/abs/2508.11987">FutureX paper</a> · <a href="https://h2o.ai/products/h2ogpte">Enterprise h2oGPTe</a></td></tr>
</table>

**Overall score** · Higher is better

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="readme/carousel-7-futurex-dark.png">
  <img src="readme/carousel-7-futurex.png" alt="FutureX overall score by agent" width="560">
</picture>

| Rank | Company | Model | Overall score |
| ---: | --- | --- | ---: |
| 1 | — | SenseFlow | 58.16 |
| 2 | Indiv. AI Researcher | DIVE-Forecast\_v2 | 57.42 |
| 3 | Indiv. AI Researcher | OPS-Agentic-Search\_S10.2 | 55.46 |
| 4 | Indiv. AI Researcher | OPS-Agentic-Search\_S10.7 | 54.89 |
| **5** | **H2O.ai** | **H2O AI Super Agent - Forecaster** | **54.69** |
| **6** | **H2O.ai** | **H2O AI Super Agent - Forecaster** | **54.56** |
| 7 | Indiv. AI Researcher | OPS-Agentic-Search\_S8 | 54.42 |
| 8 | — | dot (ChatGPT) | 54.24 |

[↑ Back to top](#top)

## The benchmarks in detail

<a id="fev-bench"></a>

### #4 fev-bench

*Predictive AI · Time-series forecasting*

**TimeH2O-v1**

<table width="560">
<tr><td colspan="3" width="560">Zero-shot forecasting on real time series across many domains and frequencies, scored by probabilistic accuracy against a seasonal-naive baseline. 108.8M parameters.</td></tr>
<tr>
<td width="186" align="center" valign="top"><b><code>84.30%</code></b><br><sub>WIN RATE</sub></td>
<td width="186" align="center" valign="top"><b><code>50.80%</code></b><br><sub>SKILL SCORE</sub></td>
<td width="186" align="center" valign="top"><b><code>108.8M</code></b><br><sub>PARAMETERS</sub></td>
</tr>
<tr><td colspan="3" width="560"><a href="https://huggingface.co/spaces/autogluon/fev-bench">Leaderboard</a> · <a href="https://arxiv.org/abs/2509.26468">fev-bench paper</a> · <a href="https://huggingface.co/h2oai/timeh2o-v1">Model card</a></td></tr>
</table>

**Win rate · top 10** · Higher is better

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="readme/fev-bench-dark.png">
  <img src="readme/fev-bench.png" alt="fev-bench top 10 models by win rate" width="560">
</picture>

| Rank | Company | Model | Score |
| ---: | --- | --- | ---: |
| 1 | AWS | Chronos-3 (Large) | 94.50% |
| 2 | AWS | Chronos-3 (Base) | 92.50% |
| 3 | Continuous Intelligence | ci-proto | 84.60% |
| **4** | **H2O.ai** | **TimeH2O-v1** | **84.30%** |
| 5 | Predict.ai | TSFM-1-224M | 84.10% |
| 6 | Mistral AI | Timestral-209M | 81.40% |
| 7 | YHat Labs | ChakraTS-OS-10M | 78.70% |
| 8 | The Forecasting Company | t0-gamma | 78.40% |
| 9 | Abel AI Lab | Simons-297M | 75.60% |
| 10 | Google | TimesFM-3 | 73.50% |

[↑ Back to top](#top)

<a id="energybench"></a>

### #2 EnergyBench by Foretec

*Predictive AI · Energy forecasting*

**TimeH2O-v1**

<table width="560">
<tr><td colspan="3" width="560">Day-ahead electricity forecasting in six European zones, scored every day against the grid operators&#x27; own figures. Ranked by Elo on the board&#x27;s default view (all zones, all four targets) over 80 live days to December 21. Data and scores: CC BY 4.0.</td></tr>
<tr>
<td width="186" align="center" valign="top"><b><code>1183</code></b><br><sub>ELO</sub></td>
<td width="186" align="center" valign="top"><b><code>73.80%</code></b><br><sub>WIN RATE</sub></td>
<td width="186" align="center" valign="top"><b><code>67.80%</code></b><br><sub>SKILL SCORE</sub></td>
</tr>
<tr><td colspan="3" width="560"><a href="https://energybench.live/">Leaderboard</a> · <a href="https://energybench.live/methodology.html">How it scores</a> · <a href="https://huggingface.co/h2oai/timeh2o-v1">Model card</a> · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></td></tr>
</table>

**Elo · top 10** · Higher is better

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="readme/energybench-dark.png">
  <img src="readme/energybench.png" alt="EnergyBench top 10 entries by Elo" width="560">
</picture>

| Rank | Company | Model | Score |
| ---: | --- | --- | ---: |
| 1 | AWS | Chronos-3 (Small) + covariates | 1230.00 |
| **2** | **H2O.ai** | **TimeH2O-v1 + covariates** | **1183.00** |
| 3 | The Forecasting Company | t0-gamma + covariates | 1176.00 |
| 4 | Google | TimesFM 3 + covariates | 1161.00 |
| 5 | Mistral AI | Timestral + covariates | 1158.00 |
| 6 | AWS | Chronos-2 + covariates | 1150.00 |
| 7 | Tafsut-FM | Tafsut-FEV + covariates | 1139.00 |
| 8 | YHat Labs | ChakraTS-OS-10M + covariates | 1136.00 |
| 9 | Foretec | LightGBM (lgbm\_prod) | 1129.00 |
| 10 | The Forecasting Company | t0-beta + covariates | 1112.00 |

[↑ Back to top](#top)

<a id="imagejevbench"></a>

### #1 ImageJevBench

*Generative AI · Image decision models*

**H2O-Lightning-31B**

<table width="560">
<tr><td colspan="3" width="560">Image decision models answer typed questions about a picture and must return calibrated answers, scored on intelligence, calibration, speed and cost. An open-weights model.</td></tr>
<tr>
<td width="186" align="center" valign="top"><b><code>80.88</code></b><br><sub>CAPABILITY SCORE</sub></td>
<td width="186" align="center" valign="top"><b><code>0.59s</code></b><br><sub>LATENCY INCL. NETWORK</sub></td>
<td width="186" align="center" valign="top"><b><code>$0.075</code></b><br><sub>PER 1,000 DECISIONS</sub></td>
</tr>
<tr><td colspan="3" width="560"><a href="https://benchmarkheaven.com/image-jev-bench">Leaderboard</a> · <a href="https://benchmarkheaven.com/jev-models/methodology">How it scores</a> · <a href="https://huggingface.co/h2oai/h2o-lightning-31b">Model card</a></td></tr>
</table>

**Capability · top 10** · Higher is better

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="readme/imagejevbench-capability-dark.png">
  <img src="readme/imagejevbench-capability.png" alt="ImageJevBench top 10 models sorted by capability" width="560">
</picture>

| Rank | Company | Model | Capability |
| ---: | --- | --- | ---: |
| **1** | **H2O.ai** | **H2O-Lightning-31B** | **80.88** |
| **2** | **H2O.ai** | **H2O-Lightning-31B v1.3.4 @c35ed950** | **80.34** |
| 3 | Minimodels | Minimodels Optical 1.1 | 79.67 |
| 4 | Minimodels | Minimodels Optical | 79.43 |
| 5 | Sqwish | kettei-fat | 75.90 |
| 6 | Levanto Labs | Sage 1.4 + images, beta | 75.79 |
| 7 | Nace AI | Drex Max | 72.47 |
| 8 | TypeSafe AI | Jev 1.13.0 + images, preview | 72.44 |
| 9 | Autoloops | Autoloops – Gemma 4 31B IT | 68.35 |
| 10 | Mohit Garg | Imajev-4B | 68.01 |

<details>
<summary><b>Composite · top 10</b> · Higher is better</summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="readme/imagejevbench-composite-dark.png">
  <img src="readme/imagejevbench-composite.png" alt="ImageJevBench top 10 models sorted by composite" width="560">
</picture>

| Rank | Company | Model | Composite |
| ---: | --- | --- | ---: |
| 1 | Sqwish | kettei-fat | 75.39 |
| 2 | AlphaNimble | Wity-1 | 71.21 |
| **3** | **H2O.ai** | **H2O-Lightning-4B v1.4.1** | **66.58** |
| 4 | Mohit Garg | Imajev-4B | 63.71 |
| 5 | Sqwish | kettei-chub | 63.35 |
| **6** | **H2O.ai** | **H2O-Lightning-31B** | **51.22** |
| **7** | **H2O.ai** | **H2O-Lightning-31B v1.3.4 @c35ed950** | **50.96** |
| 8 | Levanto Labs | Sage 1.4 + images, beta | 47.91 |
| 9 | Nace AI | Drex Max | 44.65 |
| 10 | Surogate | Surogate Rune 26B-A4B v3 | 42.46 |

</details>

<details>
<summary><b>Latency · composite top 10</b> · Lower is better</summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="readme/imagejevbench-latency-dark.png">
  <img src="readme/imagejevbench-latency.png" alt="ImageJevBench top 10 models sorted by latency" width="560">
</picture>

| Rank | Company | Model | Latency |
| ---: | --- | --- | ---: |
| 1 | Sqwish | kettei-chub | 310 ms |
| **2** | **H2O.ai** | **H2O-Lightning-4B v1.4.1** | **320 ms** |
| 3 | Mohit Garg | Imajev-4B | 370 ms |
| 4 | Sqwish | kettei-fat | 420 ms |
| 5 | Surogate | Surogate Rune 26B-A4B v3 | 490 ms |
| 6 | Levanto Labs | Sage 1.4 + images, beta | 560 ms |
| **7** | **H2O.ai** | **H2O-Lightning-31B** | **590 ms** |
| **8** | **H2O.ai** | **H2O-Lightning-31B v1.3.4 @c35ed950** | **590 ms** |
| 9 | Nace AI | Drex Max | 850 ms |
| 10 | AlphaNimble | Wity-1 | 2710 ms |

</details>

<details>
<summary><b>Cost · composite top 10</b> · Lower is better</summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="readme/imagejevbench-cost-dark.png">
  <img src="readme/imagejevbench-cost.png" alt="ImageJevBench top 10 models sorted by cost" width="560">
</picture>

| Rank | Company | Model | Cost |
| ---: | --- | --- | ---: |
| 1 | Sqwish | kettei-chub | \$0.0073 |
| 2 | AlphaNimble | Wity-1 | \$0.0087 |
| 3 | Sqwish | kettei-fat | \$0.011 |
| **4** | **H2O.ai** | **H2O-Lightning-4B v1.4.1** | **\$0.029** |
| 5 | Mohit Garg | Imajev-4B | \$0.038 |
| 6 | Surogate | Surogate Rune 26B-A4B v3 | \$0.058 |
| **7** | **H2O.ai** | **H2O-Lightning-31B** | **\$0.075** |
| **8** | **H2O.ai** | **H2O-Lightning-31B v1.3.4 @c35ed950** | **\$0.075** |
| 9 | Levanto Labs | Sage 1.4 + images, beta | \$0.079 |
| 10 | Nace AI | Drex Max | \$0.084 |

</details>

[↑ Back to top](#top)

<a id="imagejevbench-box-track"></a>

### #3 ImageJevBench Box Track

*Generative AI · Image boxes*

**H2O-Lightning-4B v1.4.1**

<table width="560">
<tr><td colspan="3" width="560">Models answer with a bounding box and a confidence. Ranks are among 20 ranked systems, scored on 300 public items (546 sealed items are held back for official runs). A preview track: it does not change ImageJevBench&#x27;s own ranking.</td></tr>
<tr>
<td width="186" align="center" valign="top"><b><code>84.90</code></b><br><sub>CAPABILITY</sub></td>
<td width="186" align="center" valign="top"><b><code>0.28s</code></b><br><sub>MEDIAN LATENCY</sub></td>
<td width="186" align="center" valign="top"><b><code>$0.096</code></b><br><sub>PER 1,000 BOXES</sub></td>
</tr>
<tr><td colspan="3" width="560"><a href="https://benchmarkheaven.com/image-jev-bench#box-track">Leaderboard</a> · <a href="https://benchmarkheaven.com/jev-models/methodology">How it scores</a> · <a href="https://huggingface.co/h2oai/h2o-lightning-4b">Model card</a></td></tr>
</table>

**Capability · top 10** · Higher is better

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="readme/imagejevbench-box-track-dark.png">
  <img src="readme/imagejevbench-box-track.png" alt="ImageJevBench Box Track top 10 models by Capability" width="560">
</picture>

| Rank | Company | Model | Score |
| ---: | --- | --- | ---: |
| 1 | Z.ai | GLM-4.6V | 89.47 |
| 2 | Qwen | Qwen3-VL-32B Instruct | 85.27 |
| **3** | **H2O.ai** | **H2O-Lightning-4B v1.4.1** | **84.90** |
| 4 | Anthropic | Claude Haiku 5.5 | 78.81 |
| 5 | Google | Gemma 4 31B IT | 76.44 |
| 6 | Qwen | Qwen3-VL-235B-A22B Instruct | 75.99 |
| 7 | Qwen | Qwen3-VL-30B-A3B Instruct | 75.86 |
| 8 | TypeSafe AI | Jev 1.14.0 | 75.71 |
| 9 | Qwen | Qwen3.5-397B-A17B | 74.69 |
| 10 | Qwen | Qwen3-VL-8B Instruct | 72.78 |

[↑ Back to top](#top)

<a id="jevbench"></a>

### #1 JevBench

*Generative AI · Decision models*

**H2O-Lightning-27B**

<table width="560">
<tr><td colspan="3" width="560">Decision models get a situation and typed questions and must return calibrated answers, scored on intelligence, calibration, speed and cost. A 27B model with open weights, in its JevBench mode.</td></tr>
<tr>
<td width="186" align="center" valign="top"><b><code>91.34</code></b><br><sub>CAPABILITY SCORE</sub></td>
<td width="186" align="center" valign="top"><b><code>0.32s</code></b><br><sub>LATENCY INCL. NETWORK</sub></td>
<td width="186" align="center" valign="top"><b><code>$0.046</code></b><br><sub>PER 1,000 DECISIONS</sub></td>
</tr>
<tr><td colspan="3" width="560"><a href="https://benchmarkheaven.com/jev-models">Leaderboard</a> · <a href="https://benchmarkheaven.com/jev-models/methodology">How it scores</a> · <a href="https://h2o.ai/blog/2026/h2o-lightning-jevbench">H2O blog post</a> · <a href="https://huggingface.co/h2oai/h2o-lightning-27b">Model card</a></td></tr>
</table>

**Capability · top 10** · Higher is better

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="readme/jevbench-capability-dark.png">
  <img src="readme/jevbench-capability.png" alt="JevBench top 10 models sorted by capability" width="560">
</picture>

| Rank | Company | Model | Capability |
| ---: | --- | --- | ---: |
| **1** | **H2O.ai** | **H2O-Lightning-27B v2.0** | **91.34** |
| 1 | xsdfasfgsa | Starlord-27B-v2.4 | 91.33 |
| 1 | AWS | Strands Decider v2 31B | 90.43 |
| 1 | chiranko | UbiAgent Meteor v1.0 27B | 90.04 |
| 1 | Torchcast AI | Torchcast Decision 31B v1.0 | 89.45 |
| 1 | TypeSafe AI | Jev 1.16.0 | 89.37 |
| 1 | xsdfasfgsa | Starlord-27B-v2.2-preview | 89.32 |
| 1 | Rain Wong | MetaDecision-31B-Rain | 88.28 |
| **9** | **H2O.ai** | **H2O-Lightning-31B v1.3.4** | **87.86** |
| 10 | MachinePulse AI | Karpo-Decision-31B | 87.16 |

<details>
<summary><b>Composite · top 10</b> · Higher is better</summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="readme/jevbench-composite-dark.png">
  <img src="readme/jevbench-composite.png" alt="JevBench top 10 models sorted by composite" width="560">
</picture>

| Rank | Company | Model | Composite |
| ---: | --- | --- | ---: |
| 1 | xsdfasfgsa | Starlord-4B-v2.4 | 82.06 |
| **1** | **H2O.ai** | **H2O-Lightning-4B v2.0 (JevBench mode)** | **81.77** |
| 1 | AWS | Strands Decider v2 26B-A4B | 80.74 |
| 1 | Torchcast AI | Torchcast Decision 4B (v1.3) | 80.49 |
| **1** | **H2O.ai** | **H2O-Lightning-4B v2.0** | **80.32** |
| 6 | decide.sh | decide-1.1 | 79.88 |
| **7** | **H2O.ai** | **H2O-Lightning-4B v1.4.1** | **79.51** |
| 7 | TypeSafe AI | Jev 1.16.0 | 79.41 |
| **7** | **H2O.ai** | **H2O-Lightning-31B v1.3.4** | **79.25** |
| 7 | xsdfasfgsa | Starlord-4B-v2.2-preview | 79.17 |

</details>

<details>
<summary><b>Latency · composite top 10</b> · Lower is better</summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="readme/jevbench-latency-dark.png">
  <img src="readme/jevbench-latency.png" alt="JevBench top 10 models sorted by latency" width="560">
</picture>

| Rank | Company | Model | Latency |
| ---: | --- | --- | ---: |
| 1 | decide.sh | decide-1.1 | 90 ms |
| 2 | TypeSafe AI | Jev 1.16.0 | 160 ms |
| **3** | **H2O.ai** | **H2O-Lightning-4B v1.4.1** | **190 ms** |
| 4 | xsdfasfgsa | Starlord-4B-v2.2-preview | 190 ms |
| **5** | **H2O.ai** | **H2O-Lightning-4B v2.0 (JevBench mode)** | **210 ms** |
| 6 | xsdfasfgsa | Starlord-4B-v2.4 | 220 ms |
| 7 | Torchcast AI | Torchcast Decision 4B (v1.3) | 220 ms |
| **8** | **H2O.ai** | **H2O-Lightning-31B v1.3.4** | **250 ms** |
| **9** | **H2O.ai** | **H2O-Lightning-4B v2.0** | **260 ms** |
| 10 | AWS | Strands Decider v2 26B-A4B | 350 ms |

</details>

<details>
<summary><b>Cost · composite top 10</b> · Lower is better</summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="readme/jevbench-cost-dark.png">
  <img src="readme/jevbench-cost.png" alt="JevBench top 10 models sorted by cost" width="560">
</picture>

| Rank | Company | Model | Cost |
| ---: | --- | --- | ---: |
| **1** | **H2O.ai** | **H2O-Lightning-4B v1.4.1** | **\$0.0036** |
| 2 | Torchcast AI | Torchcast Decision 4B (v1.3) | \$0.0049 |
| 3 | xsdfasfgsa | Starlord-4B-v2.2-preview | \$0.0068 |
| 4 | AWS | Strands Decider v2 26B-A4B | \$0.0073 |
| **5** | **H2O.ai** | **H2O-Lightning-4B v2.0 (JevBench mode)** | **\$0.0087** |
| 6 | xsdfasfgsa | Starlord-4B-v2.4 | \$0.0094 |
| 7 | decide.sh | decide-1.1 | \$0.0098 |
| **8** | **H2O.ai** | **H2O-Lightning-4B v2.0** | **\$0.013** |
| **9** | **H2O.ai** | **H2O-Lightning-31B v1.3.4** | **\$0.021** |
| 10 | TypeSafe AI | Jev 1.16.0 | \$0.044 |

</details>

[↑ Back to top](#top)

<a id="tabh2o"></a>

### #5 TALENT

*Predictive AI · Tabular foundation models*

**TabH2O v1.1**

<table width="560">
<tr><td colspan="4" width="560">Two public benchmark suites of tabular classification and regression datasets, comparing tabular foundation models, AutoML, and tuned gradient boosting across 300 datasets on TALENT and 51 datasets on TabArena.</td></tr>
<tr>
<td width="140" align="center" valign="top"><b><code>#5 / 13</code></b><br><sub>TALENT RANK</sub></td>
<td width="140" align="center" valign="top"><b><code>300</code></b><br><sub>TALENT DATASETS</sub></td>
<td width="140" align="center" valign="top"><b><code>#7 / 39</code></b><br><sub>TABARENA RANK</sub></td>
<td width="140" align="center" valign="top"><b><code>51</code></b><br><sub>TABARENA DATASETS</sub></td>
</tr>
<tr><td colspan="4" width="560"><a href="https://github.com/LAMDA-Tabular/TALENT">TALENT</a> · <a href="https://tabarena.ai">TabArena</a> · <a href="https://h2o.ai/blog/2026/h2oai-unveils-tabh2o-at-dell-technologies-world-2026">Introducing TabH2O</a> · <a href="https://arxiv.org/abs/2605.18383">TabH2O paper</a> · <a href="https://h2o.ai/products/tabh2o">TabH2O</a></td></tr>
</table>

**TALENT · average rank across datasets · top 10** · Lower is better

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="readme/tabh2o-talent-dark.png">
  <img src="readme/tabh2o-talent.png" alt="TALENT top 10 models by average rank" width="560">
</picture>

| Rank | Company | Model | Average rank |
| ---: | --- | --- | ---: |
| 1 | Inria | TabICL v2 (fine-tuned) | 3.48 |
| 2 | LG AI Research | EXAONE-Tabular | 3.85 |
| 3 | Prior Labs | TabPFN v3.0 | 4.23 |
| 4 | Inria | TabICL v2 | 4.40 |
| **5** | **H2O.ai** | **TabH2O v1.1** | **5.28** |
| 6 | Prior Labs | TabPFN v2.6 | 5.88 |
| 7 | Prior Labs | TabPFN v2.5 | 6.23 |
| 8 | AWS | AutoGluon | 8.07 |
| 9 | Yandex | CatBoost (tuned) | 8.27 |
| 10 | AWS | AutoGluon (quick preset) | 8.46 |

<details>
<summary><b>TabArena · average rank across datasets · top 10</b> · Lower is better</summary>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="readme/tabh2o-tabarena-dark.png">
  <img src="readme/tabh2o-tabarena.png" alt="TabArena top 10 models by average rank" width="560">
</picture>

| Rank | Company | Model | Average rank |
| ---: | --- | --- | ---: |
| 1 | Google | TabFM ensemble (official results) | 1.76 |
| 2 | Google | TabFM (official results) | 3.31 |
| 3 | LG AI Research | EXAONE-Tabular | 4.96 |
| 4 | Prior Labs | TabPFN v3.0 | 6.37 |
| 5 | Inria | TabICL v2 (fine-tuned) | 7.18 |
| 6 | Prior Labs | TabPFN v2.6 | 7.51 |
| **7** | **H2O.ai** | **TabH2O v1.1** | **8.39** |
| 8 | Inria | TabICL v2 | 8.76 |
| 9 | Prior Labs | TabPFN v2.5 | 9.76 |
| 10 | Yandex | CatBoost (tuned) | 14.50 |

</details>

[↑ Back to top](#top)

<a id="futurex"></a>

### #5 FutureX

*Agentic AI · Future prediction*

**H2O AI Super Agent**

<table width="560">
<tr><td colspan="4" width="560">Agents predict real-world events before they resolve, with a new board every week, scored once the answers are known. H2O AI Super Agent has earned 28 FutureX medals (11 first places) across 49 weekly boards entered.</td></tr>
<tr>
<td width="140" align="center" valign="top"><b><code>#5</code></b><br><sub>2026 DEC. WEEK 1</sub></td>
<td width="140" align="center" valign="top"><b><code>28</code></b><br><sub>FUTUREX MEDALS</sub></td>
<td width="140" align="center" valign="top"><b><code>11</code></b><br><sub>FIRST PLACES</sub></td>
<td width="140" align="center" valign="top"><b><code>21 / 49</code></b><br><sub>BOARDS WITH A MEDAL</sub></td>
</tr>
<tr><td colspan="4" width="560"><a href="https://futurex.live/">Leaderboard</a> · <a href="https://arxiv.org/abs/2508.11987">FutureX paper</a> · <a href="https://h2o.ai/products/h2ogpte">Enterprise h2oGPTe</a></td></tr>
</table>

**Overall score, weekly board · top 10** · Higher is better

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="readme/futurex-dark.png">
  <img src="readme/futurex.png" alt="FutureX top 10 models by overall score" width="560">
</picture>

| Rank | Company | Framework | Base model | Score |
| ---: | --- | --- | --- | ---: |
| 1 | — | SenseFlow | deepseek-v4-1-flash | 58.16 |
| 2 | Indiv. AI Researcher | DIVE-Forecast\_v2 | DeepSeek-V4-Pro | 57.42 |
| 3 | Indiv. AI Researcher | OPS-Agentic-Search\_S10.2 | Kimi K3 | 55.46 |
| 4 | Indiv. AI Researcher | OPS-Agentic-Search\_S10.7 | Kimi K3 | 54.89 |
| **5** | **H2O.ai** | **H2O AI Super Agent - Forecaster** | **opus-5.5+sonnet-5.5 v4** | **54.69** |
| **6** | **H2O.ai** | **H2O AI Super Agent - Forecaster** | **opus-5.5+sonnet-5.5 v5** | **54.56** |
| 7 | Indiv. AI Researcher | OPS-Agentic-Search\_S8 | Kimi K3 | 54.42 |
| 8 | — |  | dot (ChatGPT) | 54.24 |
| **9** | **H2O.ai** | **H2O AI Super Agent v1.82** | **gpt-6.1-sol** | **54.00** |
| 10 | — |  | EventForest | 53.75 |

[↑ Back to top](#top)

<a id="social-simulation-arena"></a>

### #1 Social Simulation Arena

*Agentic AI · Social forecasting*

**H2O AI Super Agent** · **#3 H2O AI Marina**

<table width="560">
<tr><td colspan="3" width="560">Entrants forecast the next public release of poll, sentiment and attention series. Forecasts are locked before the answer exists and scored against the published number.</td></tr>
<tr>
<td width="186" align="center" valign="top"><b><code>68.27</code></b><br><sub>PAIRWISE WIN RATE</sub></td>
<td width="186" align="center" valign="top"><b><code>87</code></b><br><sub>QUESTIONS ANSWERED</sub></td>
<td width="186" align="center" valign="top"><b><code>+29.28</code></b><br><sub>AHEAD OF ANTHROPIC</sub></td>
</tr>
<tr><td colspan="3" width="560"><a href="https://social-simulation-arena.com/#leaderboard">Leaderboard</a> · <a href="https://h2o.ai/products/h2ogpte">Enterprise h2oGPTe</a> · <a href="https://h2oai.github.io/marina/">H2O AI Marina</a></td></tr>
</table>

**Pairwise win rate · top 10** · Higher is better

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="readme/social-simulation-arena-dark.png">
  <img src="readme/social-simulation-arena.png" alt="Social Simulation Arena top 10 models by pairwise win rate" width="560">
</picture>

| Rank | Company | Model | Score |
| ---: | --- | --- | ---: |
| **1** | **H2O.ai** | **H2O AI Super Agent** | **68.27** |
| 2 | Apodex | Apodex-FutureFlow | 67.83 |
| **3** | **H2O.ai** | **H2O AI Marina** | **61.42** |
| 4 | Astraculum | Vac | 53.32 |
| 5 | Astraculum | worldVac | 51.58 |
| 6 | Social Atoms | Crowd (baseline) | 51.51 |
| 7 | Renmin University of China | YuLan-OneSim | 43.53 |
| 8 | Persistence | Persistence | 39.79 |
| 9 | Anthropic | Claude Sonnet 5 · web+sfc | 38.99 |
| 10 | Google | Gemini 3.1 Pro · web | 37.75 |

[↑ Back to top](#top)

---

[Download all data (CSV)](site/data/h2o-benchmarks.csv)
<!-- benchmarks:end -->
