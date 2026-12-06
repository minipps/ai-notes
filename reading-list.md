# Reading list

Read with Keshav's *How to Read a Paper* (2007) method: most of these only need its first two passes. ⭐ marks the core path (about 35 papers); read the rest when a track grabs you. Tick a box once read.

## Level 1: deep-learning foundations

Skim what FSI already covered.

- [ ] ⭐ Krizhevsky, Sutskever & Hinton (2012). *ImageNet Classification with Deep CNNs* (AlexNet)
- [ ] Mikolov et al. (2013). *Efficient Estimation of Word Representations in Vector Space* (word2vec)
- [ ] Kingma & Ba (2014). *Adam*; Srivastava et al. (2014). *Dropout*
- [ ] Sutskever, Vinyals & Le (2014). *Sequence to Sequence Learning with Neural Networks*
- [ ] ⭐ Bahdanau, Cho & Bengio (2014). *Neural Machine Translation by Jointly Learning to Align and Translate*. This is where attention comes from.
- [ ] ⭐ He et al. (2015). *Deep Residual Learning* (ResNet). The residual stream reappears in every transformer and interpretability paper.
- [ ] Ba, Kiros & Hinton (2016). *Layer Normalization*

## Level 2: transformers and LLMs

- [ ] ⭐ Vaswani et al. (2017). *Attention Is All You Need*. Read it alongside *The Annotated Transformer* (Harvard NLP).
- [ ] Radford et al. (2018). *Improving Language Understanding by Generative Pre-Training* (GPT-1)
- [ ] ⭐ Devlin et al. (2018). *BERT*. Most trained detectors are fine-tuned encoders like this.
- [ ] ⭐ Radford et al. (2019). *Language Models are Unsupervised Multitask Learners* (GPT-2)
- [ ] ⭐ Holtzman et al. (2019). *The Curious Case of Neural Text Degeneration*. It explains why sampled text has low perplexity, the signal most detectors use.
- [ ] Raffel et al. (2019). *Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer* (T5)
- [ ] ⭐ Kaplan et al. (2020). *Scaling Laws for Neural Language Models*
- [ ] ⭐ Brown et al. (2020). *Language Models are Few-Shot Learners* (GPT-3)
- [ ] Su et al. (2021). *RoFormer* (RoPE), and Dao et al. (2022). *FlashAttention*. Nearly every modern LLM uses both.
- [ ] ⭐ Hoffmann et al. (2022). *Training Compute-Optimal Large Language Models* (Chinchilla)
- [ ] Wei et al. (2022). *Chain-of-Thought Prompting Elicits Reasoning in Large Language Models*
- [ ] Touvron et al. (2023). *LLaMA*, the template for open-model architectures
- [ ] DeepSeek-AI (2025). *DeepSeek-R1*. It trains reasoning with RL, then distils it into small models.

## Level 3: post-training (where alignment starts)

- [ ] ⭐ Christiano et al. (2017). *Deep Reinforcement Learning from Human Preferences*
- [ ] Schulman et al. (2017). *Proximal Policy Optimization*
- [ ] ⭐ Ouyang et al. (2022). *Training language models to follow instructions with human feedback* (InstructGPT)
- [ ] Bai et al. (2022). *Training a Helpful and Harmless Assistant with RLHF*
- [ ] ⭐ Bai et al. (2022). *Constitutional AI: Harmlessness from AI Feedback*
- [ ] ⭐ Rafailov et al. (2023). *Direct Preference Optimization* (DPO)
- [ ] ⭐ Hu et al. (2021). *LoRA*, and Dettmers et al. (2023). *QLoRA*. Together they let you fine-tune on one consumer GPU.

## Track A: small models

- [ ] ⭐ Hinton, Vinyals & Dean (2015). *Distilling the Knowledge in a Neural Network*
- [ ] Han, Mao & Dally (2015). *Deep Compression*; Frankle & Carbin (2018). *The Lottery Ticket Hypothesis*
- [ ] Jacob et al. (2017). *Quantization and Training of Neural Networks for Efficient Integer-Arithmetic-Only Inference*
- [ ] Sanh et al. (2019). *DistilBERT*
- [ ] ⭐ Eldan & Li (2023). *TinyStories: How Small Can Language Models Be and Still Speak Coherent English?*
- [ ] ⭐ Gunasekar et al. (2023). *Textbooks Are All You Need* (phi-1). Data quality beats size.
- [ ] Sardana & Frankle (2023). *Beyond Chinchilla-Optimal*. It explains why small models are trained far past the Chinchilla point.
- [ ] Post-training quantization, in this order: Dettmers et al. (2022) *LLM.int8()*, Frantar et al. (2022) *GPTQ*, Lin et al. (2023) *AWQ*
- [ ] Gu et al. (2023). *MiniLLM*, and Agarwal et al. (2023). *On-Policy Distillation of Language Models*. Both distil generative LMs.
- [ ] Biderman et al. (2023). *Pythia*, and Groeneveld et al. (2024). *OLMo*. They release weights, training checkpoints and training data, which detection and interpretability research needs.
- [ ] ⭐ Liu et al. (2024). *MobileLLM*. Design choices for models under 1B parameters.
- [ ] Muralidharan et al. (2024). *Compact Language Models via Pruning and Knowledge Distillation* (Minitron)
- [ ] Gemma Team (2024). *Gemma 2*. It uses distillation during pre-training.
- [ ] Ma et al. (2024). *The Era of 1-bit LLMs* (BitNet b1.58)
- [ ] ⭐ Allal et al. (2025). *SmolLM2: When Smol Goes Big*. Fully open and data-centric.
- [ ] Belcak et al. (2025). *Small Language Models are the Future of Agentic AI* (a position paper)
- [ ] BSC (2025). *Salamandra Technical Report*. Open models for Spanish and the other Iberian languages.

## Track B: AI content detection

- [ ] Stamatatos (2009). *A Survey of Modern Authorship Attribution Methods*. The stylometry this field grew out of.
- [ ] ⭐ Gehrmann, Strobelt & Rush (2019). *GLTR*. Token-rank statistics, the simplest detector.
- [ ] Zellers et al. (2019). *Defending Against Neural Fake News* (Grover)
- [ ] Solaiman et al. (2019). *Release Strategies and the Social Impacts of Language Models*. It introduced the RoBERTa detector baseline.
- [ ] Ippolito et al. (2020). *Automatic Detection of Generated Text is Easiest when Humans are Fooled*
- [ ] ⭐ Mitchell et al. (2023). *DetectGPT*
- [ ] ⭐ Bao et al. (2024). *Fast-DetectGPT*
- [ ] ⭐ Hans et al. (2024). *Spotting LLMs With Binoculars*
- [ ] Verma et al. (2024). *Ghostbuster*
- [ ] Mireshghallah et al. (2024). *Smaller Language Models are Better Zero-shot Machine-Generated Text Detectors*
- [ ] ⭐ Kirchenbauer et al. (2023). *A Watermark for Large Language Models*
- [ ] Kuditipudi et al. (2023). *Robust Distortion-free Watermarks*, and Christ, Gunn & Zamir (2023). *Undetectable Watermarks for Language Models* (the cryptographic view)
- [ ] Dathathri et al. (2024). *Scalable watermarking for identifying large language model outputs* (SynthID-Text, *Nature*)
- [ ] ⭐ Krishna et al. (2023). *Paraphrasing evades detectors of AI-generated text, but retrieval is an effective defense*
- [ ] Read as a pair, the debate over whether detection is possible at all: Sadasivan et al. (2023) *Can AI-Generated Text be Reliably Detected?* and Chakraborty et al. (2023) *On the Possibilities of AI-Generated Text Detection*
- [ ] ⭐ Liang et al. (2023). *GPT detectors are biased against non-native English writers*. The false-positive problem, which affects you whenever you write in English.
- [ ] Hu, Chen & Ho (2023). *RADAR*. A detector trained adversarially against a paraphraser.
- [ ] ⭐ Emi & Spero (2024). *Technical Report on the Pangram AI-Generated Text Classifier* ([arXiv 2402.14873](https://arxiv.org/abs/2402.14873))
- [ ] ⭐ Dugan et al. (2024). *RAID*, the standard robustness benchmark
- [ ] Wang et al. (2024). *M4*, plus the *SemEval-2024 Task 8* overview (many languages and generators)
- [ ] Sarvazyan et al. (2023). *Overview of AuTexTification at IberLEF 2023*. Detection and attribution in Spanish and English.
- [ ] Russell, Karpinska & Iyyer (2025). *People who frequently use ChatGPT for writing tasks are accurate and robust detectors of AI-generated text*
- [ ] ⭐ Thai, Emi, Masrour & Iyyer (2025). *EditLens: Quantifying the Extent of AI Editing in Text* ([arXiv 2510.03154](https://arxiv.org/abs/2510.03154), ICLR 2026). Pangram 3 is built on it, and mixed human–AI authorship is the current frontier.
- [ ] Jabarian & Imas (2025). *Artificial Writing and Automated Detection*. An independent comparison of commercial detectors.

## Track C: AI safety

### Concepts

- [ ] ⭐ Amodei et al. (2016). *Concrete Problems in AI Safety*. Start here.
- [ ] Krakovna et al. (2020). *Specification gaming: the flip side of AI ingenuity* (a DeepMind blog post with a list of examples)
- [ ] ⭐ Hendrycks et al. (2021). *Unsolved Problems in ML Safety*
- [ ] ⭐ Ngo, Chan & Mindermann (2022). *The Alignment Problem from a Deep Learning Perspective*
- [ ] Hubinger et al. (2019). *Risks from Learned Optimization in Advanced Machine Learning Systems*
- [ ] Shah et al. (2022). *Goal Misgeneralization: Why Correct Specifications Aren't Enough for Correct Goals*
- [ ] ⭐ Gao, Schulman & Hilton (2022). *Scaling Laws for Reward Model Overoptimization*. Goodhart's law, measured.
- [ ] Casper et al. (2023). *Open Problems and Fundamental Limitations of Reinforcement Learning from Human Feedback*

### Robustness, red-teaming and evaluations

- [ ] Goodfellow, Shlens & Szegedy (2014). *Explaining and Harnessing Adversarial Examples*
- [ ] ⭐ Wei, Haghtalab & Steinhardt (2023). *Jailbroken: How Does LLM Safety Training Fail?*
- [ ] ⭐ Zou et al. (2023). *Universal and Transferable Adversarial Attacks on Aligned Language Models* (GCG)
- [ ] Perez et al. (2022). *Red Teaming Language Models with Language Models*, and Perez et al. (2022). *Discovering Language Model Behaviors with Model-Written Evaluations*
- [ ] Sharma et al. (2023). *Towards Understanding Sycophancy in Language Models*
- [ ] Inan et al. (2023). *Llama Guard*. A small model used as a safety classifier.
- [ ] Shevlane et al. (2023). *Model Evaluation for Extreme Risks*
- [ ] Anil et al. (2024). *Many-shot Jailbreaking*
- [ ] Sharma et al. (2025). *Constitutional Classifiers: Defending against Universal Jailbreaks*

### Interpretability

- [ ] ⭐ Olah et al. (2020). *Zoom In: An Introduction to Circuits*
- [ ] ⭐ Elhage et al. (2021). *A Mathematical Framework for Transformer Circuits*
- [ ] Olsson et al. (2022). *In-context Learning and Induction Heads*
- [ ] ⭐ Wang et al. (2022). *Interpretability in the Wild: a Circuit for Indirect Object Identification in GPT-2 small*
- [ ] Meng et al. (2022). *Locating and Editing Factual Associations in GPT* (ROME)
- [ ] ⭐ Elhage et al. (2022). *Toy Models of Superposition*
- [ ] Nanda et al. (2023). *Progress Measures for Grokking via Mechanistic Interpretability*
- [ ] Burns et al. (2022). *Discovering Latent Knowledge in Language Models Without Supervision*; Zou et al. (2023). *Representation Engineering*
- [ ] ⭐ Bricken et al. (2023). *Towards Monosemanticity*
- [ ] Templeton et al. (2024). *Scaling Monosemanticity*
- [ ] Arditi et al. (2024). *Refusal in Language Models Is Mediated by a Single Direction*
- [ ] Marks et al. (2024). *Sparse Feature Circuits*
- [ ] Ameisen et al. (2025). *Circuit Tracing*, and Lindsey et al. (2025). *On the Biology of a Large Language Model*
- [ ] Chen et al. (2025). *Persona Vectors*
- [ ] ⭐ Sharkey et al. (2025). *Open Problems in Mechanistic Interpretability*. Read it last, as a map of what is still unsolved.

### Oversight, deception and control (the frontier)

- [ ] Irving, Christiano & Amodei (2018). *AI Safety via Debate*; Bowman et al. (2022). *Measuring Progress on Scalable Oversight for Large Language Models*
- [ ] ⭐ Burns et al. (2023). *Weak-to-Strong Generalization*
- [ ] ⭐ Greenblatt et al. (2023). *AI Control: Improving Safety Despite Intentional Subversion*
- [ ] ⭐ Hubinger et al. (2024). *Sleeper Agents*
- [ ] ⭐ Greenblatt et al. (2024). *Alignment Faking in Large Language Models*
- [ ] Meinke et al. (2024). *Frontier Models are Capable of In-context Scheming*
- [ ] Betley et al. (2025). *Emergent Misalignment*
- [ ] Marks et al. (2025). *Auditing Language Models for Hidden Objectives*
- [ ] Baker et al. (2025). *Monitoring Reasoning Models for Misbehavior and the Risks of Promoting Obfuscation*, and Korbak et al. (2025). *Chain of Thought Monitorability*
- [ ] Cloud et al. (2025). *Subliminal Learning*. Behavioural traits pass through distillation data, which matters directly for small models.
- [ ] MacDiarmid et al. (2025). *Natural Emergent Misalignment from Reward Hacking in Production RL*
