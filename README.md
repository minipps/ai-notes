# AI notes

Self-study in AI safety, AI-generated content detection and small language models, to prepare for a master at UC3M. Started 2026-12-06.

- [reading-list.md](reading-list.md): the papers, from beginner to expert, with checkboxes to track progress.

## What links the three interests

All three meet in one idea: **small, trusted models checking the output of large ones.**

- **Detection:** Binoculars detects AI text by scoring it with small LMs.
- **Safety classifiers:** Llama Guard and Constitutional Classifiers are small models that filter a large model's inputs and outputs.
- **Oversight:** AI Control and Weak-to-Strong Generalization study weak models supervising strong ones.

## Which UC3M master

Both doubles share the same Ingeniería Informática half. They differ in the second half. Data from the uc3m.es pages as of 2026-12-06:

| | + [Ciencia y Tecnología Informática](https://www.uc3m.es/master/doble-ingenieria-informatica-ciencia-tecnologia-informatica) | + [IA Aplicada](https://www.uc3m.es/master/doble-ingenieria-informatica-inteligencia-artificial-aplicada) |
|---|---|---|
| Orientation | Research (research-methods and emerging-topics seminars; the TFM is a "trabajo de investigación") | "Clara orientación profesional" |
| AI courses | Fixed list: PLN con aprendizaje profundo, IA bioinspirada, Planificación, Ciberseguridad y Privacidad… | You choose 33 ECTS of electives: Aprendizaje Profundo, Redes de Neuronas, Aprendizaje por Refuerzo, PLN, Métodos Probabilísticos… Implicaciones Éticas y Legales de la IA is compulsory |
| TFM (second half) | 18 ECTS | 6 ECTS |
| Price (EU) | 32.22 €/ECTS | 74.71 €/ECTS |
| Admission | 25 places. Needs English B2 and 2 recommendation letters | 40 places. Grade average is 70% of the score |

Admission details are on the single-master pages: [CyTI](https://www.uc3m.es/master/ciencia-tecnologia-informatica), [IAA](https://www.uc3m.es/master/inteligencia-artificial-aplicada).

**Leaning CyTI.** Safety and detection are research fields, and an 18-ECTS research TFM is room for a real paper. The path below covers the deep-learning electives CyTI lacks. IAA is the better choice for a broader taught ML base and an industry job straight after.

## Learning path (~10 h/week)

| Phase | Weeks | Read | Build |
|---|---|---|---|
| 0. Tools and maths | 1–4 | Prince, *Understanding Deep Learning*. Focus on entropy, cross-entropy, KL and perplexity, which detection is built on | Karpathy's *Zero to Hero*: micrograd, then makemore |
| 1. Transformers | 5–9 | Levels 1–2 | A GPT from scratch (nanoGPT) with 10–30M parameters, trained on TinyStories |
| 2. Post-training and small models | 10–14 | Level 3, Track A | Fine-tune SmolLM2-360M with LoRA and DPO using TRL. Quantize it and plot perplexity against size |
| 3. Detection | 15–22 | Track B | Implement log-prob, Fast-DetectGPT and Binoculars with small scorer models. Fine-tune an encoder classifier (DeBERTa-v3, or XLM-R for Spanish). Evaluate on RAID and AuTexTification, attack the detector by paraphrasing, and report TPR at 1% FPR rather than accuracy |
| 4. Safety | 15–26, alongside phase 3 | Track C | Work through ARENA's evals and RL chapters. Run a jailbreak or sycophancy eval on two small open models |
| 5. Interpretability and model surgery | 23–34 | Track D | ARENA's interpretability chapter. Replicate the IOI circuit on GPT-2 small with TransformerLens, and train a sparse autoencoder (SAE) on a small model. Steer a small chat model with a CAA vector. Abliterate it, and plot refusal rate against capability loss. Merge two fine-tunes with task arithmetic in mergekit. Compile a RASP program with Tracr and read its weights |
| 6. Combining the tracks | During the master | The frontier papers | The TFM (ideas below) |

## Courses and tools

- **Textbook and code:** Prince's *Understanding Deep Learning* (free PDF); Karpathy's *Zero to Hero* videos and the nanoGPT and nanochat repositories.
- **University courses:** Stanford CS224N (NLP) and CS336 (*Language Modeling from Scratch*, the best fit for small models). Both have lectures online.
- **Safety:** ARENA (free safety-engineering exercises) and BlueDot Impact's AI safety courses. Later, MATS and the Anthropic Fellows program are routes into safety research.
- **Interpretability:** Neel Nanda's *Concrete Steps to Get Started in Transformer Mechanistic Interpretability* guide; Neuronpedia to browse SAE features.
- **Libraries:** TransformerLens or nnsight for interpretability; SAELens to train SAEs; Hugging Face TRL for fine-tuning; mergekit for merging.

## TFM ideas

1. **Spanish detection with small models:** run Binoculars or Fast-DetectGPT with scorer models under 1B parameters on AuTexTification data. Measure the false-positive rate on non-native and learner Spanish; Liang et al. (2023) did this only for English.
2. **What does a detector actually learn?** Probe a fine-tuned detector, or train an SAE on it, to see whether it relies on style, on topic or on artefacts.
3. **How small can a monitor be?** In an AI Control setup, use small models as trusted monitors of chain-of-thought or agent logs, and plot how often they catch misbehaviour against their size.
4. **Does safety survive distillation?** Distil a safety-trained, or deliberately misaligned, teacher into a small student and measure which behaviours transfer.
5. **Is "sounds like AI" a direction?** Look for a direction in a small generator's activations that detectors pick up, then steer or abliterate it. If removing it is cheap, detectors are fragile; if it isn't, that is evidence they are robust. Either result is useful.
