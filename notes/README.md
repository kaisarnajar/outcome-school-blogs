# AI Engineer Roadmap — Study Notes

Notes (with diagrams) for all **304** blogs in the [AI Engineer Roadmap](https://github.com/amitshekhariitbhu/ai-engineer-roadmap) by Amit Shekhar (Outcome School). Read them on the site: https://kaisarnajar.github.io/outcome-school-blogs/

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
| 22 | [How does Data Augmentation work?](step-01-machine-learning-foundations/022-data-augmentation.md) | 14 min | [link](https://outcomeschool.com/blog/data-augmentation) |
| 23 | [What is Reinforcement Learning?](step-01-machine-learning-foundations/023-reinforcement-learning.md) | 15 min | [link](https://outcomeschool.com/blog/reinforcement-learning) |
| 24 | [What is a Markov Decision Process (MDP)?](step-01-machine-learning-foundations/024-markov-decision-process-mdp.md) | 17 min | [link](https://outcomeschool.com/blog/markov-decision-process-mdp) |
| 25 | [What is Exploration vs Exploitation in Reinforcement Learning?](step-01-machine-learning-foundations/025-exploration-vs-exploitation.md) | 18 min | [link](https://outcomeschool.com/blog/exploration-vs-exploitation) |
| 26 | [What is a Value Function? Q-Learning Explained Step by Step](step-01-machine-learning-foundations/026-value-function-and-q-learning.md) | 17 min | [link](https://outcomeschool.com/blog/value-function-and-q-learning) |
| 27 | [What is Policy Gradient? The REINFORCE Algorithm Explained](step-01-machine-learning-foundations/027-policy-gradient-reinforce.md) | 18 min | [link](https://outcomeschool.com/blog/policy-gradient-reinforce) |
| 28 | [What is Actor-Critic in Reinforcement Learning? The Advantage Function Explained](step-01-machine-learning-foundations/028-actor-critic.md) | 17 min | [link](https://outcomeschool.com/blog/actor-critic) |
| 29 | [How does Self-Supervised Learning work?](step-01-machine-learning-foundations/029-self-supervised-learning.md) | 12 min | [link](https://outcomeschool.com/blog/self-supervised-learning) |
| 30 | [How does Semi-Supervised Learning work?](step-01-machine-learning-foundations/030-semi-supervised-learning.md) | 7 min | [link](https://outcomeschool.com/blog/semi-supervised-learning) |
| 31 | [How does Active Learning pick which data to label?](step-01-machine-learning-foundations/031-active-learning.md) | 15 min | [link](https://outcomeschool.com/blog/active-learning) |
| 32 | [What is Contrastive Learning?](step-01-machine-learning-foundations/032-contrastive-learning.md) | 15 min | [link](https://outcomeschool.com/blog/contrastive-learning) |
| 33 | [How does a Recommendation System work?](step-01-machine-learning-foundations/033-recommendation-system.md) | 21 min | [link](https://outcomeschool.com/blog/recommendation-system) |
| 34 | [What is Explainable AI?](step-01-machine-learning-foundations/034-explainable-ai-xai.md) | 7 min | [link](https://outcomeschool.com/blog/explainable-ai-xai) |

## Step 2: Deep Learning and Neural Networks

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 35 | [What is a Neural Network and How Does It Work?](step-02-deep-learning-and-neural-networks/035-neural-network.md) | 17 min | [link](https://outcomeschool.com/blog/neural-network) |
| 36 | [What is Bias in Artificial Neural Network?](step-02-deep-learning-and-neural-networks/036-bias-in-artificial-neural-network.md) | 3 min | [link](https://outcomeschool.com/blog/bias-in-artificial-neural-network) |
| 37 | [What is a Multilayer Perceptron (MLP) and How Does It Work?](step-02-deep-learning-and-neural-networks/037-multilayer-perceptron-mlp.md) | 17 min | [link](https://outcomeschool.com/blog/multilayer-perceptron-mlp) |
| 38 | [What are Activation Functions in Neural Networks? Sigmoid, Tanh, ReLU, and Softmax Explained](step-02-deep-learning-and-neural-networks/038-activation-functions.md) | 17 min | [link](https://outcomeschool.com/blog/activation-functions) |
| 39 | [What is the Softmax Function and How Does It Work?](step-02-deep-learning-and-neural-networks/039-softmax-function.md) | 15 min | [link](https://outcomeschool.com/blog/softmax-function) |
| 40 | [What are Logits in Machine Learning?](step-02-deep-learning-and-neural-networks/040-logits-in-machine-learning.md) | 15 min | [link](https://outcomeschool.com/blog/logits-in-machine-learning) |
| 41 | [How Does Matrix Multiplication Work in Neural Networks?](step-02-deep-learning-and-neural-networks/041-matrix-multiplication-in-neural-networks.md) | 19 min | [link](https://outcomeschool.com/blog/matrix-multiplication-in-neural-networks) |
| 42 | [How Does Gradient Descent Work?](step-02-deep-learning-and-neural-networks/042-math-behind-gradient-descent.md) | 15 min | [link](https://outcomeschool.com/blog/math-behind-gradient-descent) |
| 43 | [What are Epoch, Batch, Batch Size, and Iteration in Machine Learning?](step-02-deep-learning-and-neural-networks/043-epoch-batch-and-iteration.md) | 16 min | [link](https://outcomeschool.com/blog/epoch-batch-and-iteration) |
| 44 | [How Does Backpropagation Work? The Math Explained Step by Step](step-02-deep-learning-and-neural-networks/044-math-behind-backpropagation.md) | 16 min | [link](https://outcomeschool.com/blog/math-behind-backpropagation) |
| 45 | [What are Optimizers in Deep Learning? SGD, Momentum, RMSProp, and Adam Explained](step-02-deep-learning-and-neural-networks/045-optimizers-in-deep-learning.md) | 16 min | [link](https://outcomeschool.com/blog/optimizers-in-deep-learning) |
| 46 | [How do learning rate schedules and warmup work?](step-02-deep-learning-and-neural-networks/046-learning-rate-schedules-and-warmup.md) | 16 min | [link](https://outcomeschool.com/blog/learning-rate-schedules-and-warmup) |
| 47 | [Why do vanishing and exploding gradients happen?](step-02-deep-learning-and-neural-networks/047-vanishing-and-exploding-gradients.md) | 18 min | [link](https://outcomeschool.com/blog/vanishing-and-exploding-gradients) |
| 48 | [Why Do We Initialize Weights Randomly in Neural Networks?](step-02-deep-learning-and-neural-networks/048-random-weight-initialization.md) | 20 min | [link](https://outcomeschool.com/blog/random-weight-initialization) |
| 49 | [What is Entropy in Information Theory?](step-02-deep-learning-and-neural-networks/049-entropy-in-information-theory.md) | 8 min | [link](https://outcomeschool.com/blog/entropy-in-information-theory) |
| 50 | [What is Cross-Entropy Loss?](step-02-deep-learning-and-neural-networks/050-math-behind-cross-entropy-loss.md) | 17 min | [link](https://outcomeschool.com/blog/math-behind-cross-entropy-loss) |
| 51 | [What is KL Divergence? The Math Explained Step by Step](step-02-deep-learning-and-neural-networks/051-kl-divergence.md) | 16 min | [link](https://outcomeschool.com/blog/kl-divergence) |
| 52 | [What is Dropout in Neural Networks?](step-02-deep-learning-and-neural-networks/052-dropout-in-neural-networks.md) | 14 min | [link](https://outcomeschool.com/blog/dropout-in-neural-networks) |
| 53 | [How does early stopping work?](step-02-deep-learning-and-neural-networks/053-early-stopping.md) | 12 min | [link](https://outcomeschool.com/blog/early-stopping) |
| 54 | [Batch Normalization vs Layer Normalization](step-02-deep-learning-and-neural-networks/054-batch-normalization-vs-layer-normalization.md) | 9 min | [link](https://outcomeschool.com/blog/batch-normalization-vs-layer-normalization) |
| 55 | [What is RMSNorm? Root Mean Square Layer Normalization Explained](step-02-deep-learning-and-neural-networks/055-rmsnorm-root-mean-square-layer-normalization.md) | 13 min | [link](https://outcomeschool.com/blog/rmsnorm-root-mean-square-layer-normalization) |
| 56 | [Convolutional Neural Networks](step-02-deep-learning-and-neural-networks/056-convolutional-neural-network-cnn.md) | 19 min | [link](https://outcomeschool.com/blog/convolutional-neural-network-cnn) |
| 57 | [How does Object Detection work?](step-02-deep-learning-and-neural-networks/057-object-detection.md) | 17 min | [link](https://outcomeschool.com/blog/object-detection) |
| 58 | [How does Semantic Segmentation work?](step-02-deep-learning-and-neural-networks/058-semantic-segmentation.md) | 14 min | [link](https://outcomeschool.com/blog/semantic-segmentation) |
| 59 | [How does a face recognition system work?](step-02-deep-learning-and-neural-networks/059-face-recognition.md) | 17 min | [link](https://outcomeschool.com/blog/face-recognition) |
| 60 | [What is a Recurrent Neural Network (RNN)?](step-02-deep-learning-and-neural-networks/060-recurrent-neural-network.md) | 4 min | [link](https://outcomeschool.com/blog/recurrent-neural-network) |
| 61 | [How do LSTM and GRU work?](step-02-deep-learning-and-neural-networks/061-lstm-and-gru.md) | 19 min | [link](https://outcomeschool.com/blog/lstm-and-gru) |
| 62 | [How does OCR with Deep Learning work?](step-02-deep-learning-and-neural-networks/062-optical-character-recognition-ocr.md) | 15 min | [link](https://outcomeschool.com/blog/optical-character-recognition-ocr) |
| 63 | [How does PyTorch work?](step-02-deep-learning-and-neural-networks/063-how-does-pytorch-work.md) | 18 min | [link](https://outcomeschool.com/blog/how-does-pytorch-work) |
| 64 | [How does TensorFlow work?](step-02-deep-learning-and-neural-networks/064-how-does-the-machine-learning-library-tensorflow-work.md) | 9 min | [link](https://outcomeschool.com/blog/how-does-the-machine-learning-library-tensorflow-work) |

## Step 3: Generative AI and the Transformer Architecture

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 65 | [What is Generative AI?](step-03-generative-ai-and-the-transformer-architecture/065-what-is-generative-ai.md) | 14 min | [link](https://outcomeschool.com/blog/what-is-generative-ai) |
| 66 | [How does an LLM work?](step-03-generative-ai-and-the-transformer-architecture/066-large-language-model-llm.md) | 18 min | [link](https://outcomeschool.com/blog/large-language-model-llm) |
| 67 | [Inside ChatGPT: What Happens After You Hit Enter](step-03-generative-ai-and-the-transformer-architecture/067-inside-chatgpt-what-happens-after.md) | 3 min | [link](https://outcomeschool.substack.com/p/inside-chatgpt-what-happens-after) |
| 68 | [What are Autoregressive Models?](step-03-generative-ai-and-the-transformer-architecture/068-autoregressive-models.md) | 20 min | [link](https://outcomeschool.com/blog/autoregressive-models) |
| 69 | [Tokenization in LLMs](step-03-generative-ai-and-the-transformer-architecture/069-tokenization-in-llms.md) | 18 min | [link](https://outcomeschool.com/blog/tokenization-in-llms) |
| 70 | [What is Byte Pair Encoding (BPE) in LLMs?](step-03-generative-ai-and-the-transformer-architecture/070-bpe-in-llms.md) | 12 min | [link](https://outcomeschool.com/blog/bpe-in-llms) |
| 71 | [What are Embeddings?](step-03-generative-ai-and-the-transformer-architecture/071-what-are-embeddings.md) | 19 min | [link](https://outcomeschool.com/blog/what-are-embeddings) |
| 72 | [How does Word2Vec work?](step-03-generative-ai-and-the-transformer-architecture/072-word2vec.md) | 19 min | [link](https://outcomeschool.com/blog/word2vec) |
| 73 | [How do RNNs and Transformers differ?](step-03-generative-ai-and-the-transformer-architecture/073-how-do-rnns-and-transformers-differ.md) | 8 min | [link](https://outcomeschool.com/blog/how-do-rnns-and-transformers-differ) |
| 74 | [How Does the Transformer Architecture Work?](step-03-generative-ai-and-the-transformer-architecture/074-decoding-transformer-architecture.md) | 20 min | [link](https://outcomeschool.com/blog/decoding-transformer-architecture) |
| 75 | [Encoder vs Decoder in Transformers](step-03-generative-ai-and-the-transformer-architecture/075-encoder-vs-decoder-in-transformers.md) | 11 min | [link](https://outcomeschool.com/blog/encoder-vs-decoder-in-transformers) |
| 76 | [What is Self Attention in Transformers?](step-03-generative-ai-and-the-transformer-architecture/076-self-attention-in-transformers.md) | 14 min | [link](https://outcomeschool.com/blog/self-attention-in-transformers) |
| 77 | [How Does Attention Work? The Math Behind Q, K, and V](step-03-generative-ai-and-the-transformer-architecture/077-math-behind-attention-qkv.md) | 14 min | [link](https://outcomeschool.com/blog/math-behind-attention-qkv) |
| 78 | [Why Do We Scale Attention by √dₖ?](step-03-generative-ai-and-the-transformer-architecture/078-scaling-dot-product-attention.md) | 17 min | [link](https://outcomeschool.com/blog/scaling-dot-product-attention) |
| 79 | [What is Causal Masking in Attention?](step-03-generative-ai-and-the-transformer-architecture/079-causal-masking-in-attention.md) | 10 min | [link](https://outcomeschool.com/blog/causal-masking-in-attention) |
| 80 | [What is Multi-Head Attention in Transformers?](step-03-generative-ai-and-the-transformer-architecture/080-multi-head-attention-in-transformers.md) | 15 min | [link](https://outcomeschool.com/blog/multi-head-attention-in-transformers) |
| 81 | [What is Cross Attention in Transformers?](step-03-generative-ai-and-the-transformer-architecture/081-cross-attention-in-transformers.md) | 16 min | [link](https://outcomeschool.com/blog/cross-attention-in-transformers) |
| 82 | [Positional Embeddings in LLMs](step-03-generative-ai-and-the-transformer-architecture/082-positional-embeddings-in-llms.md) | 1 min | [link](https://outcomeschool.substack.com/p/positional-embeddings-in-llms) |
| 83 | [What is RoPE (Rotary Position Embedding)? The Math Behind It](step-03-generative-ai-and-the-transformer-architecture/083-math-behind-rope-rotary-position-embedding.md) | 16 min | [link](https://outcomeschool.com/blog/math-behind-rope-rotary-position-embedding) |
| 84 | [What is the Feed-Forward Network in LLMs?](step-03-generative-ai-and-the-transformer-architecture/084-feed-forward-networks-in-llms.md) | 21 min | [link](https://outcomeschool.com/blog/feed-forward-networks-in-llms) |
| 85 | [How does SwiGLU work?](step-03-generative-ai-and-the-transformer-architecture/085-swiglu.md) | 16 min | [link](https://outcomeschool.com/blog/swiglu) |

## Step 4: How LLMs Generate Text

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 86 | [How does Temperature control LLM output?](step-04-how-llms-generate-text/086-how-does-temperature-control-llm-output.md) | 17 min | [link](https://outcomeschool.com/blog/how-does-temperature-control-llm-output) |
| 87 | [How do Top-k and Top-p Sampling work?](step-04-how-llms-generate-text/087-how-do-top-k-and-top-p-sampling-work.md) | 19 min | [link](https://outcomeschool.com/blog/how-do-top-k-and-top-p-sampling-work) |
| 88 | [How do Greedy Decoding and Beam Search differ?](step-04-how-llms-generate-text/088-greedy-decoding-vs-beam-search.md) | 19 min | [link](https://outcomeschool.com/blog/greedy-decoding-vs-beam-search) |
| 89 | [What are Log Probabilities (Logprobs) in LLMs?](step-04-how-llms-generate-text/089-logprobs-in-llms.md) | 15 min | [link](https://outcomeschool.com/blog/logprobs-in-llms) |
| 90 | [Stop Tokens in LLMs](step-04-how-llms-generate-text/090-stop-tokens-in-llms.md) | 19 min | [link](https://outcomeschool.com/blog/stop-tokens-in-llms) |
| 91 | [How does Constrained Decoding work?](step-04-how-llms-generate-text/091-constrained-decoding.md) | 19 min | [link](https://outcomeschool.com/blog/constrained-decoding) |
| 92 | [How does Token Streaming work?](step-04-how-llms-generate-text/092-how-does-token-streaming-work.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-token-streaming-work) |
| 93 | [How does the Context Window work?](step-04-how-llms-generate-text/093-context-window.md) | 12 min | [link](https://outcomeschool.com/blog/context-window) |
| 94 | [What is the Lost in the Middle Problem in LLMs?](step-04-how-llms-generate-text/094-lost-in-the-middle-problem-in-llms.md) | 23 min | [link](https://outcomeschool.com/blog/lost-in-the-middle-problem-in-llms) |
| 95 | [Why Do LLMs Hallucinate? The Token-Level Explanation](step-04-how-llms-generate-text/095-why-do-llms-hallucinate-the-token-level-explanation.md) | 20 min | [link](https://outcomeschool.com/blog/why-do-llms-hallucinate-the-token-level-explanation) |

## Step 5: Modern LLM Architecture

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 96 | [What is Mixture of Experts (MoE)?](step-05-modern-llm-architecture/096-mixture-of-experts.md) | 16 min | [link](https://outcomeschool.com/blog/mixture-of-experts) |
| 97 | [What is Grouped Query Attention (GQA)?](step-05-modern-llm-architecture/097-grouped-query-attention.md) | 19 min | [link](https://outcomeschool.com/blog/grouped-query-attention) |
| 98 | [How does Sliding Window Attention work?](step-05-modern-llm-architecture/098-how-does-sliding-window-attention-work.md) | 14 min | [link](https://outcomeschool.com/blog/how-does-sliding-window-attention-work) |
| 99 | [How do Attention Sinks work?](step-05-modern-llm-architecture/099-how-do-attention-sinks-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-do-attention-sinks-work) |
| 100 | [What is Flash Attention and Why Is It So Fast?](step-05-modern-llm-architecture/100-decoding-flash-attention.md) | 25 min | [link](https://outcomeschool.com/blog/decoding-flash-attention) |
| 101 | [What is DeepSeek-V4 and How Does It Work? Architecture Explained](step-05-modern-llm-architecture/101-decoding-deepseek-v4.md) | 21 min | [link](https://outcomeschool.com/blog/decoding-deepseek-v4) |

## Step 6: Types of Language Models

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 102 | [What are Small Language Models (SLMs)?](step-06-types-of-language-models/102-small-language-models-slms.md) | 20 min | [link](https://outcomeschool.com/blog/small-language-models-slms) |
| 103 | [What are Large Reasoning Models (LRMs)?](step-06-types-of-language-models/103-large-reasoning-models.md) | 21 min | [link](https://outcomeschool.com/blog/large-reasoning-models) |
| 104 | [What are Recursive Language Models (RLMs)?](step-06-types-of-language-models/104-recursive-language-models.md) | 13 min | [link](https://outcomeschool.com/blog/recursive-language-models) |
| 105 | [How do Diffusion Language Models (DLMs) work?](step-06-types-of-language-models/105-how-do-diffusion-language-models-dlms-work.md) | 19 min | [link](https://outcomeschool.com/blog/how-do-diffusion-language-models-dlms-work) |
| 106 | [Jev and System One Models Explained](step-06-types-of-language-models/106-jev-and-system-one-models-explained.md) | 20 min | [link](https://outcomeschool.com/blog/jev-and-system-one-models-explained) |

## Step 7: Training, Fine-Tuning, and Alignment

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 107 | [How does Pretraining work?](step-07-training-fine-tuning-and-alignment/107-llm-pretraining.md) | 16 min | [link](https://outcomeschool.com/blog/llm-pretraining) |
| 108 | [What are the Chinchilla scaling laws?](step-07-training-fine-tuning-and-alignment/108-chinchilla-scaling-laws.md) | 16 min | [link](https://outcomeschool.com/blog/chinchilla-scaling-laws) |
| 109 | [How does Fine-Tuning work?](step-07-training-fine-tuning-and-alignment/109-how-does-fine-tuning-work.md) | 15 min | [link](https://outcomeschool.com/blog/how-does-fine-tuning-work) |
| 110 | [How does Instruction Tuning work?](step-07-training-fine-tuning-and-alignment/110-instruction-tuning.md) | 17 min | [link](https://outcomeschool.com/blog/instruction-tuning) |
| 111 | [What is LoRA (Low-Rank Adaptation)?](step-07-training-fine-tuning-and-alignment/111-lora-low-rank-adaptation-of-llms.md) | 14 min | [link](https://outcomeschool.com/blog/lora-low-rank-adaptation-of-llms) |
| 112 | [How does QLoRA fine-tune on one GPU?](step-07-training-fine-tuning-and-alignment/112-quantized-low-rank-adaptation-qlora.md) | 20 min | [link](https://outcomeschool.com/blog/quantized-low-rank-adaptation-qlora) |
| 113 | [How does Prefix Tuning work?](step-07-training-fine-tuning-and-alignment/113-how-does-prefix-tuning-work.md) | 25 min | [link](https://outcomeschool.com/blog/how-does-prefix-tuning-work) |
| 114 | [How does Knowledge Distillation work?](step-07-training-fine-tuning-and-alignment/114-how-does-knowledge-distillation-work.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-knowledge-distillation-work) |
| 115 | [What is Continual Learning in LLMs? Solving Catastrophic Forgetting](step-07-training-fine-tuning-and-alignment/115-continual-learning-in-llms.md) | 14 min | [link](https://outcomeschool.com/blog/continual-learning-in-llms) |
| 116 | [What is Deep RL from Human Preferences? The Paper That Started RLHF](step-07-training-fine-tuning-and-alignment/116-decoding-deep-rl-from-human-preferences.md) | 16 min | [link](https://outcomeschool.com/blog/decoding-deep-rl-from-human-preferences) |
| 117 | [What is InstructGPT? How GPT-3 Learned to Follow Instructions](step-07-training-fine-tuning-and-alignment/117-decoding-instructgpt.md) | 17 min | [link](https://outcomeschool.com/blog/decoding-instructgpt) |
| 118 | [What is RLHF? Reinforcement Learning from Human Feedback Explained](step-07-training-fine-tuning-and-alignment/118-reinforcement-learning-from-human-feedback-rlhf.md) | 21 min | [link](https://outcomeschool.com/blog/reinforcement-learning-from-human-feedback-rlhf) |
| 119 | [What is a Reward Model and How Is It Trained?](step-07-training-fine-tuning-and-alignment/119-reward-model.md) | 17 min | [link](https://outcomeschool.com/blog/reward-model) |
| 120 | [What is Reward Hacking in Reinforcement Learning and How Do We Prevent It?](step-07-training-fine-tuning-and-alignment/120-reward-hacking.md) | 16 min | [link](https://outcomeschool.com/blog/reward-hacking) |
| 121 | [What is RLAIF? Reinforcement Learning from AI Feedback Explained](step-07-training-fine-tuning-and-alignment/121-reinforcement-learning-from-ai-feedback-rlaif.md) | 15 min | [link](https://outcomeschool.com/blog/reinforcement-learning-from-ai-feedback-rlaif) |
| 122 | [What is Proximal Policy Optimization (PPO)?](step-07-training-fine-tuning-and-alignment/122-proximal-policy-optimization-ppo.md) | 13 min | [link](https://outcomeschool.com/blog/proximal-policy-optimization-ppo) |
| 123 | [What is Direct Preference Optimization (DPO)?](step-07-training-fine-tuning-and-alignment/123-direct-preference-optimization-dpo.md) | 15 min | [link](https://outcomeschool.com/blog/direct-preference-optimization-dpo) |
| 124 | [What is Group Relative Policy Optimization (GRPO)?](step-07-training-fine-tuning-and-alignment/124-group-relative-policy-optimization-grpo.md) | 17 min | [link](https://outcomeschool.com/blog/group-relative-policy-optimization-grpo) |
| 125 | [What is Reinforcement Learning with Verifiable Rewards (RLVR)?](step-07-training-fine-tuning-and-alignment/125-reinforcement-learning-with-verifiable-rewards-rlvr.md) | 15 min | [link](https://outcomeschool.com/blog/reinforcement-learning-with-verifiable-rewards-rlvr) |

## Step 8: Prompt Engineering and Context Engineering

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 126 | [How does Prompt Engineering work?](step-08-prompt-engineering-and-context-engineering/126-prompt-engineering.md) | 13 min | [link](https://outcomeschool.com/blog/prompt-engineering) |
| 127 | [How does the System Prompt work?](step-08-prompt-engineering-and-context-engineering/127-system-prompt.md) | 15 min | [link](https://outcomeschool.com/blog/system-prompt) |
| 128 | [How does In-Context Learning work?](step-08-prompt-engineering-and-context-engineering/128-in-context-learning.md) | 12 min | [link](https://outcomeschool.com/blog/in-context-learning) |
| 129 | [How does Chain-of-Thought (CoT) Prompting work?](step-08-prompt-engineering-and-context-engineering/129-how-does-chain-of-thought-prompting-work.md) | 14 min | [link](https://outcomeschool.com/blog/how-does-chain-of-thought-prompting-work) |
| 130 | [How does Self-Consistency Prompting work?](step-08-prompt-engineering-and-context-engineering/130-self-consistency-prompting.md) | 14 min | [link](https://outcomeschool.com/blog/self-consistency-prompting) |
| 131 | [How does Tree of Thoughts work?](step-08-prompt-engineering-and-context-engineering/131-how-does-tree-of-thoughts-work.md) | 17 min | [link](https://outcomeschool.com/blog/how-does-tree-of-thoughts-work) |
| 132 | [How does Prompt Chaining work?](step-08-prompt-engineering-and-context-engineering/132-how-does-prompt-chaining-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-does-prompt-chaining-work) |
| 133 | [How does Prompt Caching work?](step-08-prompt-engineering-and-context-engineering/133-how-does-prompt-caching-work.md) | 19 min | [link](https://outcomeschool.com/blog/how-does-prompt-caching-work) |
| 134 | [What is Context Engineering?](step-08-prompt-engineering-and-context-engineering/134-context-engineering.md) | 21 min | [link](https://outcomeschool.com/blog/context-engineering) |
| 135 | [How does Context Compaction work?](step-08-prompt-engineering-and-context-engineering/135-how-does-context-compaction-work.md) | 17 min | [link](https://outcomeschool.com/blog/how-does-context-compaction-work) |

## Step 9: Vector Search and Retrieval-Augmented Generation (RAG)

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 136 | [How does an embedding model work?](step-09-vector-search-and-retrieval-augmented-generation-rag/136-embedding-model.md) | 17 min | [link](https://outcomeschool.com/blog/embedding-model) |
| 137 | [How does Cosine Similarity work?](step-09-vector-search-and-retrieval-augmented-generation-rag/137-cosine-similarity.md) | 14 min | [link](https://outcomeschool.com/blog/cosine-similarity) |
| 138 | [How does a Vector Database work?](step-09-vector-search-and-retrieval-augmented-generation-rag/138-how-does-a-vector-database-work.md) | 31 min | [link](https://outcomeschool.com/blog/how-does-a-vector-database-work) |
| 139 | [How does Approximate Nearest Neighbor (ANN) Search work?](step-09-vector-search-and-retrieval-augmented-generation-rag/139-how-does-approximate-nearest-neighbor-ann-search-work.md) | 22 min | [link](https://outcomeschool.com/blog/how-does-approximate-nearest-neighbor-ann-search-work) |
| 140 | [How does HNSW work?](step-09-vector-search-and-retrieval-augmented-generation-rag/140-hierarchical-navigable-small-world-hnsw.md) | 16 min | [link](https://outcomeschool.com/blog/hierarchical-navigable-small-world-hnsw) |
| 141 | [How does Semantic Search work?](step-09-vector-search-and-retrieval-augmented-generation-rag/141-how-does-semantic-search-work.md) | 21 min | [link](https://outcomeschool.com/blog/how-does-semantic-search-work) |
| 142 | [How does an Inverted Index work?](step-09-vector-search-and-retrieval-augmented-generation-rag/142-inverted-index.md) | 17 min | [link](https://outcomeschool.com/blog/inverted-index) |
| 143 | [How does BM25 work?](step-09-vector-search-and-retrieval-augmented-generation-rag/143-bm25.md) | 16 min | [link](https://outcomeschool.com/blog/bm25) |
| 144 | [How do sparse and dense embeddings differ?](step-09-vector-search-and-retrieval-augmented-generation-rag/144-sparse-vs-dense-embeddings.md) | 21 min | [link](https://outcomeschool.com/blog/sparse-vs-dense-embeddings) |
| 145 | [How does Hybrid Search work?](step-09-vector-search-and-retrieval-augmented-generation-rag/145-how-does-hybrid-search-work.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-hybrid-search-work) |
| 146 | [How does a Reranker work?](step-09-vector-search-and-retrieval-augmented-generation-rag/146-how-does-a-reranker-work.md) | 23 min | [link](https://outcomeschool.com/blog/how-does-a-reranker-work) |
| 147 | [What is ColBERT? Late Interaction Retrieval Explained](step-09-vector-search-and-retrieval-augmented-generation-rag/147-decoding-colbert.md) | 19 min | [link](https://outcomeschool.com/blog/decoding-colbert) |
| 148 | [How does RAG work?](step-09-vector-search-and-retrieval-augmented-generation-rag/148-retrieval-augmented-generation-rag.md) | 14 min | [link](https://outcomeschool.com/blog/retrieval-augmented-generation-rag) |
| 149 | [How to Chunk Documents for RAG? Chunking Strategies Explained](step-09-vector-search-and-retrieval-augmented-generation-rag/149-chunking-strategies-for-rag.md) | 31 min | [link](https://outcomeschool.com/blog/chunking-strategies-for-rag) |
| 150 | [How does Contextual Retrieval work?](step-09-vector-search-and-retrieval-augmented-generation-rag/150-how-does-contextual-retrieval-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-does-contextual-retrieval-work) |
| 151 | [How does HyDE work in RAG?](step-09-vector-search-and-retrieval-augmented-generation-rag/151-how-does-hyde-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-does-hyde-work) |
| 152 | [How do Query Rewriting and Multi-Query Retrieval work?](step-09-vector-search-and-retrieval-augmented-generation-rag/152-how-do-query-rewriting-and-multi-query-retrieval-work.md) | 15 min | [link](https://outcomeschool.com/blog/how-do-query-rewriting-and-multi-query-retrieval-work) |
| 153 | [How does an Embedding Cache work?](step-09-vector-search-and-retrieval-augmented-generation-rag/153-how-does-an-embedding-cache-work.md) | 21 min | [link](https://outcomeschool.com/blog/how-does-an-embedding-cache-work) |
| 154 | [How does Semantic Caching work?](step-09-vector-search-and-retrieval-augmented-generation-rag/154-how-does-semantic-caching-work.md) | 15 min | [link](https://outcomeschool.com/blog/how-does-semantic-caching-work) |
| 155 | [What is Agentic RAG?](step-09-vector-search-and-retrieval-augmented-generation-rag/155-agentic-rag.md) | 15 min | [link](https://outcomeschool.com/blog/agentic-rag) |
| 156 | [What is GraphRAG? How Knowledge Graphs Improve RAG](step-09-vector-search-and-retrieval-augmented-generation-rag/156-graphrag.md) | 14 min | [link](https://outcomeschool.com/blog/graphrag) |
| 157 | [What is Vectorless RAG? RAG Without Embeddings or a Vector Database](step-09-vector-search-and-retrieval-augmented-generation-rag/157-vectorless-rag.md) | 21 min | [link](https://outcomeschool.com/blog/vectorless-rag) |

## Step 10: AI Agents and Agentic Systems

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 158 | [What is an AI Agent? How It Works](step-10-ai-agents-and-agentic-systems/158-ai-agent.md) | 22 min | [link](https://outcomeschool.com/blog/ai-agent) |
| 159 | [How does Function Calling work in LLMs?](step-10-ai-agents-and-agentic-systems/159-how-does-function-calling-work-in-llms.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-function-calling-work-in-llms) |
| 160 | [What is an AI Agent Loop?](step-10-ai-agents-and-agentic-systems/160-ai-agent-loop.md) | 20 min | [link](https://outcomeschool.com/blog/ai-agent-loop) |
| 161 | [What is a ReAct Agent?](step-10-ai-agents-and-agentic-systems/161-react-agent.md) | 19 min | [link](https://outcomeschool.com/blog/react-agent) |
| 162 | [What is a Plan-and-Execute Agent?](step-10-ai-agents-and-agentic-systems/162-plan-and-execute-agent.md) | 15 min | [link](https://outcomeschool.com/blog/plan-and-execute-agent) |
| 163 | [What is a Reflection Agent?](step-10-ai-agents-and-agentic-systems/163-reflection-agent.md) | 17 min | [link](https://outcomeschool.com/blog/reflection-agent) |
| 164 | [How does AI Agent Memory work?](step-10-ai-agents-and-agentic-systems/164-ai-agent-memory.md) | 17 min | [link](https://outcomeschool.com/blog/ai-agent-memory) |
| 165 | [How does ChatGPT remember you?](step-10-ai-agents-and-agentic-systems/165-how-does-chatgpt-remember-you.md) | 15 min | [link](https://outcomeschool.com/blog/how-does-chatgpt-remember-you) |
| 166 | [What is MCP (Model Context Protocol)?](step-10-ai-agents-and-agentic-systems/166-what-is-mcp-model-context-protocol.md) | 16 min | [link](https://outcomeschool.com/blog/what-is-mcp-model-context-protocol) |
| 167 | [What are Agent Skills?](step-10-ai-agents-and-agentic-systems/167-what-are-agent-skills.md) | 20 min | [link](https://outcomeschool.com/blog/what-are-agent-skills) |
| 168 | [What is OKF (Open Knowledge Format)?](step-10-ai-agents-and-agentic-systems/168-what-is-okf-open-knowledge-format.md) | 21 min | [link](https://outcomeschool.com/blog/what-is-okf-open-knowledge-format) |
| 169 | [What are Multi-Agent Systems?](step-10-ai-agents-and-agentic-systems/169-multi-agent-systems.md) | 20 min | [link](https://outcomeschool.com/blog/multi-agent-systems) |
| 170 | [What are AI SubAgents?](step-10-ai-agents-and-agentic-systems/170-ai-subagents.md) | 9 min | [link](https://outcomeschool.com/blog/ai-subagents) |
| 171 | [How AI Agents Communicate](step-10-ai-agents-and-agentic-systems/171-how-ai-agents-communicate.md) | 19 min | [link](https://outcomeschool.com/blog/how-ai-agents-communicate) |
| 172 | [What is AI Orchestration?](step-10-ai-agents-and-agentic-systems/172-ai-orchestration.md) | 18 min | [link](https://outcomeschool.com/blog/ai-orchestration) |
| 173 | [What is Sakana Fugu? The Technical Report Explained](step-10-ai-agents-and-agentic-systems/173-decoding-sakana-fugu.md) | 33 min | [link](https://outcomeschool.com/blog/decoding-sakana-fugu) |
| 174 | [How do Computer-Use Agents work?](step-10-ai-agents-and-agentic-systems/174-how-do-computer-use-agents-work.md) | 17 min | [link](https://outcomeschool.com/blog/how-do-computer-use-agents-work) |
| 175 | [How do Browser Agents work?](step-10-ai-agents-and-agentic-systems/175-how-do-browser-agents-work.md) | 14 min | [link](https://outcomeschool.com/blog/how-do-browser-agents-work) |
| 176 | [How does a deep research agent work?](step-10-ai-agents-and-agentic-systems/176-deep-research-agent.md) | 14 min | [link](https://outcomeschool.com/blog/deep-research-agent) |
| 177 | [How do Human-in-the-Loop agents work?](step-10-ai-agents-and-agentic-systems/177-human-in-the-loop-agents.md) | 13 min | [link](https://outcomeschool.com/blog/human-in-the-loop-agents) |

## Step 11: Agentic Engineering and Agent Frameworks

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 178 | [What is Harness Engineering?](step-11-agentic-engineering-and-agent-frameworks/178-harness-engineering-in-ai.md) | 12 min | [link](https://outcomeschool.com/blog/harness-engineering-in-ai) |
| 179 | [What is Loop Engineering?](step-11-agentic-engineering-and-agent-frameworks/179-what-is-loop-engineering.md) | 21 min | [link](https://outcomeschool.com/blog/what-is-loop-engineering) |
| 180 | [What is Graph Engineering?](step-11-agentic-engineering-and-agent-frameworks/180-what-is-graph-engineering.md) | 27 min | [link](https://outcomeschool.com/blog/what-is-graph-engineering) |
| 181 | [AI Is Only as Good as Our Definition of Done](step-11-agentic-engineering-and-agent-frameworks/181-ai-is-only-as-good-as-our-definition-of-done.md) | 11 min | [link](https://outcomeschool.com/blog/ai-is-only-as-good-as-our-definition-of-done) |
| 182 | [How does LangChain work?](step-11-agentic-engineering-and-agent-frameworks/182-how-does-langchain-work.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-langchain-work) |
| 183 | [How does LangGraph work?](step-11-agentic-engineering-and-agent-frameworks/183-how-does-langgraph-work.md) | 22 min | [link](https://outcomeschool.com/blog/how-does-langgraph-work) |
| 184 | [How does Claude Code work?](step-11-agentic-engineering-and-agent-frameworks/184-how-does-claude-code-work.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-claude-code-work) |
| 185 | [How does Cursor work?](step-11-agentic-engineering-and-agent-frameworks/185-how-does-cursor-work.md) | 18 min | [link](https://outcomeschool.com/blog/how-does-cursor-work) |

## Step 12: LLM Inference Engineering

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 186 | [LLM Inference Optimization](step-12-llm-inference-engineering/186-llm-inference-optimization.md) | 13 min | [link](https://outcomeschool.com/blog/llm-inference-optimization) |
| 187 | [Prefill vs Decode: LLM Inference Optimization](step-12-llm-inference-engineering/187-prefill-vs-decode-llm-inference-optimization.md) | 35 min | [link](https://outcomeschool.com/blog/prefill-vs-decode-llm-inference-optimization) |
| 188 | [What is Prefill-Decode Disaggregation in LLM Inference?](step-12-llm-inference-engineering/188-prefill-decode-disaggregation.md) | 22 min | [link](https://outcomeschool.com/blog/prefill-decode-disaggregation) |
| 189 | [What is KV Cache in LLMs?](step-12-llm-inference-engineering/189-kv-cache-in-llms.md) | 12 min | [link](https://outcomeschool.com/blog/kv-cache-in-llms) |
| 190 | [What is KV Cache Compression?](step-12-llm-inference-engineering/190-kv-cache-compression.md) | 21 min | [link](https://outcomeschool.com/blog/kv-cache-compression) |
| 191 | [How does an LLM use GPU memory?](step-12-llm-inference-engineering/191-llm-gpu-memory.md) | 14 min | [link](https://outcomeschool.com/blog/llm-gpu-memory) |
| 192 | [What is Paged Attention in LLMs?](step-12-llm-inference-engineering/192-paged-attention-in-llms.md) | 12 min | [link](https://outcomeschool.com/blog/paged-attention-in-llms) |
| 193 | [What is Continuous Batching in LLMs?](step-12-llm-inference-engineering/193-continuous-batching-in-llms.md) | 20 min | [link](https://outcomeschool.com/blog/continuous-batching-in-llms) |
| 194 | [What is Speculative Decoding?](step-12-llm-inference-engineering/194-speculative-decoding.md) | 20 min | [link](https://outcomeschool.com/blog/speculative-decoding) |
| 195 | [What is N-gram Speculation in LLMs?](step-12-llm-inference-engineering/195-n-gram-speculation-in-llms.md) | 20 min | [link](https://outcomeschool.com/blog/n-gram-speculation-in-llms) |
| 196 | [What is Medusa? Multi-Head Speculative Decoding Explained](step-12-llm-inference-engineering/196-decoding-medusa.md) | 11 min | [link](https://outcomeschool.com/blog/decoding-medusa) |
| 197 | [What is EAGLE? Feature-Level Speculative Decoding Explained](step-12-llm-inference-engineering/197-decoding-eagle.md) | 9 min | [link](https://outcomeschool.com/blog/decoding-eagle) |
| 198 | [How does Model Quantization work?](step-12-llm-inference-engineering/198-how-does-model-quantization-work.md) | 22 min | [link](https://outcomeschool.com/blog/how-does-model-quantization-work) |
| 199 | [How does GGUF work?](step-12-llm-inference-engineering/199-how-does-gguf-work.md) | 21 min | [link](https://outcomeschool.com/blog/how-does-gguf-work) |
| 200 | [How does llama.cpp run LLMs on everyday hardware?](step-12-llm-inference-engineering/200-how-does-llama-cpp-run-llms-on-everyday-hardware.md) | 19 min | [link](https://outcomeschool.com/blog/how-does-llama-cpp-run-llms-on-everyday-hardware) |
| 201 | [How does Ollama work?](step-12-llm-inference-engineering/201-how-does-ollama-work.md) | 18 min | [link](https://outcomeschool.com/blog/how-does-ollama-work) |
| 202 | [How does vLLM work?](step-12-llm-inference-engineering/202-how-does-vllm-work.md) | 22 min | [link](https://outcomeschool.com/blog/how-does-vllm-work) |
| 203 | [How does SGLang work?](step-12-llm-inference-engineering/203-how-does-sglang-work.md) | 25 min | [link](https://outcomeschool.com/blog/how-does-sglang-work) |
| 204 | [How does TensorRT-LLM work?](step-12-llm-inference-engineering/204-how-does-tensorrt-llm-work.md) | 47 min | [link](https://outcomeschool.com/blog/how-does-tensorrt-llm-work) |

## Step 13: Evaluation and Observability

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 205 | [What is LLM Evaluation? Metrics, Benchmarks, and Methods Explained](step-13-evaluation-and-observability/205-llm-evaluation.md) | 20 min | [link](https://outcomeschool.com/blog/llm-evaluation) |
| 206 | [What is perplexity in a language model?](step-13-evaluation-and-observability/206-perplexity-in-language-models.md) | 9 min | [link](https://outcomeschool.com/blog/perplexity-in-language-models) |
| 207 | [What is LLM as a Judge?](step-13-evaluation-and-observability/207-llm-as-a-judge.md) | 20 min | [link](https://outcomeschool.com/blog/llm-as-a-judge) |
| 208 | [How to Evaluate AI Agents? Metrics, Methods, and Best Practices](step-13-evaluation-and-observability/208-ai-agent-evaluation.md) | 22 min | [link](https://outcomeschool.com/blog/ai-agent-evaluation) |
| 209 | [What is AI Agent Observability? Traces, Spans, and Metrics Explained](step-13-evaluation-and-observability/209-ai-agent-observability.md) | 21 min | [link](https://outcomeschool.com/blog/ai-agent-observability) |

## Step 14: AI Safety and Security

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 210 | [How do LLM Guardrails work?](step-14-ai-safety-and-security/210-how-do-llm-guardrails-work.md) | 14 min | [link](https://outcomeschool.com/blog/how-do-llm-guardrails-work) |
| 211 | [What is Prompt Injection in LLMs and How Do We Defend Against It?](step-14-ai-safety-and-security/211-prompt-injection-in-llms.md) | 34 min | [link](https://outcomeschool.com/blog/prompt-injection-in-llms) |
| 212 | [What is jailbreaking in LLMs?](step-14-ai-safety-and-security/212-jailbreaking-in-llms.md) | 18 min | [link](https://outcomeschool.com/blog/jailbreaking-in-llms) |
| 213 | [What is data poisoning in AI?](step-14-ai-safety-and-security/213-data-poisoning.md) | 16 min | [link](https://outcomeschool.com/blog/data-poisoning) |
| 214 | [How does LLM Watermarking work?](step-14-ai-safety-and-security/214-how-does-llm-watermarking-work.md) | 24 min | [link](https://outcomeschool.com/blog/how-does-llm-watermarking-work) |

## Step 15: Multimodal AI and Generative Models

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 215 | [What is Multimodal AI?](step-15-multimodal-ai-and-generative-models/215-multimodal-ai.md) | 15 min | [link](https://outcomeschool.com/blog/multimodal-ai) |
| 216 | [What is a Vision Transformer (ViT)?](step-15-multimodal-ai-and-generative-models/216-decoding-vision-transformer-vit.md) | 15 min | [link](https://outcomeschool.com/blog/decoding-vision-transformer-vit) |
| 217 | [How do Image Embeddings work?](step-15-multimodal-ai-and-generative-models/217-how-do-image-embeddings-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-do-image-embeddings-work) |
| 218 | [How does a Vision-Language Model (VLM) work?](step-15-multimodal-ai-and-generative-models/218-vision-language-model-vlm.md) | 16 min | [link](https://outcomeschool.com/blog/vision-language-model-vlm) |
| 219 | [What are Diffusion Models and How Do They Generate Images?](step-15-multimodal-ai-and-generative-models/219-diffusion-models.md) | 18 min | [link](https://outcomeschool.com/blog/diffusion-models) |
| 220 | [How does flow matching train a generative model?](step-15-multimodal-ai-and-generative-models/220-flow-matching.md) | 17 min | [link](https://outcomeschool.com/blog/flow-matching) |
| 221 | [What are Generative Adversarial Networks (GANs)?](step-15-multimodal-ai-and-generative-models/221-generative-adversarial-networks.md) | 18 min | [link](https://outcomeschool.com/blog/generative-adversarial-networks) |
| 222 | [What are Variational Autoencoders (VAEs)?](step-15-multimodal-ai-and-generative-models/222-variational-autoencoders.md) | 19 min | [link](https://outcomeschool.com/blog/variational-autoencoders) |
| 223 | [How does Super-Resolution work?](step-15-multimodal-ai-and-generative-models/223-super-resolution.md) | 12 min | [link](https://outcomeschool.com/blog/super-resolution) |

## Step 16: AI Infrastructure, Deployment, and System Design

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 224 | [How does a GPU work for Deep Learning?](step-16-ai-infrastructure-deployment-and-system-design/224-how-does-a-gpu-work-for-deep-learning.md) | 24 min | [link](https://outcomeschool.com/blog/how-does-a-gpu-work-for-deep-learning) |
| 225 | [How do CUDA Kernels work?](step-16-ai-infrastructure-deployment-and-system-design/225-how-do-cuda-kernels-work.md) | 23 min | [link](https://outcomeschool.com/blog/how-do-cuda-kernels-work) |
| 226 | [How does a Google TPU work?](step-16-ai-infrastructure-deployment-and-system-design/226-how-does-a-google-tpu-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-does-a-google-tpu-work) |
| 227 | [How does an LPU work?](step-16-ai-infrastructure-deployment-and-system-design/227-how-does-an-lpu-work.md) | 26 min | [link](https://outcomeschool.com/blog/how-does-an-lpu-work) |
| 228 | [How does distributed training work?](step-16-ai-infrastructure-deployment-and-system-design/228-distributed-training.md) | 19 min | [link](https://outcomeschool.com/blog/distributed-training) |
| 229 | [How does Mixed Precision Training work?](step-16-ai-infrastructure-deployment-and-system-design/229-mixed-precision-training.md) | 16 min | [link](https://outcomeschool.com/blog/mixed-precision-training) |
| 230 | [Cloud vs On-device Model Deployment](step-16-ai-infrastructure-deployment-and-system-design/230-cloud-vs-on-device-model-deployment.md) | 29 min | [link](https://outcomeschool.com/blog/cloud-vs-on-device-model-deployment) |
| 231 | [How does Federated Learning train without raw data?](step-16-ai-infrastructure-deployment-and-system-design/231-federated-learning.md) | 13 min | [link](https://outcomeschool.com/blog/federated-learning) |
| 232 | [How does Model Serving work?](step-16-ai-infrastructure-deployment-and-system-design/232-model-serving.md) | 17 min | [link](https://outcomeschool.com/blog/model-serving) |
| 233 | [How does a Model Registry work?](step-16-ai-infrastructure-deployment-and-system-design/233-model-registry.md) | 15 min | [link](https://outcomeschool.com/blog/model-registry) |
| 234 | [How does a feature store work?](step-16-ai-infrastructure-deployment-and-system-design/234-feature-store.md) | 15 min | [link](https://outcomeschool.com/blog/feature-store) |
| 235 | [How do data drift and concept drift differ?](step-16-ai-infrastructure-deployment-and-system-design/235-data-drift-vs-concept-drift.md) | 12 min | [link](https://outcomeschool.com/blog/data-drift-vs-concept-drift) |
| 236 | [Android TensorFlow Lite Machine Learning Example](step-16-ai-infrastructure-deployment-and-system-design/236-android-tensorflow-lite-machine-learning-example.md) | 3 min | [link](https://outcomeschool.com/blog/android-tensorflow-lite-machine-learning-example) |
| 237 | [What is LLM Routing? How to Send Each Query to the Right LLM](step-16-ai-infrastructure-deployment-and-system-design/237-llm-routing.md) | 16 min | [link](https://outcomeschool.com/blog/llm-routing) |
| 238 | [How does an LLM Gateway work?](step-16-ai-infrastructure-deployment-and-system-design/238-llm-gateway.md) | 17 min | [link](https://outcomeschool.com/blog/llm-gateway) |
| 239 | [Design a Real-Time Voice AI Agent](step-16-ai-infrastructure-deployment-and-system-design/239-design-a-real-time-voice-ai-agent.md) | 68 min | [link](https://outcomeschool.com/blog/design-a-real-time-voice-ai-agent) |
| 240 | [What is turn-taking in a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/240-what-is-turn-taking-in-a-voice-ai-agent.md) | 17 min | [link](https://outcomeschool.com/blog/what-is-turn-taking-in-a-voice-ai-agent) |
| 241 | [How does endpointing decide when the user has finished speaking?](step-16-ai-infrastructure-deployment-and-system-design/241-endpointing-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/endpointing-in-voice-agents) |
| 242 | [How do silence-based and model-based turn detection differ?](step-16-ai-infrastructure-deployment-and-system-design/242-silence-vs-model-based-turn-detection.md) | 17 min | [link](https://outcomeschool.com/blog/silence-vs-model-based-turn-detection) |
| 243 | [How does dynamic endpointing adapt to how fast a user talks?](step-16-ai-infrastructure-deployment-and-system-design/243-dynamic-endpointing.md) | 17 min | [link](https://outcomeschool.com/blog/dynamic-endpointing) |
| 244 | [How does a voice agent handle long pauses when the user is thinking?](step-16-ai-infrastructure-deployment-and-system-design/244-long-pauses-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/long-pauses-in-voice-agents) |
| 245 | [How does a voice agent know a phone number or email is not finished yet?](step-16-ai-infrastructure-deployment-and-system-design/245-unfinished-input-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/unfinished-input-in-voice-agents) |
| 246 | [Why does a voice agent cut people off mid-sentence?](step-16-ai-infrastructure-deployment-and-system-design/246-voice-agents-cutting-users-off.md) | 15 min | [link](https://outcomeschool.com/blog/voice-agents-cutting-users-off) |
| 247 | [What is barge-in in a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/247-what-is-barge-in-in-a-voice-ai-agent.md) | 17 min | [link](https://outcomeschool.com/blog/what-is-barge-in-in-a-voice-ai-agent) |
| 248 | [Cascaded vs Speech-to-Speech: How to choose the right voice agent architecture?](step-16-ai-infrastructure-deployment-and-system-design/248-cascaded-vs-speech-to-speech.md) | 16 min | [link](https://outcomeschool.com/blog/cascaded-vs-speech-to-speech) |
| 249 | [How do half-duplex and full-duplex voice agents differ?](step-16-ai-infrastructure-deployment-and-system-design/249-half-duplex-vs-full-duplex-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/half-duplex-vs-full-duplex-voice-agents) |
| 250 | [How does a voice agent tell a real interruption from a cough or background noise?](step-16-ai-infrastructure-deployment-and-system-design/250-interruption-vs-background-noise.md) | 16 min | [link](https://outcomeschool.com/blog/interruption-vs-background-noise) |
| 251 | [What are backchannels, and why should "mm-hmm" not stop the agent?](step-16-ai-infrastructure-deployment-and-system-design/251-backchannels-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/backchannels-in-voice-agents) |
| 252 | [How does a voice agent stop speaking instantly when interrupted?](step-16-ai-infrastructure-deployment-and-system-design/252-stopping-speech-on-interruption.md) | 17 min | [link](https://outcomeschool.com/blog/stopping-speech-on-interruption) |
| 253 | [Why does TTS audio buffering make interruptions slow?](step-16-ai-infrastructure-deployment-and-system-design/253-tts-audio-buffering.md) | 17 min | [link](https://outcomeschool.com/blog/tts-audio-buffering) |
| 254 | [How does a voice agent truncate its memory to only what the user actually heard?](step-16-ai-infrastructure-deployment-and-system-design/254-truncating-context-on-interruption.md) | 17 min | [link](https://outcomeschool.com/blog/truncating-context-on-interruption) |
| 255 | [How does a voice agent recover from a false interruption?](step-16-ai-infrastructure-deployment-and-system-design/255-false-interruption-recovery.md) | 15 min | [link](https://outcomeschool.com/blog/false-interruption-recovery) |
| 256 | [How does a voice agent handle the user and agent talking at the same time?](step-16-ai-infrastructure-deployment-and-system-design/256-overlapping-speech-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/overlapping-speech-in-voice-agents) |
| 257 | [How does a voice agent add its own backchannels like "okay" and "got it"?](step-16-ai-infrastructure-deployment-and-system-design/257-agent-side-backchannels.md) | 16 min | [link](https://outcomeschool.com/blog/agent-side-backchannels) |
| 258 | [How do you build a latency budget for a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/258-voice-agent-latency-budget.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-latency-budget) |
| 259 | [How does the voice-to-voice latency of a voice agent get measured?](step-16-ai-infrastructure-deployment-and-system-design/259-voice-to-voice-latency.md) | 17 min | [link](https://outcomeschool.com/blog/voice-to-voice-latency) |
| 260 | [Why does the time-to-first-audio matter more than total response time?](step-16-ai-infrastructure-deployment-and-system-design/260-time-to-first-audio.md) | 14 min | [link](https://outcomeschool.com/blog/time-to-first-audio) |
| 261 | [How does sentence chunking feed LLM output into TTS faster?](step-16-ai-infrastructure-deployment-and-system-design/261-sentence-chunking-for-tts.md) | 18 min | [link](https://outcomeschool.com/blog/sentence-chunking-for-tts) |
| 262 | [How does a TTS model start speaking before the full sentence arrives?](step-16-ai-infrastructure-deployment-and-system-design/262-streaming-tts.md) | 17 min | [link](https://outcomeschool.com/blog/streaming-tts) |
| 263 | [How does speculative LLM generation start replying before the user finishes?](step-16-ai-infrastructure-deployment-and-system-design/263-speculative-generation-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/speculative-generation-in-voice-agents) |
| 264 | [How do filler phrases hide latency in a voice agent?](step-16-ai-infrastructure-deployment-and-system-design/264-filler-phrases-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/filler-phrases-in-voice-agents) |
| 265 | [How does a voice agent hide the delay of a slow tool call?](step-16-ai-infrastructure-deployment-and-system-design/265-slow-tool-calls-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/slow-tool-calls-in-voice-agents) |
| 266 | [What are audio frames and chunk sizes in a real-time voice pipeline?](step-16-ai-infrastructure-deployment-and-system-design/266-audio-frames-and-chunk-sizes.md) | 16 min | [link](https://outcomeschool.com/blog/audio-frames-and-chunk-sizes) |
| 267 | [Why do sample rates like 8 kHz, 16 kHz, and 24 kHz matter for voice agents?](step-16-ai-infrastructure-deployment-and-system-design/267-sample-rates-for-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/sample-rates-for-voice-agents) |
| 268 | [How do WebRTC and WebSocket differ for voice AI agents?](step-16-ai-infrastructure-deployment-and-system-design/268-webrtc-vs-websocket-for-voice-ai.md) | 16 min | [link](https://outcomeschool.com/blog/webrtc-vs-websocket-for-voice-ai) |
| 269 | [How does the Opus codec compress voice for real-time calls?](step-16-ai-infrastructure-deployment-and-system-design/269-opus-codec.md) | 16 min | [link](https://outcomeschool.com/blog/opus-codec) |
| 270 | [How does a jitter buffer keep voice audio smooth over a bad network?](step-16-ai-infrastructure-deployment-and-system-design/270-jitter-buffer.md) | 16 min | [link](https://outcomeschool.com/blog/jitter-buffer) |
| 271 | [How does packet loss concealment hide missing audio?](step-16-ai-infrastructure-deployment-and-system-design/271-packet-loss-concealment.md) | 17 min | [link](https://outcomeschool.com/blog/packet-loss-concealment) |
| 272 | [How does a voice AI agent answer a phone call?](step-16-ai-infrastructure-deployment-and-system-design/272-phone-calls-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/phone-calls-in-voice-agents) |
| 273 | [How do SIP and RTP carry a phone call to a voice agent?](step-16-ai-infrastructure-deployment-and-system-design/273-sip-and-rtp.md) | 16 min | [link](https://outcomeschool.com/blog/sip-and-rtp) |
| 274 | [Why does phone audio make speech recognition worse?](step-16-ai-infrastructure-deployment-and-system-design/274-phone-audio-and-speech-recognition.md) | 17 min | [link](https://outcomeschool.com/blog/phone-audio-and-speech-recognition) |
| 275 | [How does DTMF keypad input work in a voice agent?](step-16-ai-infrastructure-deployment-and-system-design/275-dtmf-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/dtmf-in-voice-agents) |
| 276 | [How does voicemail and answering machine detection work?](step-16-ai-infrastructure-deployment-and-system-design/276-answering-machine-detection.md) | 16 min | [link](https://outcomeschool.com/blog/answering-machine-detection) |
| 277 | [How does an outbound calling voice agent work?](step-16-ai-infrastructure-deployment-and-system-design/277-outbound-calling-voice-agent.md) | 16 min | [link](https://outcomeschool.com/blog/outbound-calling-voice-agent) |
| 278 | [How does a voice agent transfer a call to a human with context?](step-16-ai-infrastructure-deployment-and-system-design/278-call-transfer-with-context.md) | 18 min | [link](https://outcomeschool.com/blog/call-transfer-with-context) |
| 279 | [How do you write a system prompt for a voice agent, not a chat bot?](step-16-ai-infrastructure-deployment-and-system-design/279-voice-agent-system-prompt.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-system-prompt) |
| 280 | [How does function calling work in a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/280-function-calling-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/function-calling-in-voice-agents) |
| 281 | [How does a voice agent handle structured inputs like dates, numbers, and addresses?](step-16-ai-infrastructure-deployment-and-system-design/281-structured-inputs-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/structured-inputs-in-voice-agents) |
| 282 | [How does a voice agent confirm and correct misheard information?](step-16-ai-infrastructure-deployment-and-system-design/282-confirm-and-correct-in-voice-agents.md) | 18 min | [link](https://outcomeschool.com/blog/confirm-and-correct-in-voice-agents) |
| 283 | [How does a voice agent manage conversation state across a long call?](step-16-ai-infrastructure-deployment-and-system-design/283-conversation-state-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/conversation-state-in-voice-agents) |
| 284 | [How do multi-agent handoffs work in a voice AI system?](step-16-ai-infrastructure-deployment-and-system-design/284-multi-agent-handoffs-in-voice-ai.md) | 17 min | [link](https://outcomeschool.com/blog/multi-agent-handoffs-in-voice-ai) |
| 285 | [How does a voice agent decide when to end the call?](step-16-ai-infrastructure-deployment-and-system-design/285-call-ending-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/call-ending-in-voice-agents) |
| 286 | [How does SSML control how a voice agent speaks?](step-16-ai-infrastructure-deployment-and-system-design/286-speech-synthesis-markup-language-ssml.md) | 18 min | [link](https://outcomeschool.com/blog/speech-synthesis-markup-language-ssml) |
| 287 | [How do pronunciation dictionaries fix how TTS says names and brands?](step-16-ai-infrastructure-deployment-and-system-design/287-pronunciation-dictionaries-for-tts.md) | 16 min | [link](https://outcomeschool.com/blog/pronunciation-dictionaries-for-tts) |
| 288 | [How does keyword boosting help ASR recognize domain words?](step-16-ai-infrastructure-deployment-and-system-design/288-keyword-boosting-in-asr.md) | 17 min | [link](https://outcomeschool.com/blog/keyword-boosting-in-asr) |
| 289 | [How does a voice agent handle accents and noisy environments?](step-16-ai-infrastructure-deployment-and-system-design/289-accents-and-noise-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/accents-and-noise-in-voice-agents) |
| 290 | [How does a voice agent detect and switch the user's language mid-call?](step-16-ai-infrastructure-deployment-and-system-design/290-language-switching-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/language-switching-in-voice-agents) |
| 291 | [How does a voice agent match its tone and emotion to the user?](step-16-ai-infrastructure-deployment-and-system-design/291-emotion-matching-in-voice-agents.md) | 18 min | [link](https://outcomeschool.com/blog/emotion-matching-in-voice-agents) |
| 292 | [How do you evaluate a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/292-voice-agent-evaluation.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-evaluation) |
| 293 | [How do simulated callers test a voice agent automatically?](step-16-ai-infrastructure-deployment-and-system-design/293-simulated-caller-testing.md) | 17 min | [link](https://outcomeschool.com/blog/simulated-caller-testing) |
| 294 | [What metrics matter for a production voice agent?](step-16-ai-infrastructure-deployment-and-system-design/294-voice-agent-metrics.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-metrics) |
| 295 | [How do you debug a bad voice agent call with traces and recordings?](step-16-ai-infrastructure-deployment-and-system-design/295-debugging-voice-agent-calls.md) | 17 min | [link](https://outcomeschool.com/blog/debugging-voice-agent-calls) |
| 296 | [How do guardrails keep a voice agent safe on live calls?](step-16-ai-infrastructure-deployment-and-system-design/296-voice-agent-guardrails.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-guardrails) |
| 297 | [How do you scale a voice AI agent to thousands of concurrent calls?](step-16-ai-infrastructure-deployment-and-system-design/297-scaling-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/scaling-voice-agents) |
| 298 | [What drives the cost per minute of a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/298-voice-agent-cost-per-minute.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-cost-per-minute) |

## Step 16: Supporting reads for AI System Design

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 299 | [What is System Design?](step-16b-supporting-reads/299-system-design.md) | 6 min | [link](https://outcomeschool.com/blog/system-design) |
| 300 | [HTTP Request vs HTTP Long-Polling vs WebSocket vs Server-Sent Events](step-16b-supporting-reads/300-http-request-long-polling-websocket-sse.md) | 9 min | [link](https://outcomeschool.com/blog/http-request-long-polling-websocket-sse) |
| 301 | [How do Voice and Video Call work?](step-16b-supporting-reads/301-voice-and-video-call.md) | 5 min | [link](https://outcomeschool.com/blog/voice-and-video-call) |

## Step 17: Frontier Ideas in AI

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 302 | [What is Joint Embedding Predictive Architecture (JEPA)?](step-17-frontier-ideas-in-ai/302-joint-embedding-predictive-architecture-jepa.md) | 28 min | [link](https://outcomeschool.com/blog/joint-embedding-predictive-architecture-jepa) |
| 303 | [How do World Models work?](step-17-frontier-ideas-in-ai/303-how-do-world-models-work.md) | 22 min | [link](https://outcomeschool.com/blog/how-do-world-models-work) |
| 304 | [What is Recursive Self-Improvement (RSI)?](step-17-frontier-ideas-in-ai/304-what-is-recursive-self-improvement-rsi.md) | 23 min | [link](https://outcomeschool.com/blog/what-is-recursive-self-improvement-rsi) |
