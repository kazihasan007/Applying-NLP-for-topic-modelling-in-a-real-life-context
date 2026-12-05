# 💬 What Drives Negative Reviews? Topic Modelling & Emotion Analysis of Gym Customer Feedback

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![BERTopic](https://img.shields.io/badge/BERTopic-6B21A8?style=flat-square)
![Gensim](https://img.shields.io/badge/Gensim-0F766E?style=flat-square)

> **A national low-cost gym chain (PureGym case study) gets thousands of reviews a year. What are members actually unhappy about, and where?**

## TL;DR
- Analysed **12 months of Google and Trustpilot reviews**, matched to individual gym locations.
- Combined **BERTopic**, **Gensim LDA**, a **BERT-based emotion classifier** and **Falcon-7B-Instruct** prompts.
- Found **five consistent drivers** of negative experience. Most problems are operational and concentrated in busy urban clubs, so the fixes should target specific sites, not the whole network.

## Approach
1. **Preparation:** dropped empty reviews and standardised location names across platforms to allow location-level comparison.
2. **Exploration:** word frequencies and word clouds for positive and negative reviews.
3. **Topic modelling:** BERTopic on all negative reviews, then on **anger-only** reviews for sharper themes.
4. **Emotion analysis:** a BERT emotion classifier showed that **anger and sadness** dominate the most critical reviews.
5. **Validation:** compared BERTopic themes with **Gensim LDA**.
6. **LLM step:** Falcon-7B-Instruct to label topics and draft improvement suggestions.

## Key findings
| Driver | What customers describe |
|---|---|
| 🧼 Cleanliness & hygiene | Dirty changing rooms, showers, toilets. Often written angrily |
| 👥 Overcrowding | Queues, "no machines free", busy urban sites |
| 🔧 Equipment & facilities | Broken machines, faulty showers, poor ventilation / air conditioning |
| 🙋 Staff | Unhelpful or absent staff, poor enforcement of gym etiquette |
| 💳 Billing & access | Cancellation difficulty, unexpected charges, PIN / app access issues |

## Recommendations
- Concentrate cleaning and maintenance audits on the **20–30 locations** with the most negative reviews.
- Manage capacity at busy clubs: off-peak pricing, live busyness indicators in the app, extra key equipment.
- Customer-service training aimed at the anger-driving topics.
- Make cancellation and billing journeys simpler.
- Run **topics and emotions as ongoing KPIs** so shifts at a location trigger early action.

## Repository contents
| File | Description |
|---|---|
| `HOQUE_KAZI_CAM_C301_Week_4and5_Topic_project.pdf` | Full report |

---
*Part of the Cambridge Data Science Career Accelerator. See my [profile](https://github.com/kazihasan007) for more projects.*
