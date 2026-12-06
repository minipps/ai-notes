# Reading list

Read with Keshav's *How to Read a Paper* (2007) method: most of these only need its first two passes. ⭐ marks the core path (about 60 entries); read the rest when a track grabs you. Tick a box once read.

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

Interpretability has its own track, D, below.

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

## Track D: interpretability and model surgery

First reading what a model computes, then changing it: steering its activations while it runs, removing directions from its weights, and editing or programming the weights directly.

### Foundations

- [ ] ⭐ Ferrando et al. (2024). *A Primer on the Inner Workings of Transformer-based Language Models*. Start here: it covers the whole field in one notation.
- [ ] Simonyan, Vedaldi & Zisserman (2013). *Deep Inside Convolutional Networks: Visualising Image Classification Models and Saliency Maps*
- [ ] Alain & Bengio (2016). *Understanding Intermediate Layers Using Linear Classifier Probes*
- [ ] Olah, Mordvintsev & Schubert (2017). *Feature Visualization* (Distill)
- [ ] Bau et al. (2017). *Network Dissection: Quantifying Interpretability of Deep Visual Representations*
- [ ] Sundararajan, Taly & Yan (2017). *Axiomatic Attribution for Deep Networks* (Integrated Gradients)
- [ ] Adebayo et al. (2018). *Sanity Checks for Saliency Maps*. Why attribution maps can mislead.
- [ ] Belinkov (2022). *Probing Classifiers: Promises, Shortcomings, and Advances*

### Circuits

- [ ] ⭐ Olah et al. (2020). *Zoom In: An Introduction to Circuits*
- [ ] ⭐ nostalgebraist (2020). *interpreting GPT: the logit lens* (LessWrong post), then Belrose et al. (2023). *Eliciting Latent Predictions from Transformers with the Tuned Lens*
- [ ] ⭐ Geva et al. (2021). *Transformer Feed-Forward Layers Are Key-Value Memories*
- [ ] ⭐ Elhage et al. (2021). *A Mathematical Framework for Transformer Circuits*
- [ ] Olsson et al. (2022). *In-context Learning and Induction Heads*
- [ ] Vig et al. (2020). *Investigating Gender Bias in Language Models Using Causal Mediation Analysis*. Where activation patching comes from.
- [ ] ⭐ Wang et al. (2022). *Interpretability in the Wild: a Circuit for Indirect Object Identification in GPT-2 small*
- [ ] Heimersheim & Nanda (2024). *How to use and interpret activation patching*; Zhang & Nanda (2023). *Towards Best Practices of Activation Patching in Language Models*
- [ ] Li et al. (2022). *Emergent World Representations* (Othello-GPT), then Nanda, Lee & Wattenberg (2023). *Emergent Linear Representations in World Models of Self-Supervised Sequence Models*
- [ ] Nanda et al. (2023). *Progress Measures for Grokking via Mechanistic Interpretability*
- [ ] Conmy et al. (2023). *Towards Automated Circuit Discovery for Mechanistic Interpretability* (ACDC); Syed, Rager & Conmy (2023). *Attribution Patching Outperforms Automated Circuit Discovery*
- [ ] Geiger et al. (2021). *Causal Abstractions of Neural Networks*, then Geiger et al. (2023). *Finding Alignments Between Interpretable Causal Variables and Distributed Neural Representations* (DAS)

### Linear representations and features

- [ ] ⭐ Elhage et al. (2022). *Toy Models of Superposition*
- [ ] Gurnee et al. (2023). *Finding Neurons in a Haystack: Case Studies with Sparse Probing*
- [ ] Bills et al. (2023). *Language models can explain neurons in language models*. Automatic neuron labelling.
- [ ] ⭐ Park, Choe & Veitch (2023). *The Linear Representation Hypothesis and the Geometry of Large Language Models*
- [ ] Marks & Tegmark (2023). *The Geometry of Truth*; Gurnee & Tegmark (2023). *Language Models Represent Space and Time*
- [ ] Burns et al. (2022). *Discovering Latent Knowledge in Language Models Without Supervision*
- [ ] ⭐ Cunningham et al. (2023). *Sparse Autoencoders Find Highly Interpretable Features in Language Models*
- [ ] ⭐ Bricken et al. (2023). *Towards Monosemanticity*
- [ ] Templeton et al. (2024). *Scaling Monosemanticity*. Includes the Golden Gate Claude demo of steering with a single feature.
- [ ] Gao et al. (2024). *Scaling and Evaluating Sparse Autoencoders* (TopK); Rajamanoharan et al. (2024). *Jumping Ahead: Improving Reconstruction Fidelity with JumpReLU Sparse Autoencoders*; Lieberum et al. (2024). *Gemma Scope*
- [ ] Dunefsky, Chlenski & Nanda (2024). *Transcoders Find Interpretable LLM Feature Circuits*; Lindsey et al. (2024). *Sparse Crosscoders for Cross-Layer Features and Model Diffing*
- [ ] Marks et al. (2024). *Sparse Feature Circuits*
- [ ] Ameisen et al. (2025). *Circuit Tracing*, and Lindsey et al. (2025). *On the Biology of a Large Language Model*
- [ ] Engels et al. (2024). *Not All Language Model Features Are Linear*
- [ ] Kantamneni et al. (2025). *Are Sparse Autoencoders Useful? A Case Study in Sparse Probing*. A sceptical check of SAEs against plain probes.

### Steering

- [ ] Subramani, Suresh & Peters (2022). *Extracting Latent Steering Vectors from Pretrained Language Models*
- [ ] ⭐ Turner et al. (2023). *Steering Language Models With Activation Engineering* (ActAdd). Add the difference between two prompts' activations; no training needed.
- [ ] ⭐ Li et al. (2023). *Inference-Time Intervention: Eliciting Truthful Answers from a Language Model*
- [ ] ⭐ Rimsky et al. (2023). *Steering Llama 2 via Contrastive Activation Addition* (CAA). The standard recipe, and the easiest to reproduce.
- [ ] Zou et al. (2023). *Representation Engineering: A Top-Down Approach to AI Transparency*
- [ ] Tan et al. (2024). *Analyzing the Generalization and Reliability of Steering Vectors*. Where steering breaks.
- [ ] Wu et al. (2024). *ReFT: Representation Finetuning for Language Models*. It trains the intervention instead of computing it.
- [ ] Wu et al. (2025). *AxBench: Steering LLMs? Even Simple Baselines Outperform Sparse Autoencoders*
- [ ] Chen et al. (2025). *Persona Vectors*. Steering vectors used to monitor and control character traits, including during fine-tuning.

### Concept erasure and abliteration

- [ ] Ravfogel et al. (2020). *Null It Out: Guarding Protected Attributes by Iterative Nullspace Projection*. Remove a concept by projecting its direction out.
- [ ] Belrose et al. (2023). *LEACE: Perfect Linear Concept Erasure in Closed Form*
- [ ] ⭐ Arditi et al. (2024). *Refusal in Language Models Is Mediated by a Single Direction*. The method behind abliteration: find the refusal direction, then orthogonalize the weights against it so the model can no longer write to it.
- [ ] ⭐ Labonne (2024). *Uncensor any LLM with abliteration* (Hugging Face blog). A step-by-step implementation. The name comes from the open-model community, not from a paper.
- [ ] Wollschläger et al. (2025). *The Geometry of Refusal in Large Language Models: Concept Cones and Representational Independence*. Refusal turns out to be more than one direction.
- [ ] Why removing safety is so cheap: Qi et al. (2023). *Fine-tuning Aligned Language Models Compromises Safety, Even When Users Do Not Intend To!*; Lermen, Rogers-Smith & Ladish (2023). *LoRA Fine-tuning Efficiently Undoes Safety Training in Llama 2-Chat 70B*; Qi et al. (2024). *Safety Alignment Should Be Made More Than Just a Few Tokens Deep*
- [ ] Defences: Zou et al. (2024). *Improving Alignment and Robustness with Circuit Breakers*; Li et al. (2024). *The WMDP Benchmark: Measuring and Reducing Malicious Use With Unlearning* (RMU); Tamirisa et al. (2024). *Tamper-Resistant Safeguards for Open-Weight LLMs*

### Weight-space programming

Ways of writing behaviour straight into the weights, roughly from most to least hand-made.

**Compiling programs into weights**

- [ ] ⭐ Weiss, Goldberg & Yahav (2021). *Thinking Like Transformers* (RASP). A programming language whose programs map onto transformer layers.
- [ ] ⭐ Lindner et al. (2023). *Tracr: Compiled Transformers as a Laboratory for Interpretability*. It compiles RASP into real transformer weights, which gives you a ground truth to test interpretability tools against.
- [ ] Friedman, Wettig & Chen (2023). *Learning Transformer Programs*. The reverse: train a transformer that can be decompiled into code.
- [ ] von Oswald et al. (2022). *Transformers Learn In-Context by Gradient Descent*. Hand-built weights that run gradient descent.
- [ ] Giannou et al. (2023). *Looped Transformers as Programmable Computers*

**Editing knowledge in the weights**

- [ ] Dai et al. (2021). *Knowledge Neurons in Pretrained Transformers*
- [ ] De Cao, Aziz & Titov (2021). *Editing Factual Knowledge in Language Models*; Mitchell et al. (2021). *Fast Model Editing at Scale* (MEND)
- [ ] ⭐ Meng et al. (2022). *Locating and Editing Factual Associations in GPT* (ROME), then Meng et al. (2022). *Mass-Editing Memory in a Transformer* (MEMIT)
- [ ] ⭐ Hase et al. (2023). *Does Localization Inform Editing?* Where causal tracing locates a fact doesn't predict which layer is best to edit.
- [ ] Yao et al. (2023). *Editing Large Language Models: Problems, Methods, and Opportunities* (survey)
- [ ] Fang et al. (2025). *AlphaEdit: Null-Space Constrained Knowledge Editing for Language Models*

**Arithmetic on weights: task vectors and merging**

- [ ] Frankle et al. (2020). *Linear Mode Connectivity and the Lottery Ticket Hypothesis*. When two networks can be averaged.
- [ ] Wortsman et al. (2022). *Model Soups*
- [ ] Ainsworth, Hayase & Srinivasa (2022). *Git Re-Basin: Merging Models modulo Permutation Symmetries*
- [ ] ⭐ Ilharco et al. (2022). *Editing Models with Task Arithmetic*. Fine-tuned weights minus base weights is a "task vector": add it to teach a skill, subtract it to remove one.
- [ ] Ortiz-Jiménez et al. (2023). *Task Arithmetic in the Tangent Space*
- [ ] Yadav et al. (2023). *TIES-Merging*; Yu et al. (2023). *Language Models are Super Mario* (DARE)
- [ ] Goddard et al. (2024). *Arcee's MergeKit*; Akiba et al. (2024). *Evolutionary Optimization of Model Merging Recipes*

**Weights as data**

- [ ] Ha, Dai & Le (2016). *HyperNetworks*. One network writes another's weights.
- [ ] Unterthiner et al. (2020). *Predicting Neural Network Accuracy from Weights*
- [ ] Xu et al. (2021). *Detecting AI Trojans Using Meta Neural Analysis*. Detection aimed at models instead of texts: a meta-classifier queries a model and says whether it has a backdoor.
- [ ] Peebles et al. (2022). *Learning to Learn with Generative Models of Neural Network Checkpoints*
- [ ] Navon et al. (2023). *Equivariant Architectures for Learning in Deep Weight Spaces*; Zhou et al. (2023). *Permutation Equivariant Neural Functionals*

**Interpreting the weights themselves**

- [ ] Braun et al. (2025). *Interpretability in Parameter Space: Minimizing Mechanistic Description Length with Attribution-based Parameter Decomposition*, then Bushnaq et al. (2025). *Stochastic Parameter Decomposition*. They split the weights, not the activations, into mechanisms.

### Reviews to finish with

- [ ] Bereska & Gavves (2024). *Mechanistic Interpretability for AI Safety: A Review*
- [ ] ⭐ Sharkey et al. (2025). *Open Problems in Mechanistic Interpretability*. Read it last, as a map of what is still unsolved.
