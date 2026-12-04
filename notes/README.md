# AI Engineer Roadmap — Study Notes

Notes (with diagrams) for all **318** blogs in the [AI Engineer Roadmap](https://github.com/amitshekhariitbhu/ai-engineer-roadmap) by Amit Shekhar (Outcome School). Read them on the site: https://kaisarnajar.github.io/outcome-school-blogs/

## Contents

- [Step 1: Machine Learning Foundations](#step-1-machine-learning-foundations)
- [Step 2: Deep Learning and Neural Networks](#step-2-deep-learning-and-neural-networks)
- [Step 3: Generative AI and the Transformer Architecture](#step-3-generative-ai-and-the-transformer-architecture)
- [Step 4: How LLMs Generate Text](#step-4-how-llms-generate-text)
- [Step 5: Modern LLM Architecture](#step-5-modern-llm-architecture)
- [Step 6: Types of Language Models](#step-6-types-of-language-models)
- [Step 7: Training, Fine-Tuning, and Alignment](#step-7-training-fine-tuning-and-alignment)
- [Step 8: Prompt Engineering and Context Engineering](#step-8-prompt-engineering-and-context-engineering)
- [Step 9: Vector Search and Retrieval-Augmented Generation (RAG)](#step-9-vector-search-and-retrieval-augmented-generation-rag)
- [Step 10: AI Agents and Agentic Systems](#step-10-ai-agents-and-agentic-systems)
- [Step 11: Agentic Engineering and Agent Frameworks](#step-11-agentic-engineering-and-agent-frameworks)
- [Step 12: LLM Inference Engineering](#step-12-llm-inference-engineering)
- [Step 13: Evaluation and Observability](#step-13-evaluation-and-observability)
- [Step 14: AI Safety and Security](#step-14-ai-safety-and-security)
- [Step 15: Multimodal AI and Generative Models](#step-15-multimodal-ai-and-generative-models)
- [Step 16: AI Infrastructure, Deployment, and System Design](#step-16-ai-infrastructure-deployment-and-system-design)
- [Step 16: Supporting reads for AI System Design](#step-16-supporting-reads-for-ai-system-design)
- [Step 17: Frontier Ideas in AI](#step-17-frontier-ideas-in-ai)

## Step 1: Machine Learning Foundations

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 1 | [What is Machine Learning?](step-01-machine-learning-foundations/001-machine-learning.md) | 12 min | [link](https://outcomeschool.com/blog/machine-learning) |
| 2 | [Supervised vs Unsupervised Learning](step-01-machine-learning-foundations/002-supervised-vs-unsupervised-learning.md) | 7 min | [link](https://outcomeschool.com/blog/supervised-vs-unsupervised-learning) |
| 3 | [Linear Regression vs Logistic Regression](step-01-machine-learning-foundations/003-linear-regression-vs-logistic-regression.md) | 7 min | [link](https://outcomeschool.com/blog/linear-regression-vs-logistic-regression) |
| 4 | [What is Feature Engineering in Machine Learning?](step-01-machine-learning-foundations/004-feature-engineering.md) | 6 min | [link](https://outcomeschool.com/blog/feature-engineering) |
| 5 | [What is One-hot Encoding in Machine Learning?](step-01-machine-learning-foundations/005-one-hot-encoding.md) | 15 min | [link](https://outcomeschool.com/blog/one-hot-encoding) |
| 6 | [Precision vs Recall](step-01-machine-learning-foundations/006-precision-vs-recall.md) | 11 min | [link](https://outcomeschool.com/blog/precision-vs-recall) |
| 7 | [How does a confusion matrix work?](step-01-machine-learning-foundations/007-confusion-matrix.md) | 16 min | [link](https://outcomeschool.com/blog/confusion-matrix) |
| 8 | [How does the ROC curve and AUC work?](step-01-machine-learning-foundations/008-roc-curve-and-auc.md) | 17 min | [link](https://outcomeschool.com/blog/roc-curve-and-auc) |
| 9 | [What is Bayes' Theorem?](step-01-machine-learning-foundations/009-bayes-theorem.md) | 8 min | [link](https://outcomeschool.com/blog/bayes-theorem) |
| 10 | [How does Naive Bayes work?](step-01-machine-learning-foundations/010-naive-bayes.md) | 14 min | [link](https://outcomeschool.com/blog/naive-bayes) |
| 11 | [What are L1 and L2 Loss Functions?](step-01-machine-learning-foundations/011-l1-and-l2-loss-functions.md) | 3 min | [link](https://outcomeschool.com/blog/l1-and-l2-loss-functions) |
| 12 | [What is Regularization in Machine Learning? L1 vs L2 Explained](step-01-machine-learning-foundations/012-regularization-in-machine-learning.md) | 3 min | [link](https://outcomeschool.com/blog/regularization-in-machine-learning) |
| 13 | [Why do we split data into train, validation, and test sets?](step-01-machine-learning-foundations/013-train-validation-test-split.md) | 14 min | [link](https://outcomeschool.com/blog/train-validation-test-split) |
| 14 | [How does Cross-Validation work?](step-01-machine-learning-foundations/014-cross-validation.md) | 17 min | [link](https://outcomeschool.com/blog/cross-validation) |
| 15 | [How does the Bias-Variance Tradeoff work?](step-01-machine-learning-foundations/015-bias-variance-tradeoff.md) | 17 min | [link](https://outcomeschool.com/blog/bias-variance-tradeoff) |
| 16 | [How do Decision Trees and Random Forests work?](step-01-machine-learning-foundations/016-decision-trees-and-random-forests.md) | 18 min | [link](https://outcomeschool.com/blog/decision-trees-and-random-forests) |
| 17 | [How does Gradient Boosting work?](step-01-machine-learning-foundations/017-gradient-boosting.md) | 17 min | [link](https://outcomeschool.com/blog/gradient-boosting) |
| 18 | [How does a Support Vector Machine (SVM) work?](step-01-machine-learning-foundations/018-support-vector-machine-svm.md) | 20 min | [link](https://outcomeschool.com/blog/support-vector-machine-svm) |
| 19 | [How does K-Means Clustering work?](step-01-machine-learning-foundations/019-k-means-clustering.md) | 16 min | [link](https://outcomeschool.com/blog/k-means-clustering) |
| 20 | [How does Hierarchical Clustering work?](step-01-machine-learning-foundations/020-hierarchical-clustering.md) | 8 min | [link](https://outcomeschool.com/blog/hierarchical-clustering) |
| 21 | [How does PCA work?](step-01-machine-learning-foundations/021-principal-component-analysis-pca.md) | 19 min | [link](https://outcomeschool.com/blog/principal-component-analysis-pca) |
| 22 | [How does t-SNE visualize high-dimensional data?](step-01-machine-learning-foundations/022-t-sne.md) | 13 min | [link](https://outcomeschool.com/blog/t-sne) |
| 23 | [How does Data Augmentation work?](step-01-machine-learning-foundations/023-data-augmentation.md) | 14 min | [link](https://outcomeschool.com/blog/data-augmentation) |
| 24 | [What is Reinforcement Learning?](step-01-machine-learning-foundations/024-reinforcement-learning.md) | 15 min | [link](https://outcomeschool.com/blog/reinforcement-learning) |
| 25 | [What is a Markov Decision Process (MDP)?](step-01-machine-learning-foundations/025-markov-decision-process-mdp.md) | 17 min | [link](https://outcomeschool.com/blog/markov-decision-process-mdp) |
| 26 | [What is Exploration vs Exploitation in Reinforcement Learning?](step-01-machine-learning-foundations/026-exploration-vs-exploitation.md) | 18 min | [link](https://outcomeschool.com/blog/exploration-vs-exploitation) |
| 27 | [What is a Value Function? Q-Learning Explained Step by Step](step-01-machine-learning-foundations/027-value-function-and-q-learning.md) | 17 min | [link](https://outcomeschool.com/blog/value-function-and-q-learning) |
| 28 | [What is Policy Gradient? The REINFORCE Algorithm Explained](step-01-machine-learning-foundations/028-policy-gradient-reinforce.md) | 18 min | [link](https://outcomeschool.com/blog/policy-gradient-reinforce) |
| 29 | [What is Actor-Critic in Reinforcement Learning? The Advantage Function Explained](step-01-machine-learning-foundations/029-actor-critic.md) | 17 min | [link](https://outcomeschool.com/blog/actor-critic) |
| 30 | [How does Self-Supervised Learning work?](step-01-machine-learning-foundations/030-self-supervised-learning.md) | 12 min | [link](https://outcomeschool.com/blog/self-supervised-learning) |
| 31 | [How does Semi-Supervised Learning work?](step-01-machine-learning-foundations/031-semi-supervised-learning.md) | 7 min | [link](https://outcomeschool.com/blog/semi-supervised-learning) |
| 32 | [How does Active Learning pick which data to label?](step-01-machine-learning-foundations/032-active-learning.md) | 15 min | [link](https://outcomeschool.com/blog/active-learning) |
| 33 | [What is Contrastive Learning?](step-01-machine-learning-foundations/033-contrastive-learning.md) | 15 min | [link](https://outcomeschool.com/blog/contrastive-learning) |
| 34 | [How does a Recommendation System work?](step-01-machine-learning-foundations/034-recommendation-system.md) | 21 min | [link](https://outcomeschool.com/blog/recommendation-system) |
| 35 | [How does learning to rank work?](step-01-machine-learning-foundations/035-learning-to-rank.md) | 15 min | [link](https://outcomeschool.com/blog/learning-to-rank) |
| 36 | [What is Explainable AI?](step-01-machine-learning-foundations/036-explainable-ai-xai.md) | 7 min | [link](https://outcomeschool.com/blog/explainable-ai-xai) |
| 37 | [How does Mechanistic Interpretability work?](step-01-machine-learning-foundations/037-mechanistic-interpretability.md) | 19 min | [link](https://outcomeschool.com/blog/mechanistic-interpretability) |

## Step 2: Deep Learning and Neural Networks

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 38 | [What is a Neural Network and How Does It Work?](step-02-deep-learning-and-neural-networks/038-neural-network.md) | 17 min | [link](https://outcomeschool.com/blog/neural-network) |
| 39 | [What is Bias in Artificial Neural Network?](step-02-deep-learning-and-neural-networks/039-bias-in-artificial-neural-network.md) | 3 min | [link](https://outcomeschool.com/blog/bias-in-artificial-neural-network) |
| 40 | [What is a Multilayer Perceptron (MLP) and How Does It Work?](step-02-deep-learning-and-neural-networks/040-multilayer-perceptron-mlp.md) | 17 min | [link](https://outcomeschool.com/blog/multilayer-perceptron-mlp) |
| 41 | [What are Activation Functions in Neural Networks? Sigmoid, Tanh, ReLU, and Softmax Explained](step-02-deep-learning-and-neural-networks/041-activation-functions.md) | 17 min | [link](https://outcomeschool.com/blog/activation-functions) |
| 42 | [What is the Softmax Function and How Does It Work?](step-02-deep-learning-and-neural-networks/042-softmax-function.md) | 15 min | [link](https://outcomeschool.com/blog/softmax-function) |
| 43 | [What are Logits in Machine Learning?](step-02-deep-learning-and-neural-networks/043-logits-in-machine-learning.md) | 15 min | [link](https://outcomeschool.com/blog/logits-in-machine-learning) |
| 44 | [How Does Matrix Multiplication Work in Neural Networks?](step-02-deep-learning-and-neural-networks/044-matrix-multiplication-in-neural-networks.md) | 19 min | [link](https://outcomeschool.com/blog/matrix-multiplication-in-neural-networks) |
| 45 | [How Does Gradient Descent Work?](step-02-deep-learning-and-neural-networks/045-math-behind-gradient-descent.md) | 15 min | [link](https://outcomeschool.com/blog/math-behind-gradient-descent) |
| 46 | [What are Epoch, Batch, Batch Size, and Iteration in Machine Learning?](step-02-deep-learning-and-neural-networks/046-epoch-batch-and-iteration.md) | 16 min | [link](https://outcomeschool.com/blog/epoch-batch-and-iteration) |
| 47 | [How Does Backpropagation Work? The Math Explained Step by Step](step-02-deep-learning-and-neural-networks/047-math-behind-backpropagation.md) | 16 min | [link](https://outcomeschool.com/blog/math-behind-backpropagation) |
| 48 | [What are Optimizers in Deep Learning? SGD, Momentum, RMSProp, and Adam Explained](step-02-deep-learning-and-neural-networks/048-optimizers-in-deep-learning.md) | 16 min | [link](https://outcomeschool.com/blog/optimizers-in-deep-learning) |
| 49 | [How do learning rate schedules and warmup work?](step-02-deep-learning-and-neural-networks/049-learning-rate-schedules-and-warmup.md) | 16 min | [link](https://outcomeschool.com/blog/learning-rate-schedules-and-warmup) |
| 50 | [Why do vanishing and exploding gradients happen?](step-02-deep-learning-and-neural-networks/050-vanishing-and-exploding-gradients.md) | 18 min | [link](https://outcomeschool.com/blog/vanishing-and-exploding-gradients) |
| 51 | [Why Do We Initialize Weights Randomly in Neural Networks?](step-02-deep-learning-and-neural-networks/051-random-weight-initialization.md) | 20 min | [link](https://outcomeschool.com/blog/random-weight-initialization) |
| 52 | [What is Entropy in Information Theory?](step-02-deep-learning-and-neural-networks/052-entropy-in-information-theory.md) | 8 min | [link](https://outcomeschool.com/blog/entropy-in-information-theory) |
| 53 | [What is Cross-Entropy Loss?](step-02-deep-learning-and-neural-networks/053-math-behind-cross-entropy-loss.md) | 17 min | [link](https://outcomeschool.com/blog/math-behind-cross-entropy-loss) |
| 54 | [What is KL Divergence? The Math Explained Step by Step](step-02-deep-learning-and-neural-networks/054-kl-divergence.md) | 16 min | [link](https://outcomeschool.com/blog/kl-divergence) |
| 55 | [What is Dropout in Neural Networks?](step-02-deep-learning-and-neural-networks/055-dropout-in-neural-networks.md) | 14 min | [link](https://outcomeschool.com/blog/dropout-in-neural-networks) |
| 56 | [How does early stopping work?](step-02-deep-learning-and-neural-networks/056-early-stopping.md) | 12 min | [link](https://outcomeschool.com/blog/early-stopping) |
| 57 | [Hyperparameter tuning](step-02-deep-learning-and-neural-networks/057-hyperparameter-tuning.md) | 16 min | [link](https://outcomeschool.com/blog/hyperparameter-tuning) |
| 58 | [Batch Normalization vs Layer Normalization](step-02-deep-learning-and-neural-networks/058-batch-normalization-vs-layer-normalization.md) | 9 min | [link](https://outcomeschool.com/blog/batch-normalization-vs-layer-normalization) |
| 59 | [What is RMSNorm? Root Mean Square Layer Normalization Explained](step-02-deep-learning-and-neural-networks/059-rmsnorm-root-mean-square-layer-normalization.md) | 13 min | [link](https://outcomeschool.com/blog/rmsnorm-root-mean-square-layer-normalization) |
| 60 | [Convolutional Neural Networks](step-02-deep-learning-and-neural-networks/060-convolutional-neural-network-cnn.md) | 19 min | [link](https://outcomeschool.com/blog/convolutional-neural-network-cnn) |
| 61 | [How does Object Detection work?](step-02-deep-learning-and-neural-networks/061-object-detection.md) | 17 min | [link](https://outcomeschool.com/blog/object-detection) |
| 62 | [How does Semantic Segmentation work?](step-02-deep-learning-and-neural-networks/062-semantic-segmentation.md) | 14 min | [link](https://outcomeschool.com/blog/semantic-segmentation) |
| 63 | [How does a face recognition system work?](step-02-deep-learning-and-neural-networks/063-face-recognition.md) | 17 min | [link](https://outcomeschool.com/blog/face-recognition) |
| 64 | [What is a Recurrent Neural Network (RNN)?](step-02-deep-learning-and-neural-networks/064-recurrent-neural-network.md) | 4 min | [link](https://outcomeschool.com/blog/recurrent-neural-network) |
| 65 | [How do LSTM and GRU work?](step-02-deep-learning-and-neural-networks/065-lstm-and-gru.md) | 19 min | [link](https://outcomeschool.com/blog/lstm-and-gru) |
| 66 | [What is Teacher Forcing in Sequence Models?](step-02-deep-learning-and-neural-networks/066-teacher-forcing.md) | 7 min | [link](https://outcomeschool.com/blog/teacher-forcing) |
| 67 | [How does OCR with Deep Learning work?](step-02-deep-learning-and-neural-networks/067-optical-character-recognition-ocr.md) | 15 min | [link](https://outcomeschool.com/blog/optical-character-recognition-ocr) |
| 68 | [How does PyTorch work?](step-02-deep-learning-and-neural-networks/068-how-does-pytorch-work.md) | 18 min | [link](https://outcomeschool.com/blog/how-does-pytorch-work) |
| 69 | [How does TensorFlow work?](step-02-deep-learning-and-neural-networks/069-how-does-the-machine-learning-library-tensorflow-work.md) | 9 min | [link](https://outcomeschool.com/blog/how-does-the-machine-learning-library-tensorflow-work) |

## Step 3: Generative AI and the Transformer Architecture

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 70 | [What is Generative AI?](step-03-generative-ai-and-the-transformer-architecture/070-what-is-generative-ai.md) | 14 min | [link](https://outcomeschool.com/blog/what-is-generative-ai) |
| 71 | [How does an LLM work?](step-03-generative-ai-and-the-transformer-architecture/071-large-language-model-llm.md) | 18 min | [link](https://outcomeschool.com/blog/large-language-model-llm) |
| 72 | [Inside ChatGPT: What Happens After You Hit Enter](step-03-generative-ai-and-the-transformer-architecture/072-inside-chatgpt-what-happens-after.md) | 3 min | [link](https://outcomeschool.substack.com/p/inside-chatgpt-what-happens-after) |
| 73 | [What are Autoregressive Models?](step-03-generative-ai-and-the-transformer-architecture/073-autoregressive-models.md) | 20 min | [link](https://outcomeschool.com/blog/autoregressive-models) |
| 74 | [Tokenization in LLMs](step-03-generative-ai-and-the-transformer-architecture/074-tokenization-in-llms.md) | 18 min | [link](https://outcomeschool.com/blog/tokenization-in-llms) |
| 75 | [What is Byte Pair Encoding (BPE) in LLMs?](step-03-generative-ai-and-the-transformer-architecture/075-bpe-in-llms.md) | 12 min | [link](https://outcomeschool.com/blog/bpe-in-llms) |
| 76 | [What are Embeddings?](step-03-generative-ai-and-the-transformer-architecture/076-what-are-embeddings.md) | 19 min | [link](https://outcomeschool.com/blog/what-are-embeddings) |
| 77 | [How does Word2Vec work?](step-03-generative-ai-and-the-transformer-architecture/077-word2vec.md) | 19 min | [link](https://outcomeschool.com/blog/word2vec) |
| 78 | [How do RNNs and Transformers differ?](step-03-generative-ai-and-the-transformer-architecture/078-how-do-rnns-and-transformers-differ.md) | 8 min | [link](https://outcomeschool.com/blog/how-do-rnns-and-transformers-differ) |
| 79 | [How Does the Transformer Architecture Work?](step-03-generative-ai-and-the-transformer-architecture/079-decoding-transformer-architecture.md) | 20 min | [link](https://outcomeschool.com/blog/decoding-transformer-architecture) |
| 80 | [Encoder vs Decoder in Transformers](step-03-generative-ai-and-the-transformer-architecture/080-encoder-vs-decoder-in-transformers.md) | 11 min | [link](https://outcomeschool.com/blog/encoder-vs-decoder-in-transformers) |
| 81 | [What is Self Attention in Transformers?](step-03-generative-ai-and-the-transformer-architecture/081-self-attention-in-transformers.md) | 14 min | [link](https://outcomeschool.com/blog/self-attention-in-transformers) |
| 82 | [How Does Attention Work? The Math Behind Q, K, and V](step-03-generative-ai-and-the-transformer-architecture/082-math-behind-attention-qkv.md) | 14 min | [link](https://outcomeschool.com/blog/math-behind-attention-qkv) |
| 83 | [Why Do We Scale Attention by √dₖ?](step-03-generative-ai-and-the-transformer-architecture/083-scaling-dot-product-attention.md) | 17 min | [link](https://outcomeschool.com/blog/scaling-dot-product-attention) |
| 84 | [What is Causal Masking in Attention?](step-03-generative-ai-and-the-transformer-architecture/084-causal-masking-in-attention.md) | 10 min | [link](https://outcomeschool.com/blog/causal-masking-in-attention) |
| 85 | [What is Multi-Head Attention in Transformers?](step-03-generative-ai-and-the-transformer-architecture/085-multi-head-attention-in-transformers.md) | 15 min | [link](https://outcomeschool.com/blog/multi-head-attention-in-transformers) |
| 86 | [What is Cross Attention in Transformers?](step-03-generative-ai-and-the-transformer-architecture/086-cross-attention-in-transformers.md) | 16 min | [link](https://outcomeschool.com/blog/cross-attention-in-transformers) |
| 87 | [Positional Embeddings in LLMs](step-03-generative-ai-and-the-transformer-architecture/087-positional-embeddings-in-llms.md) | 1 min | [link](https://outcomeschool.substack.com/p/positional-embeddings-in-llms) |
| 88 | [What is RoPE (Rotary Position Embedding)? The Math Behind It](step-03-generative-ai-and-the-transformer-architecture/088-math-behind-rope-rotary-position-embedding.md) | 16 min | [link](https://outcomeschool.com/blog/math-behind-rope-rotary-position-embedding) |
| 89 | [What is the Feed-Forward Network in LLMs?](step-03-generative-ai-and-the-transformer-architecture/089-feed-forward-networks-in-llms.md) | 21 min | [link](https://outcomeschool.com/blog/feed-forward-networks-in-llms) |
| 90 | [How does SwiGLU work?](step-03-generative-ai-and-the-transformer-architecture/090-swiglu.md) | 16 min | [link](https://outcomeschool.com/blog/swiglu) |

## Step 4: How LLMs Generate Text

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 91 | [How does Temperature control LLM output?](step-04-how-llms-generate-text/091-how-does-temperature-control-llm-output.md) | 17 min | [link](https://outcomeschool.com/blog/how-does-temperature-control-llm-output) |
| 92 | [How do Top-k and Top-p Sampling work?](step-04-how-llms-generate-text/092-how-do-top-k-and-top-p-sampling-work.md) | 19 min | [link](https://outcomeschool.com/blog/how-do-top-k-and-top-p-sampling-work) |
| 93 | [How do Greedy Decoding and Beam Search differ?](step-04-how-llms-generate-text/093-greedy-decoding-vs-beam-search.md) | 19 min | [link](https://outcomeschool.com/blog/greedy-decoding-vs-beam-search) |
| 94 | [What are Log Probabilities (Logprobs) in LLMs?](step-04-how-llms-generate-text/094-logprobs-in-llms.md) | 15 min | [link](https://outcomeschool.com/blog/logprobs-in-llms) |
| 95 | [Stop Tokens in LLMs](step-04-how-llms-generate-text/095-stop-tokens-in-llms.md) | 19 min | [link](https://outcomeschool.com/blog/stop-tokens-in-llms) |
| 96 | [How does Constrained Decoding work?](step-04-how-llms-generate-text/096-constrained-decoding.md) | 19 min | [link](https://outcomeschool.com/blog/constrained-decoding) |
| 97 | [How does Token Streaming work?](step-04-how-llms-generate-text/097-how-does-token-streaming-work.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-token-streaming-work) |
| 98 | [How does the Context Window work?](step-04-how-llms-generate-text/098-context-window.md) | 12 min | [link](https://outcomeschool.com/blog/context-window) |
| 99 | [What is the Lost in the Middle Problem in LLMs?](step-04-how-llms-generate-text/099-lost-in-the-middle-problem-in-llms.md) | 23 min | [link](https://outcomeschool.com/blog/lost-in-the-middle-problem-in-llms) |
| 100 | [Why Do LLMs Hallucinate? The Token-Level Explanation](step-04-how-llms-generate-text/100-why-do-llms-hallucinate-the-token-level-explanation.md) | 20 min | [link](https://outcomeschool.com/blog/why-do-llms-hallucinate-the-token-level-explanation) |

## Step 5: Modern LLM Architecture

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 101 | [What is Mixture of Experts (MoE)?](step-05-modern-llm-architecture/101-mixture-of-experts.md) | 16 min | [link](https://outcomeschool.com/blog/mixture-of-experts) |
| 102 | [What is Grouped Query Attention (GQA)?](step-05-modern-llm-architecture/102-grouped-query-attention.md) | 19 min | [link](https://outcomeschool.com/blog/grouped-query-attention) |
| 103 | [How does Multi-Head Latent Attention work?](step-05-modern-llm-architecture/103-multi-head-latent-attention-mla.md) | 17 min | [link](https://outcomeschool.com/blog/multi-head-latent-attention-mla) |
| 104 | [How does Sliding Window Attention work?](step-05-modern-llm-architecture/104-how-does-sliding-window-attention-work.md) | 14 min | [link](https://outcomeschool.com/blog/how-does-sliding-window-attention-work) |
| 105 | [How do Attention Sinks work?](step-05-modern-llm-architecture/105-how-do-attention-sinks-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-do-attention-sinks-work) |
| 106 | [What is Flash Attention and Why Is It So Fast?](step-05-modern-llm-architecture/106-decoding-flash-attention.md) | 25 min | [link](https://outcomeschool.com/blog/decoding-flash-attention) |
| 107 | [What is DeepSeek-V4 and How Does It Work? Architecture Explained](step-05-modern-llm-architecture/107-decoding-deepseek-v4.md) | 21 min | [link](https://outcomeschool.com/blog/decoding-deepseek-v4) |

## Step 6: Types of Language Models

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 108 | [What are Small Language Models (SLMs)?](step-06-types-of-language-models/108-small-language-models-slms.md) | 20 min | [link](https://outcomeschool.com/blog/small-language-models-slms) |
| 109 | [What are Large Reasoning Models (LRMs)?](step-06-types-of-language-models/109-large-reasoning-models.md) | 21 min | [link](https://outcomeschool.com/blog/large-reasoning-models) |
| 110 | [What are Recursive Language Models (RLMs)?](step-06-types-of-language-models/110-recursive-language-models.md) | 13 min | [link](https://outcomeschool.com/blog/recursive-language-models) |
| 111 | [How do Diffusion Language Models (DLMs) work?](step-06-types-of-language-models/111-how-do-diffusion-language-models-dlms-work.md) | 19 min | [link](https://outcomeschool.com/blog/how-do-diffusion-language-models-dlms-work) |
| 112 | [Jev and System One Models Explained](step-06-types-of-language-models/112-jev-and-system-one-models-explained.md) | 20 min | [link](https://outcomeschool.com/blog/jev-and-system-one-models-explained) |

## Step 7: Training, Fine-Tuning, and Alignment

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 113 | [How does Pretraining work?](step-07-training-fine-tuning-and-alignment/113-llm-pretraining.md) | 16 min | [link](https://outcomeschool.com/blog/llm-pretraining) |
| 114 | [What are the Chinchilla scaling laws?](step-07-training-fine-tuning-and-alignment/114-chinchilla-scaling-laws.md) | 16 min | [link](https://outcomeschool.com/blog/chinchilla-scaling-laws) |
| 115 | [How does Fine-Tuning work?](step-07-training-fine-tuning-and-alignment/115-how-does-fine-tuning-work.md) | 15 min | [link](https://outcomeschool.com/blog/how-does-fine-tuning-work) |
| 116 | [How does Instruction Tuning work?](step-07-training-fine-tuning-and-alignment/116-instruction-tuning.md) | 17 min | [link](https://outcomeschool.com/blog/instruction-tuning) |
| 117 | [What is LoRA (Low-Rank Adaptation)?](step-07-training-fine-tuning-and-alignment/117-lora-low-rank-adaptation-of-llms.md) | 14 min | [link](https://outcomeschool.com/blog/lora-low-rank-adaptation-of-llms) |
| 118 | [How does QLoRA fine-tune on one GPU?](step-07-training-fine-tuning-and-alignment/118-quantized-low-rank-adaptation-qlora.md) | 20 min | [link](https://outcomeschool.com/blog/quantized-low-rank-adaptation-qlora) |
| 119 | [How does Prefix Tuning work?](step-07-training-fine-tuning-and-alignment/119-how-does-prefix-tuning-work.md) | 25 min | [link](https://outcomeschool.com/blog/how-does-prefix-tuning-work) |
| 120 | [How does Knowledge Distillation work?](step-07-training-fine-tuning-and-alignment/120-how-does-knowledge-distillation-work.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-knowledge-distillation-work) |
| 121 | [What is Continual Learning in LLMs? Solving Catastrophic Forgetting](step-07-training-fine-tuning-and-alignment/121-continual-learning-in-llms.md) | 14 min | [link](https://outcomeschool.com/blog/continual-learning-in-llms) |
| 122 | [What is Deep RL from Human Preferences? The Paper That Started RLHF](step-07-training-fine-tuning-and-alignment/122-decoding-deep-rl-from-human-preferences.md) | 16 min | [link](https://outcomeschool.com/blog/decoding-deep-rl-from-human-preferences) |
| 123 | [What is InstructGPT? How GPT-3 Learned to Follow Instructions](step-07-training-fine-tuning-and-alignment/123-decoding-instructgpt.md) | 17 min | [link](https://outcomeschool.com/blog/decoding-instructgpt) |
| 124 | [What is RLHF? Reinforcement Learning from Human Feedback Explained](step-07-training-fine-tuning-and-alignment/124-reinforcement-learning-from-human-feedback-rlhf.md) | 21 min | [link](https://outcomeschool.com/blog/reinforcement-learning-from-human-feedback-rlhf) |
| 125 | [What is a Reward Model and How Is It Trained?](step-07-training-fine-tuning-and-alignment/125-reward-model.md) | 17 min | [link](https://outcomeschool.com/blog/reward-model) |
| 126 | [What is Reward Hacking in Reinforcement Learning and How Do We Prevent It?](step-07-training-fine-tuning-and-alignment/126-reward-hacking.md) | 16 min | [link](https://outcomeschool.com/blog/reward-hacking) |
| 127 | [What is RLAIF? Reinforcement Learning from AI Feedback Explained](step-07-training-fine-tuning-and-alignment/127-reinforcement-learning-from-ai-feedback-rlaif.md) | 15 min | [link](https://outcomeschool.com/blog/reinforcement-learning-from-ai-feedback-rlaif) |
| 128 | [What is Proximal Policy Optimization (PPO)?](step-07-training-fine-tuning-and-alignment/128-proximal-policy-optimization-ppo.md) | 13 min | [link](https://outcomeschool.com/blog/proximal-policy-optimization-ppo) |
| 129 | [What is Direct Preference Optimization (DPO)?](step-07-training-fine-tuning-and-alignment/129-direct-preference-optimization-dpo.md) | 15 min | [link](https://outcomeschool.com/blog/direct-preference-optimization-dpo) |
| 130 | [What is Group Relative Policy Optimization (GRPO)?](step-07-training-fine-tuning-and-alignment/130-group-relative-policy-optimization-grpo.md) | 17 min | [link](https://outcomeschool.com/blog/group-relative-policy-optimization-grpo) |
| 131 | [What is Reinforcement Learning with Verifiable Rewards (RLVR)?](step-07-training-fine-tuning-and-alignment/131-reinforcement-learning-with-verifiable-rewards-rlvr.md) | 15 min | [link](https://outcomeschool.com/blog/reinforcement-learning-with-verifiable-rewards-rlvr) |

## Step 8: Prompt Engineering and Context Engineering

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 132 | [How does Prompt Engineering work?](step-08-prompt-engineering-and-context-engineering/132-prompt-engineering.md) | 13 min | [link](https://outcomeschool.com/blog/prompt-engineering) |
| 133 | [How does the System Prompt work?](step-08-prompt-engineering-and-context-engineering/133-system-prompt.md) | 15 min | [link](https://outcomeschool.com/blog/system-prompt) |
| 134 | [How does In-Context Learning work?](step-08-prompt-engineering-and-context-engineering/134-in-context-learning.md) | 12 min | [link](https://outcomeschool.com/blog/in-context-learning) |
| 135 | [How does Chain-of-Thought (CoT) Prompting work?](step-08-prompt-engineering-and-context-engineering/135-how-does-chain-of-thought-prompting-work.md) | 14 min | [link](https://outcomeschool.com/blog/how-does-chain-of-thought-prompting-work) |
| 136 | [How does Self-Consistency Prompting work?](step-08-prompt-engineering-and-context-engineering/136-self-consistency-prompting.md) | 14 min | [link](https://outcomeschool.com/blog/self-consistency-prompting) |
| 137 | [How does Tree of Thoughts work?](step-08-prompt-engineering-and-context-engineering/137-how-does-tree-of-thoughts-work.md) | 17 min | [link](https://outcomeschool.com/blog/how-does-tree-of-thoughts-work) |
| 138 | [How does Prompt Chaining work?](step-08-prompt-engineering-and-context-engineering/138-how-does-prompt-chaining-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-does-prompt-chaining-work) |
| 139 | [How does Prompt Caching work?](step-08-prompt-engineering-and-context-engineering/139-how-does-prompt-caching-work.md) | 19 min | [link](https://outcomeschool.com/blog/how-does-prompt-caching-work) |
| 140 | [What is Context Engineering?](step-08-prompt-engineering-and-context-engineering/140-context-engineering.md) | 21 min | [link](https://outcomeschool.com/blog/context-engineering) |
| 141 | [How does Context Compaction work?](step-08-prompt-engineering-and-context-engineering/141-how-does-context-compaction-work.md) | 17 min | [link](https://outcomeschool.com/blog/how-does-context-compaction-work) |

## Step 9: Vector Search and Retrieval-Augmented Generation (RAG)

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 142 | [How does an embedding model work?](step-09-vector-search-and-retrieval-augmented-generation-rag/142-embedding-model.md) | 17 min | [link](https://outcomeschool.com/blog/embedding-model) |
| 143 | [How does Cosine Similarity work?](step-09-vector-search-and-retrieval-augmented-generation-rag/143-cosine-similarity.md) | 14 min | [link](https://outcomeschool.com/blog/cosine-similarity) |
| 144 | [How does a Vector Database work?](step-09-vector-search-and-retrieval-augmented-generation-rag/144-how-does-a-vector-database-work.md) | 31 min | [link](https://outcomeschool.com/blog/how-does-a-vector-database-work) |
| 145 | [How does Approximate Nearest Neighbor (ANN) Search work?](step-09-vector-search-and-retrieval-augmented-generation-rag/145-how-does-approximate-nearest-neighbor-ann-search-work.md) | 22 min | [link](https://outcomeschool.com/blog/how-does-approximate-nearest-neighbor-ann-search-work) |
| 146 | [How does HNSW work?](step-09-vector-search-and-retrieval-augmented-generation-rag/146-hierarchical-navigable-small-world-hnsw.md) | 16 min | [link](https://outcomeschool.com/blog/hierarchical-navigable-small-world-hnsw) |
| 147 | [How does Semantic Search work?](step-09-vector-search-and-retrieval-augmented-generation-rag/147-how-does-semantic-search-work.md) | 21 min | [link](https://outcomeschool.com/blog/how-does-semantic-search-work) |
| 148 | [How does an Inverted Index work?](step-09-vector-search-and-retrieval-augmented-generation-rag/148-inverted-index.md) | 17 min | [link](https://outcomeschool.com/blog/inverted-index) |
| 149 | [How does BM25 work?](step-09-vector-search-and-retrieval-augmented-generation-rag/149-bm25.md) | 16 min | [link](https://outcomeschool.com/blog/bm25) |
| 150 | [How do sparse and dense embeddings differ?](step-09-vector-search-and-retrieval-augmented-generation-rag/150-sparse-vs-dense-embeddings.md) | 21 min | [link](https://outcomeschool.com/blog/sparse-vs-dense-embeddings) |
| 151 | [How does Hybrid Search work?](step-09-vector-search-and-retrieval-augmented-generation-rag/151-how-does-hybrid-search-work.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-hybrid-search-work) |
| 152 | [How does a Reranker work?](step-09-vector-search-and-retrieval-augmented-generation-rag/152-how-does-a-reranker-work.md) | 23 min | [link](https://outcomeschool.com/blog/how-does-a-reranker-work) |
| 153 | [What is ColBERT? Late Interaction Retrieval Explained](step-09-vector-search-and-retrieval-augmented-generation-rag/153-decoding-colbert.md) | 19 min | [link](https://outcomeschool.com/blog/decoding-colbert) |
| 154 | [How does RAG work?](step-09-vector-search-and-retrieval-augmented-generation-rag/154-retrieval-augmented-generation-rag.md) | 14 min | [link](https://outcomeschool.com/blog/retrieval-augmented-generation-rag) |
| 155 | [How to Chunk Documents for RAG? Chunking Strategies Explained](step-09-vector-search-and-retrieval-augmented-generation-rag/155-chunking-strategies-for-rag.md) | 31 min | [link](https://outcomeschool.com/blog/chunking-strategies-for-rag) |
| 156 | [How does Contextual Retrieval work?](step-09-vector-search-and-retrieval-augmented-generation-rag/156-how-does-contextual-retrieval-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-does-contextual-retrieval-work) |
| 157 | [How does HyDE work in RAG?](step-09-vector-search-and-retrieval-augmented-generation-rag/157-how-does-hyde-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-does-hyde-work) |
| 158 | [How do Query Rewriting and Multi-Query Retrieval work?](step-09-vector-search-and-retrieval-augmented-generation-rag/158-how-do-query-rewriting-and-multi-query-retrieval-work.md) | 15 min | [link](https://outcomeschool.com/blog/how-do-query-rewriting-and-multi-query-retrieval-work) |
| 159 | [How does an Embedding Cache work?](step-09-vector-search-and-retrieval-augmented-generation-rag/159-how-does-an-embedding-cache-work.md) | 21 min | [link](https://outcomeschool.com/blog/how-does-an-embedding-cache-work) |
| 160 | [How does Semantic Caching work?](step-09-vector-search-and-retrieval-augmented-generation-rag/160-how-does-semantic-caching-work.md) | 15 min | [link](https://outcomeschool.com/blog/how-does-semantic-caching-work) |
| 161 | [What is Agentic RAG?](step-09-vector-search-and-retrieval-augmented-generation-rag/161-agentic-rag.md) | 15 min | [link](https://outcomeschool.com/blog/agentic-rag) |
| 162 | [What is GraphRAG? How Knowledge Graphs Improve RAG](step-09-vector-search-and-retrieval-augmented-generation-rag/162-graphrag.md) | 14 min | [link](https://outcomeschool.com/blog/graphrag) |
| 163 | [What is Vectorless RAG? RAG Without Embeddings or a Vector Database](step-09-vector-search-and-retrieval-augmented-generation-rag/163-vectorless-rag.md) | 21 min | [link](https://outcomeschool.com/blog/vectorless-rag) |

## Step 10: AI Agents and Agentic Systems

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 164 | [What is an AI Agent? How It Works](step-10-ai-agents-and-agentic-systems/164-ai-agent.md) | 22 min | [link](https://outcomeschool.com/blog/ai-agent) |
| 165 | [How does Function Calling work in LLMs?](step-10-ai-agents-and-agentic-systems/165-how-does-function-calling-work-in-llms.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-function-calling-work-in-llms) |
| 166 | [What is an AI Agent Loop?](step-10-ai-agents-and-agentic-systems/166-ai-agent-loop.md) | 20 min | [link](https://outcomeschool.com/blog/ai-agent-loop) |
| 167 | [What is a ReAct Agent?](step-10-ai-agents-and-agentic-systems/167-react-agent.md) | 19 min | [link](https://outcomeschool.com/blog/react-agent) |
| 168 | [What is a Plan-and-Execute Agent?](step-10-ai-agents-and-agentic-systems/168-plan-and-execute-agent.md) | 15 min | [link](https://outcomeschool.com/blog/plan-and-execute-agent) |
| 169 | [What is a Reflection Agent?](step-10-ai-agents-and-agentic-systems/169-reflection-agent.md) | 17 min | [link](https://outcomeschool.com/blog/reflection-agent) |
| 170 | [How does AI Agent Memory work?](step-10-ai-agents-and-agentic-systems/170-ai-agent-memory.md) | 17 min | [link](https://outcomeschool.com/blog/ai-agent-memory) |
| 171 | [How does ChatGPT remember you?](step-10-ai-agents-and-agentic-systems/171-how-does-chatgpt-remember-you.md) | 15 min | [link](https://outcomeschool.com/blog/how-does-chatgpt-remember-you) |
| 172 | [What is MCP (Model Context Protocol)?](step-10-ai-agents-and-agentic-systems/172-what-is-mcp-model-context-protocol.md) | 16 min | [link](https://outcomeschool.com/blog/what-is-mcp-model-context-protocol) |
| 173 | [What are Agent Skills?](step-10-ai-agents-and-agentic-systems/173-what-are-agent-skills.md) | 20 min | [link](https://outcomeschool.com/blog/what-are-agent-skills) |
| 174 | [What is OKF (Open Knowledge Format)?](step-10-ai-agents-and-agentic-systems/174-what-is-okf-open-knowledge-format.md) | 21 min | [link](https://outcomeschool.com/blog/what-is-okf-open-knowledge-format) |
| 175 | [What are Multi-Agent Systems?](step-10-ai-agents-and-agentic-systems/175-multi-agent-systems.md) | 20 min | [link](https://outcomeschool.com/blog/multi-agent-systems) |
| 176 | [What are AI SubAgents?](step-10-ai-agents-and-agentic-systems/176-ai-subagents.md) | 9 min | [link](https://outcomeschool.com/blog/ai-subagents) |
| 177 | [How AI Agents Communicate](step-10-ai-agents-and-agentic-systems/177-how-ai-agents-communicate.md) | 19 min | [link](https://outcomeschool.com/blog/how-ai-agents-communicate) |
| 178 | [What is AI Orchestration?](step-10-ai-agents-and-agentic-systems/178-ai-orchestration.md) | 18 min | [link](https://outcomeschool.com/blog/ai-orchestration) |
| 179 | [What is Sakana Fugu? The Technical Report Explained](step-10-ai-agents-and-agentic-systems/179-decoding-sakana-fugu.md) | 33 min | [link](https://outcomeschool.com/blog/decoding-sakana-fugu) |
| 180 | [How do Computer-Use Agents work?](step-10-ai-agents-and-agentic-systems/180-how-do-computer-use-agents-work.md) | 17 min | [link](https://outcomeschool.com/blog/how-do-computer-use-agents-work) |
| 181 | [How do Browser Agents work?](step-10-ai-agents-and-agentic-systems/181-how-do-browser-agents-work.md) | 14 min | [link](https://outcomeschool.com/blog/how-do-browser-agents-work) |
| 182 | [How does a deep research agent work?](step-10-ai-agents-and-agentic-systems/182-deep-research-agent.md) | 14 min | [link](https://outcomeschool.com/blog/deep-research-agent) |
| 183 | [How do Human-in-the-Loop agents work?](step-10-ai-agents-and-agentic-systems/183-human-in-the-loop-agents.md) | 13 min | [link](https://outcomeschool.com/blog/human-in-the-loop-agents) |

## Step 11: Agentic Engineering and Agent Frameworks

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 184 | [What is Harness Engineering?](step-11-agentic-engineering-and-agent-frameworks/184-harness-engineering-in-ai.md) | 12 min | [link](https://outcomeschool.com/blog/harness-engineering-in-ai) |
| 185 | [What is Loop Engineering?](step-11-agentic-engineering-and-agent-frameworks/185-what-is-loop-engineering.md) | 21 min | [link](https://outcomeschool.com/blog/what-is-loop-engineering) |
| 186 | [What is Graph Engineering?](step-11-agentic-engineering-and-agent-frameworks/186-what-is-graph-engineering.md) | 27 min | [link](https://outcomeschool.com/blog/what-is-graph-engineering) |
| 187 | [AI Is Only as Good as Our Definition of Done](step-11-agentic-engineering-and-agent-frameworks/187-ai-is-only-as-good-as-our-definition-of-done.md) | 11 min | [link](https://outcomeschool.com/blog/ai-is-only-as-good-as-our-definition-of-done) |
| 188 | [How does LangChain work?](step-11-agentic-engineering-and-agent-frameworks/188-how-does-langchain-work.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-langchain-work) |
| 189 | [How does LangGraph work?](step-11-agentic-engineering-and-agent-frameworks/189-how-does-langgraph-work.md) | 22 min | [link](https://outcomeschool.com/blog/how-does-langgraph-work) |
| 190 | [How does Claude Code work?](step-11-agentic-engineering-and-agent-frameworks/190-how-does-claude-code-work.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-claude-code-work) |
| 191 | [How does Cursor work?](step-11-agentic-engineering-and-agent-frameworks/191-how-does-cursor-work.md) | 18 min | [link](https://outcomeschool.com/blog/how-does-cursor-work) |

## Step 12: LLM Inference Engineering

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 192 | [LLM Inference Optimization](step-12-llm-inference-engineering/192-llm-inference-optimization.md) | 13 min | [link](https://outcomeschool.com/blog/llm-inference-optimization) |
| 193 | [Prefill vs Decode: LLM Inference Optimization](step-12-llm-inference-engineering/193-prefill-vs-decode-llm-inference-optimization.md) | 35 min | [link](https://outcomeschool.com/blog/prefill-vs-decode-llm-inference-optimization) |
| 194 | [What is Prefill-Decode Disaggregation in LLM Inference?](step-12-llm-inference-engineering/194-prefill-decode-disaggregation.md) | 22 min | [link](https://outcomeschool.com/blog/prefill-decode-disaggregation) |
| 195 | [What is KV Cache in LLMs?](step-12-llm-inference-engineering/195-kv-cache-in-llms.md) | 12 min | [link](https://outcomeschool.com/blog/kv-cache-in-llms) |
| 196 | [What is KV Cache Compression?](step-12-llm-inference-engineering/196-kv-cache-compression.md) | 21 min | [link](https://outcomeschool.com/blog/kv-cache-compression) |
| 197 | [How does an LLM use GPU memory?](step-12-llm-inference-engineering/197-llm-gpu-memory.md) | 14 min | [link](https://outcomeschool.com/blog/llm-gpu-memory) |
| 198 | [What is Paged Attention in LLMs?](step-12-llm-inference-engineering/198-paged-attention-in-llms.md) | 12 min | [link](https://outcomeschool.com/blog/paged-attention-in-llms) |
| 199 | [What is Continuous Batching in LLMs?](step-12-llm-inference-engineering/199-continuous-batching-in-llms.md) | 20 min | [link](https://outcomeschool.com/blog/continuous-batching-in-llms) |
| 200 | [What is Speculative Decoding?](step-12-llm-inference-engineering/200-speculative-decoding.md) | 20 min | [link](https://outcomeschool.com/blog/speculative-decoding) |
| 201 | [What is N-gram Speculation in LLMs?](step-12-llm-inference-engineering/201-n-gram-speculation-in-llms.md) | 20 min | [link](https://outcomeschool.com/blog/n-gram-speculation-in-llms) |
| 202 | [What is Medusa? Multi-Head Speculative Decoding Explained](step-12-llm-inference-engineering/202-decoding-medusa.md) | 11 min | [link](https://outcomeschool.com/blog/decoding-medusa) |
| 203 | [What is EAGLE? Feature-Level Speculative Decoding Explained](step-12-llm-inference-engineering/203-decoding-eagle.md) | 9 min | [link](https://outcomeschool.com/blog/decoding-eagle) |
| 204 | [How does Model Quantization work?](step-12-llm-inference-engineering/204-how-does-model-quantization-work.md) | 22 min | [link](https://outcomeschool.com/blog/how-does-model-quantization-work) |
| 205 | [How does GGUF work?](step-12-llm-inference-engineering/205-how-does-gguf-work.md) | 21 min | [link](https://outcomeschool.com/blog/how-does-gguf-work) |
| 206 | [How does llama.cpp run LLMs on everyday hardware?](step-12-llm-inference-engineering/206-how-does-llama-cpp-run-llms-on-everyday-hardware.md) | 19 min | [link](https://outcomeschool.com/blog/how-does-llama-cpp-run-llms-on-everyday-hardware) |
| 207 | [How does Ollama work?](step-12-llm-inference-engineering/207-how-does-ollama-work.md) | 18 min | [link](https://outcomeschool.com/blog/how-does-ollama-work) |
| 208 | [How does vLLM work?](step-12-llm-inference-engineering/208-how-does-vllm-work.md) | 22 min | [link](https://outcomeschool.com/blog/how-does-vllm-work) |
| 209 | [How does SGLang work?](step-12-llm-inference-engineering/209-how-does-sglang-work.md) | 25 min | [link](https://outcomeschool.com/blog/how-does-sglang-work) |
| 210 | [How does TensorRT-LLM work?](step-12-llm-inference-engineering/210-how-does-tensorrt-llm-work.md) | 47 min | [link](https://outcomeschool.com/blog/how-does-tensorrt-llm-work) |

## Step 13: Evaluation and Observability

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 211 | [What is LLM Evaluation? Metrics, Benchmarks, and Methods Explained](step-13-evaluation-and-observability/211-llm-evaluation.md) | 20 min | [link](https://outcomeschool.com/blog/llm-evaluation) |
| 212 | [What is perplexity in a language model?](step-13-evaluation-and-observability/212-perplexity-in-language-models.md) | 9 min | [link](https://outcomeschool.com/blog/perplexity-in-language-models) |
| 213 | [What is LLM as a Judge?](step-13-evaluation-and-observability/213-llm-as-a-judge.md) | 20 min | [link](https://outcomeschool.com/blog/llm-as-a-judge) |
| 214 | [How do you evaluate a RAG system?](step-13-evaluation-and-observability/214-rag-evaluation.md) | 16 min | [link](https://outcomeschool.com/blog/rag-evaluation) |
| 215 | [How to Evaluate AI Agents? Metrics, Methods, and Best Practices](step-13-evaluation-and-observability/215-ai-agent-evaluation.md) | 22 min | [link](https://outcomeschool.com/blog/ai-agent-evaluation) |
| 216 | [What is AI Agent Observability? Traces, Spans, and Metrics Explained](step-13-evaluation-and-observability/216-ai-agent-observability.md) | 21 min | [link](https://outcomeschool.com/blog/ai-agent-observability) |

## Step 14: AI Safety and Security

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 217 | [How do LLM Guardrails work?](step-14-ai-safety-and-security/217-how-do-llm-guardrails-work.md) | 14 min | [link](https://outcomeschool.com/blog/how-do-llm-guardrails-work) |
| 218 | [What is Prompt Injection in LLMs and How Do We Defend Against It?](step-14-ai-safety-and-security/218-prompt-injection-in-llms.md) | 34 min | [link](https://outcomeschool.com/blog/prompt-injection-in-llms) |
| 219 | [What is jailbreaking in LLMs?](step-14-ai-safety-and-security/219-jailbreaking-in-llms.md) | 18 min | [link](https://outcomeschool.com/blog/jailbreaking-in-llms) |
| 220 | [What is data poisoning in AI?](step-14-ai-safety-and-security/220-data-poisoning.md) | 16 min | [link](https://outcomeschool.com/blog/data-poisoning) |
| 221 | [How does LLM Watermarking work?](step-14-ai-safety-and-security/221-how-does-llm-watermarking-work.md) | 24 min | [link](https://outcomeschool.com/blog/how-does-llm-watermarking-work) |

## Step 15: Multimodal AI and Generative Models

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 222 | [What is Multimodal AI?](step-15-multimodal-ai-and-generative-models/222-multimodal-ai.md) | 15 min | [link](https://outcomeschool.com/blog/multimodal-ai) |
| 223 | [What is a Vision Transformer (ViT)?](step-15-multimodal-ai-and-generative-models/223-decoding-vision-transformer-vit.md) | 15 min | [link](https://outcomeschool.com/blog/decoding-vision-transformer-vit) |
| 224 | [How do Image Embeddings work?](step-15-multimodal-ai-and-generative-models/224-how-do-image-embeddings-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-do-image-embeddings-work) |
| 225 | [How does a Vision-Language Model (VLM) work?](step-15-multimodal-ai-and-generative-models/225-vision-language-model-vlm.md) | 16 min | [link](https://outcomeschool.com/blog/vision-language-model-vlm) |
| 226 | [What are Diffusion Models and How Do They Generate Images?](step-15-multimodal-ai-and-generative-models/226-diffusion-models.md) | 18 min | [link](https://outcomeschool.com/blog/diffusion-models) |
| 227 | [How does flow matching train a generative model?](step-15-multimodal-ai-and-generative-models/227-flow-matching.md) | 17 min | [link](https://outcomeschool.com/blog/flow-matching) |
| 228 | [How does text-to-video generation work?](step-15-multimodal-ai-and-generative-models/228-text-to-video-generation.md) | 17 min | [link](https://outcomeschool.com/blog/text-to-video-generation) |
| 229 | [What are Generative Adversarial Networks (GANs)?](step-15-multimodal-ai-and-generative-models/229-generative-adversarial-networks.md) | 18 min | [link](https://outcomeschool.com/blog/generative-adversarial-networks) |
| 230 | [What are Variational Autoencoders (VAEs)?](step-15-multimodal-ai-and-generative-models/230-variational-autoencoders.md) | 19 min | [link](https://outcomeschool.com/blog/variational-autoencoders) |
| 231 | [How does Super-Resolution work?](step-15-multimodal-ai-and-generative-models/231-super-resolution.md) | 12 min | [link](https://outcomeschool.com/blog/super-resolution) |

## Step 16: AI Infrastructure, Deployment, and System Design

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 232 | [How does a GPU work for Deep Learning?](step-16-ai-infrastructure-deployment-and-system-design/232-how-does-a-gpu-work-for-deep-learning.md) | 24 min | [link](https://outcomeschool.com/blog/how-does-a-gpu-work-for-deep-learning) |
| 233 | [How do CUDA Kernels work?](step-16-ai-infrastructure-deployment-and-system-design/233-how-do-cuda-kernels-work.md) | 23 min | [link](https://outcomeschool.com/blog/how-do-cuda-kernels-work) |
| 234 | [How does a Google TPU work?](step-16-ai-infrastructure-deployment-and-system-design/234-how-does-a-google-tpu-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-does-a-google-tpu-work) |
| 235 | [How does an LPU work?](step-16-ai-infrastructure-deployment-and-system-design/235-how-does-an-lpu-work.md) | 26 min | [link](https://outcomeschool.com/blog/how-does-an-lpu-work) |
| 236 | [How does distributed training work?](step-16-ai-infrastructure-deployment-and-system-design/236-distributed-training.md) | 19 min | [link](https://outcomeschool.com/blog/distributed-training) |
| 237 | [How does Mixed Precision Training work?](step-16-ai-infrastructure-deployment-and-system-design/237-mixed-precision-training.md) | 16 min | [link](https://outcomeschool.com/blog/mixed-precision-training) |
| 238 | [Cloud vs On-device Model Deployment](step-16-ai-infrastructure-deployment-and-system-design/238-cloud-vs-on-device-model-deployment.md) | 29 min | [link](https://outcomeschool.com/blog/cloud-vs-on-device-model-deployment) |
| 239 | [How does Federated Learning train without raw data?](step-16-ai-infrastructure-deployment-and-system-design/239-federated-learning.md) | 13 min | [link](https://outcomeschool.com/blog/federated-learning) |
| 240 | [How does Model Serving work?](step-16-ai-infrastructure-deployment-and-system-design/240-model-serving.md) | 17 min | [link](https://outcomeschool.com/blog/model-serving) |
| 241 | [How does a Model Registry work?](step-16-ai-infrastructure-deployment-and-system-design/241-model-registry.md) | 15 min | [link](https://outcomeschool.com/blog/model-registry) |
| 242 | [How does a feature store work?](step-16-ai-infrastructure-deployment-and-system-design/242-feature-store.md) | 15 min | [link](https://outcomeschool.com/blog/feature-store) |
| 243 | [How do data drift and concept drift differ?](step-16-ai-infrastructure-deployment-and-system-design/243-data-drift-vs-concept-drift.md) | 12 min | [link](https://outcomeschool.com/blog/data-drift-vs-concept-drift) |
| 244 | [Android TensorFlow Lite Machine Learning Example](step-16-ai-infrastructure-deployment-and-system-design/244-android-tensorflow-lite-machine-learning-example.md) | 3 min | [link](https://outcomeschool.com/blog/android-tensorflow-lite-machine-learning-example) |
| 245 | [What is LLM Routing? How to Send Each Query to the Right LLM](step-16-ai-infrastructure-deployment-and-system-design/245-llm-routing.md) | 16 min | [link](https://outcomeschool.com/blog/llm-routing) |
| 246 | [How does an LLM Gateway work?](step-16-ai-infrastructure-deployment-and-system-design/246-llm-gateway.md) | 17 min | [link](https://outcomeschool.com/blog/llm-gateway) |
| 247 | [Design a Real-Time Voice AI Agent](step-16-ai-infrastructure-deployment-and-system-design/247-design-a-real-time-voice-ai-agent.md) | 68 min | [link](https://outcomeschool.com/blog/design-a-real-time-voice-ai-agent) |
| 248 | [What is turn-taking in a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/248-what-is-turn-taking-in-a-voice-ai-agent.md) | 17 min | [link](https://outcomeschool.com/blog/what-is-turn-taking-in-a-voice-ai-agent) |
| 249 | [How does endpointing decide when the user has finished speaking?](step-16-ai-infrastructure-deployment-and-system-design/249-endpointing-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/endpointing-in-voice-agents) |
| 250 | [How do silence-based and model-based turn detection differ?](step-16-ai-infrastructure-deployment-and-system-design/250-silence-vs-model-based-turn-detection.md) | 17 min | [link](https://outcomeschool.com/blog/silence-vs-model-based-turn-detection) |
| 251 | [How does dynamic endpointing adapt to how fast a user talks?](step-16-ai-infrastructure-deployment-and-system-design/251-dynamic-endpointing.md) | 17 min | [link](https://outcomeschool.com/blog/dynamic-endpointing) |
| 252 | [How does a voice agent handle long pauses when the user is thinking?](step-16-ai-infrastructure-deployment-and-system-design/252-long-pauses-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/long-pauses-in-voice-agents) |
| 253 | [How does a voice agent know a phone number or email is not finished yet?](step-16-ai-infrastructure-deployment-and-system-design/253-unfinished-input-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/unfinished-input-in-voice-agents) |
| 254 | [Why does a voice agent cut people off mid-sentence?](step-16-ai-infrastructure-deployment-and-system-design/254-voice-agents-cutting-users-off.md) | 15 min | [link](https://outcomeschool.com/blog/voice-agents-cutting-users-off) |
| 255 | [What is barge-in in a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/255-what-is-barge-in-in-a-voice-ai-agent.md) | 17 min | [link](https://outcomeschool.com/blog/what-is-barge-in-in-a-voice-ai-agent) |
| 256 | [Cascaded vs Speech-to-Speech: How to choose the right voice agent architecture?](step-16-ai-infrastructure-deployment-and-system-design/256-cascaded-vs-speech-to-speech.md) | 16 min | [link](https://outcomeschool.com/blog/cascaded-vs-speech-to-speech) |
| 257 | [How do half-duplex and full-duplex voice agents differ?](step-16-ai-infrastructure-deployment-and-system-design/257-half-duplex-vs-full-duplex-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/half-duplex-vs-full-duplex-voice-agents) |
| 258 | [How does a voice agent tell a real interruption from a cough or background noise?](step-16-ai-infrastructure-deployment-and-system-design/258-interruption-vs-background-noise.md) | 16 min | [link](https://outcomeschool.com/blog/interruption-vs-background-noise) |
| 259 | [What are backchannels, and why should "mm-hmm" not stop the agent?](step-16-ai-infrastructure-deployment-and-system-design/259-backchannels-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/backchannels-in-voice-agents) |
| 260 | [How does a voice agent stop speaking instantly when interrupted?](step-16-ai-infrastructure-deployment-and-system-design/260-stopping-speech-on-interruption.md) | 17 min | [link](https://outcomeschool.com/blog/stopping-speech-on-interruption) |
| 261 | [Why does TTS audio buffering make interruptions slow?](step-16-ai-infrastructure-deployment-and-system-design/261-tts-audio-buffering.md) | 17 min | [link](https://outcomeschool.com/blog/tts-audio-buffering) |
| 262 | [How does a voice agent truncate its memory to only what the user actually heard?](step-16-ai-infrastructure-deployment-and-system-design/262-truncating-context-on-interruption.md) | 17 min | [link](https://outcomeschool.com/blog/truncating-context-on-interruption) |
| 263 | [How does a voice agent recover from a false interruption?](step-16-ai-infrastructure-deployment-and-system-design/263-false-interruption-recovery.md) | 15 min | [link](https://outcomeschool.com/blog/false-interruption-recovery) |
| 264 | [How does a voice agent handle the user and agent talking at the same time?](step-16-ai-infrastructure-deployment-and-system-design/264-overlapping-speech-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/overlapping-speech-in-voice-agents) |
| 265 | [How does a voice agent add its own backchannels like "okay" and "got it"?](step-16-ai-infrastructure-deployment-and-system-design/265-agent-side-backchannels.md) | 16 min | [link](https://outcomeschool.com/blog/agent-side-backchannels) |
| 266 | [How do you build a latency budget for a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/266-voice-agent-latency-budget.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-latency-budget) |
| 267 | [How does the voice-to-voice latency of a voice agent get measured?](step-16-ai-infrastructure-deployment-and-system-design/267-voice-to-voice-latency.md) | 17 min | [link](https://outcomeschool.com/blog/voice-to-voice-latency) |
| 268 | [Why does the time-to-first-audio matter more than total response time?](step-16-ai-infrastructure-deployment-and-system-design/268-time-to-first-audio.md) | 14 min | [link](https://outcomeschool.com/blog/time-to-first-audio) |
| 269 | [How does sentence chunking feed LLM output into TTS faster?](step-16-ai-infrastructure-deployment-and-system-design/269-sentence-chunking-for-tts.md) | 18 min | [link](https://outcomeschool.com/blog/sentence-chunking-for-tts) |
| 270 | [How does a TTS model start speaking before the full sentence arrives?](step-16-ai-infrastructure-deployment-and-system-design/270-streaming-tts.md) | 17 min | [link](https://outcomeschool.com/blog/streaming-tts) |
| 271 | [How does speculative LLM generation start replying before the user finishes?](step-16-ai-infrastructure-deployment-and-system-design/271-speculative-generation-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/speculative-generation-in-voice-agents) |
| 272 | [How do filler phrases hide latency in a voice agent?](step-16-ai-infrastructure-deployment-and-system-design/272-filler-phrases-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/filler-phrases-in-voice-agents) |
| 273 | [How does a voice agent hide the delay of a slow tool call?](step-16-ai-infrastructure-deployment-and-system-design/273-slow-tool-calls-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/slow-tool-calls-in-voice-agents) |
| 274 | [What are audio frames and chunk sizes in a real-time voice pipeline?](step-16-ai-infrastructure-deployment-and-system-design/274-audio-frames-and-chunk-sizes.md) | 16 min | [link](https://outcomeschool.com/blog/audio-frames-and-chunk-sizes) |
| 275 | [Why do sample rates like 8 kHz, 16 kHz, and 24 kHz matter for voice agents?](step-16-ai-infrastructure-deployment-and-system-design/275-sample-rates-for-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/sample-rates-for-voice-agents) |
| 276 | [How do WebRTC and WebSocket differ for voice AI agents?](step-16-ai-infrastructure-deployment-and-system-design/276-webrtc-vs-websocket-for-voice-ai.md) | 16 min | [link](https://outcomeschool.com/blog/webrtc-vs-websocket-for-voice-ai) |
| 277 | [How does the Opus codec compress voice for real-time calls?](step-16-ai-infrastructure-deployment-and-system-design/277-opus-codec.md) | 16 min | [link](https://outcomeschool.com/blog/opus-codec) |
| 278 | [How does a jitter buffer keep voice audio smooth over a bad network?](step-16-ai-infrastructure-deployment-and-system-design/278-jitter-buffer.md) | 16 min | [link](https://outcomeschool.com/blog/jitter-buffer) |
| 279 | [How does packet loss concealment hide missing audio?](step-16-ai-infrastructure-deployment-and-system-design/279-packet-loss-concealment.md) | 17 min | [link](https://outcomeschool.com/blog/packet-loss-concealment) |
| 280 | [How does a voice AI agent answer a phone call?](step-16-ai-infrastructure-deployment-and-system-design/280-phone-calls-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/phone-calls-in-voice-agents) |
| 281 | [How do SIP and RTP carry a phone call to a voice agent?](step-16-ai-infrastructure-deployment-and-system-design/281-sip-and-rtp.md) | 16 min | [link](https://outcomeschool.com/blog/sip-and-rtp) |
| 282 | [Why does phone audio make speech recognition worse?](step-16-ai-infrastructure-deployment-and-system-design/282-phone-audio-and-speech-recognition.md) | 17 min | [link](https://outcomeschool.com/blog/phone-audio-and-speech-recognition) |
| 283 | [How does DTMF keypad input work in a voice agent?](step-16-ai-infrastructure-deployment-and-system-design/283-dtmf-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/dtmf-in-voice-agents) |
| 284 | [How does voicemail and answering machine detection work?](step-16-ai-infrastructure-deployment-and-system-design/284-answering-machine-detection.md) | 16 min | [link](https://outcomeschool.com/blog/answering-machine-detection) |
| 285 | [How does an outbound calling voice agent work?](step-16-ai-infrastructure-deployment-and-system-design/285-outbound-calling-voice-agent.md) | 16 min | [link](https://outcomeschool.com/blog/outbound-calling-voice-agent) |
| 286 | [How does a voice agent transfer a call to a human with context?](step-16-ai-infrastructure-deployment-and-system-design/286-call-transfer-with-context.md) | 18 min | [link](https://outcomeschool.com/blog/call-transfer-with-context) |
| 287 | [How do you write a system prompt for a voice agent, not a chat bot?](step-16-ai-infrastructure-deployment-and-system-design/287-voice-agent-system-prompt.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-system-prompt) |
| 288 | [How does function calling work in a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/288-function-calling-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/function-calling-in-voice-agents) |
| 289 | [How does a voice agent handle structured inputs like dates, numbers, and addresses?](step-16-ai-infrastructure-deployment-and-system-design/289-structured-inputs-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/structured-inputs-in-voice-agents) |
| 290 | [How does a voice agent confirm and correct misheard information?](step-16-ai-infrastructure-deployment-and-system-design/290-confirm-and-correct-in-voice-agents.md) | 18 min | [link](https://outcomeschool.com/blog/confirm-and-correct-in-voice-agents) |
| 291 | [How does a voice agent manage conversation state across a long call?](step-16-ai-infrastructure-deployment-and-system-design/291-conversation-state-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/conversation-state-in-voice-agents) |
| 292 | [How do multi-agent handoffs work in a voice AI system?](step-16-ai-infrastructure-deployment-and-system-design/292-multi-agent-handoffs-in-voice-ai.md) | 17 min | [link](https://outcomeschool.com/blog/multi-agent-handoffs-in-voice-ai) |
| 293 | [How does a voice agent decide when to end the call?](step-16-ai-infrastructure-deployment-and-system-design/293-call-ending-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/call-ending-in-voice-agents) |
| 294 | [How does SSML control how a voice agent speaks?](step-16-ai-infrastructure-deployment-and-system-design/294-speech-synthesis-markup-language-ssml.md) | 18 min | [link](https://outcomeschool.com/blog/speech-synthesis-markup-language-ssml) |
| 295 | [How do pronunciation dictionaries fix how TTS says names and brands?](step-16-ai-infrastructure-deployment-and-system-design/295-pronunciation-dictionaries-for-tts.md) | 16 min | [link](https://outcomeschool.com/blog/pronunciation-dictionaries-for-tts) |
| 296 | [How does an ASR model produce partial and final transcripts?](step-16-ai-infrastructure-deployment-and-system-design/296-partial-and-final-transcripts.md) | 15 min | [link](https://outcomeschool.com/blog/partial-and-final-transcripts) |
| 297 | [How does keyword boosting help ASR recognize domain words?](step-16-ai-infrastructure-deployment-and-system-design/297-keyword-boosting-in-asr.md) | 17 min | [link](https://outcomeschool.com/blog/keyword-boosting-in-asr) |
| 298 | [How does chunked attention make a speech encoder stream?](step-16-ai-infrastructure-deployment-and-system-design/298-chunked-attention-in-speech-encoders.md) | 19 min | [link](https://outcomeschool.com/blog/chunked-attention-in-speech-encoders) |
| 299 | [How does the Token-and-Duration Transducer (TDT) speed up speech recognition?](step-16-ai-infrastructure-deployment-and-system-design/299-token-and-duration-transducer-tdt.md) | 16 min | [link](https://outcomeschool.com/blog/token-and-duration-transducer-tdt) |
| 300 | [What is a Spoken Language Model?](step-16-ai-infrastructure-deployment-and-system-design/300-spoken-language-model.md) | 15 min | [link](https://outcomeschool.com/blog/spoken-language-model) |
| 301 | [How does an LLM learn to understand speech with an audio encoder and adapter?](step-16-ai-infrastructure-deployment-and-system-design/301-audio-encoder-and-adapter.md) | 16 min | [link](https://outcomeschool.com/blog/audio-encoder-and-adapter) |
| 302 | [Why do speech LLMs lose reasoning ability compared to text LLMs?](step-16-ai-infrastructure-deployment-and-system-design/302-speech-llm-reasoning-gap.md) | 16 min | [link](https://outcomeschool.com/blog/speech-llm-reasoning-gap) |
| 303 | [How does a voice agent handle accents and noisy environments?](step-16-ai-infrastructure-deployment-and-system-design/303-accents-and-noise-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/accents-and-noise-in-voice-agents) |
| 304 | [How does a voice agent detect and switch the user's language mid-call?](step-16-ai-infrastructure-deployment-and-system-design/304-language-switching-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/language-switching-in-voice-agents) |
| 305 | [How does a voice agent match its tone and emotion to the user?](step-16-ai-infrastructure-deployment-and-system-design/305-emotion-matching-in-voice-agents.md) | 18 min | [link](https://outcomeschool.com/blog/emotion-matching-in-voice-agents) |
| 306 | [How do you evaluate a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/306-voice-agent-evaluation.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-evaluation) |
| 307 | [How do simulated callers test a voice agent automatically?](step-16-ai-infrastructure-deployment-and-system-design/307-simulated-caller-testing.md) | 17 min | [link](https://outcomeschool.com/blog/simulated-caller-testing) |
| 308 | [What metrics matter for a production voice agent?](step-16-ai-infrastructure-deployment-and-system-design/308-voice-agent-metrics.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-metrics) |
| 309 | [How do you debug a bad voice agent call with traces and recordings?](step-16-ai-infrastructure-deployment-and-system-design/309-debugging-voice-agent-calls.md) | 17 min | [link](https://outcomeschool.com/blog/debugging-voice-agent-calls) |
| 310 | [How do guardrails keep a voice agent safe on live calls?](step-16-ai-infrastructure-deployment-and-system-design/310-voice-agent-guardrails.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-guardrails) |
| 311 | [How do you scale a voice AI agent to thousands of concurrent calls?](step-16-ai-infrastructure-deployment-and-system-design/311-scaling-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/scaling-voice-agents) |
| 312 | [What drives the cost per minute of a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/312-voice-agent-cost-per-minute.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-cost-per-minute) |

## Step 16: Supporting reads for AI System Design

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 313 | [What is System Design?](step-16b-supporting-reads/313-system-design.md) | 6 min | [link](https://outcomeschool.com/blog/system-design) |
| 314 | [HTTP Request vs HTTP Long-Polling vs WebSocket vs Server-Sent Events](step-16b-supporting-reads/314-http-request-long-polling-websocket-sse.md) | 9 min | [link](https://outcomeschool.com/blog/http-request-long-polling-websocket-sse) |
| 315 | [How do Voice and Video Call work?](step-16b-supporting-reads/315-voice-and-video-call.md) | 5 min | [link](https://outcomeschool.com/blog/voice-and-video-call) |

## Step 17: Frontier Ideas in AI

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 316 | [What is Joint Embedding Predictive Architecture (JEPA)?](step-17-frontier-ideas-in-ai/316-joint-embedding-predictive-architecture-jepa.md) | 28 min | [link](https://outcomeschool.com/blog/joint-embedding-predictive-architecture-jepa) |
| 317 | [How do World Models work?](step-17-frontier-ideas-in-ai/317-how-do-world-models-work.md) | 22 min | [link](https://outcomeschool.com/blog/how-do-world-models-work) |
| 318 | [What is Recursive Self-Improvement (RSI)?](step-17-frontier-ideas-in-ai/318-what-is-recursive-self-improvement-rsi.md) | 23 min | [link](https://outcomeschool.com/blog/what-is-recursive-self-improvement-rsi) |
