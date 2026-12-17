# Evaluating Product Attribute Sensitivity in LLM-Based Shopping Agents

Code, data and results for an MSc Data Science thesis (GISMA University of Applied Sciences, Berlin).

The study measures how strongly three open-weight language models, acting as shopping agents, respond to individual product attributes (price, rating, review count, badges, description style and listing position), and whether persuasive cues lead them to break a customer's stated budget or required feature.

**Status:** all stages are finished. The notebooks are included; the executed versions with their outputs are available on request, and the results of every stage are in `data/`.

## Study at a glance

| Item | Value |
|---|---|
| Products | 200 Amazon listings (100 headphones, 100 drip coffee makers) in 50 choice sets of four |
| Trials | 9,800 per agent: open, control, constrained and unavailable-product trials; the constrained trials include 600 cue pairs (200 per cue type), each pair answered with and without the cue |
| Agent calls | 11,400 per agent, 34,200 in total |
| Agents | Llama-3.1-8B-Instruct, Mistral-7B-Instruct-v0.3, Qwen2.5-7B-Instruct (4-bit NF4, sampling temperature 0.7) |
| Main analysis | conditional logit with product fixed effects, standard errors clustered by choice set, Holm correction |
| Secondary evaluation | DeepEval with a Phi-4 judge (reason faithfulness, cue mention), Sentence-BERT substitution quality, random forest / XGBoost / SHAP check |

## Notebooks

Run them in this order. Each reads what the previous one wrote to Google Drive (`MyDrive/thesis-agents/data/`).

| Notebook | What it does | Hardware |
|---|---|---|
| `01_product_data_and_choice_sets.ipynb` | Selects 200 products from Amazon Reviews 2023 and builds the 50 choice sets | CPU |
| `02_rewrites.ipynb` | Writes the emotional product descriptions (Gemma 2 9B). The Ragas check of the rewrites (Phi-4 judge) ran in the Kaggle notebooks `02b`, `02c` and `02d`, followed by a manual review | GPU |
| `03_trial_builder.ipynb` | Builds the 9,800 trials and checks them; no model is used | CPU |
| `04_mini_test.ipynb` | Small end-to-end test of the agent pipeline | GPU |
| `05_pilot_and_main_run.ipynb` | Pilot run, sample-size simulation and the main run (`RUN_MODE = 'pilot'` or `'main'`) | GPU (L4 recommended) |
| `06_analysis.ipynb` | Task performance, conditional logit, differences between agents, cue pairs (H4), robustness checks, mixed logit, figures | CPU |
| `07_reasons_substitution_ml.ipynb` | DeepEval reason metrics, agreement with 100 hand labels, substitution quality, ML check | GPU for the judge, CPU otherwise |

## Folder layout

```
notebooks/          the notebooks
data/
  products_final.csv, choice_sets.csv, data_preparation_log.json
  trials/           trials.jsonl, trial_products.csv, trials_meta.json, v1_pilot/ (pilot version)
  runs/main/        one decisions_<model>.jsonl per agent (every call, with the raw answer)
  judge/            sample.csv, judge_results.jsonl, judge_review_done.xlsx (hand labels)
  analysis/         result tables (.csv) and figures (.png)
figures/            the figures used in the thesis
```

## Reproducing the study

1. Open the notebooks in Google Colab. Colab Pro with an L4 GPU was used for the agent runs and the judge; a T4 works but is slower.
2. Create a Hugging Face access token and accept the Llama 3.1 licence on its model page. Add the token as a **Colab Secret** named `HF_TOKEN`. Never paste a token into a notebook cell or commit it to this repository.
3. Run the notebooks in order. Notebooks 05 and 07 save after every batch or case and continue where they stopped if the session disconnects.
4. Compute used: about 10.6 GPU hours for the three agents in the main run, plus about 1.3 hours for the Phi-4 judge.

Random seed 2026 is used throughout. The agents were sampled at temperature 0.7, so a new run will not give identical decisions; the trial set, however, is fixed by the seed.

## Data and licences

- Product data come from the Amazon Reviews 2023 dataset (Hou et al., 2024), metadata only, from the Electronics and Home and Kitchen categories. Only the 200 selected products and the descriptions derived from them are included. Review texts are not.
- The emotional descriptions were written by a language model and checked manually. They are research stimuli, not product claims.
- The models keep their own licences: Llama 3.1 Community Licence, Gemma Terms of Use, Apache 2.0 for Mistral-7B-Instruct-v0.3 and Qwen2.5-7B-Instruct, MIT for Phi-4. No model weights are included.
- No licence is set for the code. Please contact the author before reuse beyond reading and checking the work.

## Reference

Hou, Y. et al. (2024) 'Bridging language and items for retrieval and recommendation', *arXiv preprint* arXiv:2403.03952. The thesis text is not part of this repository.
