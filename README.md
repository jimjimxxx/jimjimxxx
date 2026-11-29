# Jun Huang

Statistics & Data Science undergraduate at National Cheng Kung University (Taiwan), double major in Computer Science.

## Focus

- **Deepfake detection and media forensics**: audio content provenance, and detectors that must hold up under lossy channels and new generators.
- **Multimodal machine learning**: computer vision and audio, e.g. defect detection from paired RGB and thermal images.
- **Robust and trustworthy ML evaluation**: distribution shift, calibration at a fixed false-positive rate, and LLM behaviour under user pressure.
- **Statistics for ML experiments**: experimental design, regression, bootstrap, pre-registration.
- **Applied ML in finance**: fraud detection and backtest overfitting.

Most of my projects are small controlled experiments, each with a pre-registered plan and a control condition that should not move.

## Projects

| Project | What it asks |
|---|---|
| [llm-pushback](https://github.com/jimjimxxx/llm-pushback) | When a user disagrees with a correct answer, do small open LLMs switch to the user's wrong one? They did on about half of 3,500+ items. Claiming expertise made it worse, and adding a reason moved two models in opposite directions. Pre-registered factorial design with a neutral control, power analysis from a pilot, item-level mixed-effects models, and a regression study of which items give way. |
| [overfitlens](https://github.com/jimjimxxx/overfitlens) | Is the best of many backtested trading rules skill or luck? It logs every rule tried, then applies a luck threshold, White's Reality Check and the probability of backtest overfitting. Two independent implementations (Python and JavaScript) agree to within 1e-13. |
| [llm-agent-market-sim](https://github.com/jimjimxxx/llm-agent-market-sim) | Pre-registered simulation of 28 small-LLM investors trading masked Taiwanese stocks for 120 days. The agents showed the *reverse* of the disposition effect, and giving them memory moved them halfway back toward neutral. |
| [traffic-flow-bench](https://github.com/jimjimxxx/traffic-flow-bench) | Kaggle Traffic Flow Bench (2026 IEEE Big Data): freeway state reconstruction and route-flow estimation. I wrote down the expected score before every submission, and most of what I learned came from working out why my local validation disagreed with the leaderboard. |
| [ESG_Score](https://github.com/jimjimxxx/ESG_Score) | ESG scores for 1,077 TWSE-listed companies. Indicator weights come from a pillar-weighted autoencoder, and a simulation with a known ground truth shows where it beats equal weights and where PCA beats it. |

## Research and competitions

- **NYCU ACVLab** (media forensics), undergraduate researcher, 2026–present. I extend a content-provenance method from images to speech and test how it holds up under lossy channels (MP3, AAC, Opus, telephone), neural codec resynthesis and partial edits. The method is unpublished lab work, so its code is not public yet.
- **NCKU NetAI Lab**, capstone project, 2026–present. Multimodal detection of social-media posts that lure people into buying e-cigarettes and vape pods, aimed at running on a phone or as a browser extension. Currently collecting data and setting up the evaluation.
- [overfitlens](https://github.com/jimjimxxx/overfitlens): national student AI-fintech competition in Taiwan (2026), one of 10 finalists out of about 200 teams. The final is on 11 December 2026.
- [fintech-campus-fraud](https://github.com/jimjimxxx/fintech-campus-fraud): team entry in a national student fintech competition in Taiwan (2026), finalist, Merit Award. Proof of concept that ranks transfer alerts by expected loss (fraud probability × amount) on synthetic data.
- AI CUP 2026, solar-panel defect detection from paired RGB and thermal images: currently 15th of 336 teams on the public leaderboard (provisional; the final private ranking is published in January 2027). Code will be released after the competition closes.

Contact: xj741236985@gmail.com
