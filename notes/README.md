# AI Engineer Roadmap — Study Notes

Notes (with diagrams) for all **328** blogs in the [AI Engineer Roadmap](https://github.com/amitshekhariitbhu/ai-engineer-roadmap) by Amit Shekhar (Outcome School). Read them on the site: https://kaisarnajar.github.io/outcome-school-blogs/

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
| 11 | [What is a p-value and how is it interpreted?](step-01-machine-learning-foundations/011-p-value.md) | 11 min | [link](https://outcomeschool.com/blog/p-value) |
| 12 | [What are L1 and L2 Loss Functions?](step-01-machine-learning-foundations/012-l1-and-l2-loss-functions.md) | 3 min | [link](https://outcomeschool.com/blog/l1-and-l2-loss-functions) |
| 13 | [What is Regularization in Machine Learning? L1 vs L2 Explained](step-01-machine-learning-foundations/013-regularization-in-machine-learning.md) | 3 min | [link](https://outcomeschool.com/blog/regularization-in-machine-learning) |
| 14 | [Why do we split data into train, validation, and test sets?](step-01-machine-learning-foundations/014-train-validation-test-split.md) | 14 min | [link](https://outcomeschool.com/blog/train-validation-test-split) |
| 15 | [How does Cross-Validation work?](step-01-machine-learning-foundations/015-cross-validation.md) | 17 min | [link](https://outcomeschool.com/blog/cross-validation) |
| 16 | [How does the Bias-Variance Tradeoff work?](step-01-machine-learning-foundations/016-bias-variance-tradeoff.md) | 17 min | [link](https://outcomeschool.com/blog/bias-variance-tradeoff) |
| 17 | [How do Decision Trees and Random Forests work?](step-01-machine-learning-foundations/017-decision-trees-and-random-forests.md) | 18 min | [link](https://outcomeschool.com/blog/decision-trees-and-random-forests) |
| 18 | [How does Gradient Boosting work?](step-01-machine-learning-foundations/018-gradient-boosting.md) | 17 min | [link](https://outcomeschool.com/blog/gradient-boosting) |
| 19 | [How does a Support Vector Machine (SVM) work?](step-01-machine-learning-foundations/019-support-vector-machine-svm.md) | 20 min | [link](https://outcomeschool.com/blog/support-vector-machine-svm) |
| 20 | [How does K-Means Clustering work?](step-01-machine-learning-foundations/020-k-means-clustering.md) | 16 min | [link](https://outcomeschool.com/blog/k-means-clustering) |
| 21 | [How does Hierarchical Clustering work?](step-01-machine-learning-foundations/021-hierarchical-clustering.md) | 8 min | [link](https://outcomeschool.com/blog/hierarchical-clustering) |
| 22 | [How does PCA work?](step-01-machine-learning-foundations/022-principal-component-analysis-pca.md) | 19 min | [link](https://outcomeschool.com/blog/principal-component-analysis-pca) |
| 23 | [How does t-SNE visualize high-dimensional data?](step-01-machine-learning-foundations/023-t-sne.md) | 13 min | [link](https://outcomeschool.com/blog/t-sne) |
| 24 | [How does Data Augmentation work?](step-01-machine-learning-foundations/024-data-augmentation.md) | 14 min | [link](https://outcomeschool.com/blog/data-augmentation) |
| 25 | [What is Reinforcement Learning?](step-01-machine-learning-foundations/025-reinforcement-learning.md) | 15 min | [link](https://outcomeschool.com/blog/reinforcement-learning) |
| 26 | [What is a Markov Decision Process (MDP)?](step-01-machine-learning-foundations/026-markov-decision-process-mdp.md) | 17 min | [link](https://outcomeschool.com/blog/markov-decision-process-mdp) |
| 27 | [What is Exploration vs Exploitation in Reinforcement Learning?](step-01-machine-learning-foundations/027-exploration-vs-exploitation.md) | 18 min | [link](https://outcomeschool.com/blog/exploration-vs-exploitation) |
| 28 | [What is a Value Function? Q-Learning Explained Step by Step](step-01-machine-learning-foundations/028-value-function-and-q-learning.md) | 17 min | [link](https://outcomeschool.com/blog/value-function-and-q-learning) |
| 29 | [What is Policy Gradient? The REINFORCE Algorithm Explained](step-01-machine-learning-foundations/029-policy-gradient-reinforce.md) | 18 min | [link](https://outcomeschool.com/blog/policy-gradient-reinforce) |
| 30 | [What is Actor-Critic in Reinforcement Learning? The Advantage Function Explained](step-01-machine-learning-foundations/030-actor-critic.md) | 17 min | [link](https://outcomeschool.com/blog/actor-critic) |
| 31 | [How does Self-Supervised Learning work?](step-01-machine-learning-foundations/031-self-supervised-learning.md) | 12 min | [link](https://outcomeschool.com/blog/self-supervised-learning) |
| 32 | [How does Semi-Supervised Learning work?](step-01-machine-learning-foundations/032-semi-supervised-learning.md) | 7 min | [link](https://outcomeschool.com/blog/semi-supervised-learning) |
| 33 | [How does Active Learning pick which data to label?](step-01-machine-learning-foundations/033-active-learning.md) | 15 min | [link](https://outcomeschool.com/blog/active-learning) |
| 34 | [What is Contrastive Learning?](step-01-machine-learning-foundations/034-contrastive-learning.md) | 15 min | [link](https://outcomeschool.com/blog/contrastive-learning) |
| 35 | [How does a Recommendation System work?](step-01-machine-learning-foundations/035-recommendation-system.md) | 21 min | [link](https://outcomeschool.com/blog/recommendation-system) |
| 36 | [How does learning to rank work?](step-01-machine-learning-foundations/036-learning-to-rank.md) | 15 min | [link](https://outcomeschool.com/blog/learning-to-rank) |
| 37 | [What is Explainable AI?](step-01-machine-learning-foundations/037-explainable-ai-xai.md) | 7 min | [link](https://outcomeschool.com/blog/explainable-ai-xai) |
| 38 | [How does Mechanistic Interpretability work?](step-01-machine-learning-foundations/038-mechanistic-interpretability.md) | 19 min | [link](https://outcomeschool.com/blog/mechanistic-interpretability) |

## Step 2: Deep Learning and Neural Networks

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 39 | [What is a Neural Network and How Does It Work?](step-02-deep-learning-and-neural-networks/039-neural-network.md) | 17 min | [link](https://outcomeschool.com/blog/neural-network) |
| 40 | [What is Bias in Artificial Neural Network?](step-02-deep-learning-and-neural-networks/040-bias-in-artificial-neural-network.md) | 3 min | [link](https://outcomeschool.com/blog/bias-in-artificial-neural-network) |
| 41 | [What is a Multilayer Perceptron (MLP) and How Does It Work?](step-02-deep-learning-and-neural-networks/041-multilayer-perceptron-mlp.md) | 17 min | [link](https://outcomeschool.com/blog/multilayer-perceptron-mlp) |
| 42 | [What are Activation Functions in Neural Networks? Sigmoid, Tanh, ReLU, and Softmax Explained](step-02-deep-learning-and-neural-networks/042-activation-functions.md) | 17 min | [link](https://outcomeschool.com/blog/activation-functions) |
| 43 | [What is the Softmax Function and How Does It Work?](step-02-deep-learning-and-neural-networks/043-softmax-function.md) | 15 min | [link](https://outcomeschool.com/blog/softmax-function) |
| 44 | [What are Logits in Machine Learning?](step-02-deep-learning-and-neural-networks/044-logits-in-machine-learning.md) | 15 min | [link](https://outcomeschool.com/blog/logits-in-machine-learning) |
| 45 | [How Does Matrix Multiplication Work in Neural Networks?](step-02-deep-learning-and-neural-networks/045-matrix-multiplication-in-neural-networks.md) | 19 min | [link](https://outcomeschool.com/blog/matrix-multiplication-in-neural-networks) |
| 46 | [How Does Gradient Descent Work?](step-02-deep-learning-and-neural-networks/046-math-behind-gradient-descent.md) | 15 min | [link](https://outcomeschool.com/blog/math-behind-gradient-descent) |
| 47 | [What are Epoch, Batch, Batch Size, and Iteration in Machine Learning?](step-02-deep-learning-and-neural-networks/047-epoch-batch-and-iteration.md) | 16 min | [link](https://outcomeschool.com/blog/epoch-batch-and-iteration) |
| 48 | [How Does Backpropagation Work? The Math Explained Step by Step](step-02-deep-learning-and-neural-networks/048-math-behind-backpropagation.md) | 16 min | [link](https://outcomeschool.com/blog/math-behind-backpropagation) |
| 49 | [What are Optimizers in Deep Learning? SGD, Momentum, RMSProp, and Adam Explained](step-02-deep-learning-and-neural-networks/049-optimizers-in-deep-learning.md) | 16 min | [link](https://outcomeschool.com/blog/optimizers-in-deep-learning) |
| 50 | [How do learning rate schedules and warmup work?](step-02-deep-learning-and-neural-networks/050-learning-rate-schedules-and-warmup.md) | 16 min | [link](https://outcomeschool.com/blog/learning-rate-schedules-and-warmup) |
| 51 | [Why do vanishing and exploding gradients happen?](step-02-deep-learning-and-neural-networks/051-vanishing-and-exploding-gradients.md) | 18 min | [link](https://outcomeschool.com/blog/vanishing-and-exploding-gradients) |
| 52 | [Why Do We Initialize Weights Randomly in Neural Networks?](step-02-deep-learning-and-neural-networks/052-random-weight-initialization.md) | 20 min | [link](https://outcomeschool.com/blog/random-weight-initialization) |
| 53 | [What is Entropy in Information Theory?](step-02-deep-learning-and-neural-networks/053-entropy-in-information-theory.md) | 8 min | [link](https://outcomeschool.com/blog/entropy-in-information-theory) |
| 54 | [What is Cross-Entropy Loss?](step-02-deep-learning-and-neural-networks/054-math-behind-cross-entropy-loss.md) | 17 min | [link](https://outcomeschool.com/blog/math-behind-cross-entropy-loss) |
| 55 | [What is KL Divergence? The Math Explained Step by Step](step-02-deep-learning-and-neural-networks/055-kl-divergence.md) | 16 min | [link](https://outcomeschool.com/blog/kl-divergence) |
| 56 | [What is Dropout in Neural Networks?](step-02-deep-learning-and-neural-networks/056-dropout-in-neural-networks.md) | 14 min | [link](https://outcomeschool.com/blog/dropout-in-neural-networks) |
| 57 | [How does early stopping work?](step-02-deep-learning-and-neural-networks/057-early-stopping.md) | 12 min | [link](https://outcomeschool.com/blog/early-stopping) |
| 58 | [Hyperparameter tuning](step-02-deep-learning-and-neural-networks/058-hyperparameter-tuning.md) | 16 min | [link](https://outcomeschool.com/blog/hyperparameter-tuning) |
| 59 | [Batch Normalization vs Layer Normalization](step-02-deep-learning-and-neural-networks/059-batch-normalization-vs-layer-normalization.md) | 9 min | [link](https://outcomeschool.com/blog/batch-normalization-vs-layer-normalization) |
| 60 | [What is RMSNorm? Root Mean Square Layer Normalization Explained](step-02-deep-learning-and-neural-networks/060-rmsnorm-root-mean-square-layer-normalization.md) | 13 min | [link](https://outcomeschool.com/blog/rmsnorm-root-mean-square-layer-normalization) |
| 61 | [Convolutional Neural Networks](step-02-deep-learning-and-neural-networks/061-convolutional-neural-network-cnn.md) | 19 min | [link](https://outcomeschool.com/blog/convolutional-neural-network-cnn) |
| 62 | [How does Object Detection work?](step-02-deep-learning-and-neural-networks/062-object-detection.md) | 17 min | [link](https://outcomeschool.com/blog/object-detection) |
| 63 | [How does Semantic Segmentation work?](step-02-deep-learning-and-neural-networks/063-semantic-segmentation.md) | 14 min | [link](https://outcomeschool.com/blog/semantic-segmentation) |
| 64 | [How does a face recognition system work?](step-02-deep-learning-and-neural-networks/064-face-recognition.md) | 17 min | [link](https://outcomeschool.com/blog/face-recognition) |
| 65 | [How does human pose estimation work?](step-02-deep-learning-and-neural-networks/065-human-pose-estimation.md) | 16 min | [link](https://outcomeschool.com/blog/human-pose-estimation) |
| 66 | [What is a Recurrent Neural Network (RNN)?](step-02-deep-learning-and-neural-networks/066-recurrent-neural-network.md) | 4 min | [link](https://outcomeschool.com/blog/recurrent-neural-network) |
| 67 | [How do LSTM and GRU work?](step-02-deep-learning-and-neural-networks/067-lstm-and-gru.md) | 19 min | [link](https://outcomeschool.com/blog/lstm-and-gru) |
| 68 | [What is Teacher Forcing in Sequence Models?](step-02-deep-learning-and-neural-networks/068-teacher-forcing.md) | 7 min | [link](https://outcomeschool.com/blog/teacher-forcing) |
| 69 | [How does OCR with Deep Learning work?](step-02-deep-learning-and-neural-networks/069-optical-character-recognition-ocr.md) | 15 min | [link](https://outcomeschool.com/blog/optical-character-recognition-ocr) |
| 70 | [What is a graph neural network?](step-02-deep-learning-and-neural-networks/070-graph-neural-network-gnn.md) | 11 min | [link](https://outcomeschool.com/blog/graph-neural-network-gnn) |
| 71 | [How does PyTorch work?](step-02-deep-learning-and-neural-networks/071-how-does-pytorch-work.md) | 18 min | [link](https://outcomeschool.com/blog/how-does-pytorch-work) |
| 72 | [How does TensorFlow work?](step-02-deep-learning-and-neural-networks/072-how-does-the-machine-learning-library-tensorflow-work.md) | 9 min | [link](https://outcomeschool.com/blog/how-does-the-machine-learning-library-tensorflow-work) |

## Step 3: Generative AI and the Transformer Architecture

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 73 | [What is Generative AI?](step-03-generative-ai-and-the-transformer-architecture/073-what-is-generative-ai.md) | 14 min | [link](https://outcomeschool.com/blog/what-is-generative-ai) |
| 74 | [How does an LLM work?](step-03-generative-ai-and-the-transformer-architecture/074-large-language-model-llm.md) | 18 min | [link](https://outcomeschool.com/blog/large-language-model-llm) |
| 75 | [Inside ChatGPT: What Happens After You Hit Enter](step-03-generative-ai-and-the-transformer-architecture/075-inside-chatgpt-what-happens-after.md) | 3 min | [link](https://outcomeschool.substack.com/p/inside-chatgpt-what-happens-after) |
| 76 | [What are Autoregressive Models?](step-03-generative-ai-and-the-transformer-architecture/076-autoregressive-models.md) | 20 min | [link](https://outcomeschool.com/blog/autoregressive-models) |
| 77 | [Tokenization in LLMs](step-03-generative-ai-and-the-transformer-architecture/077-tokenization-in-llms.md) | 18 min | [link](https://outcomeschool.com/blog/tokenization-in-llms) |
| 78 | [What is Byte Pair Encoding (BPE) in LLMs?](step-03-generative-ai-and-the-transformer-architecture/078-bpe-in-llms.md) | 12 min | [link](https://outcomeschool.com/blog/bpe-in-llms) |
| 79 | [What are Embeddings?](step-03-generative-ai-and-the-transformer-architecture/079-what-are-embeddings.md) | 19 min | [link](https://outcomeschool.com/blog/what-are-embeddings) |
| 80 | [How does Word2Vec work?](step-03-generative-ai-and-the-transformer-architecture/080-word2vec.md) | 19 min | [link](https://outcomeschool.com/blog/word2vec) |
| 81 | [How do RNNs and Transformers differ?](step-03-generative-ai-and-the-transformer-architecture/081-how-do-rnns-and-transformers-differ.md) | 8 min | [link](https://outcomeschool.com/blog/how-do-rnns-and-transformers-differ) |
| 82 | [How Does the Transformer Architecture Work?](step-03-generative-ai-and-the-transformer-architecture/082-decoding-transformer-architecture.md) | 20 min | [link](https://outcomeschool.com/blog/decoding-transformer-architecture) |
| 83 | [Encoder vs Decoder in Transformers](step-03-generative-ai-and-the-transformer-architecture/083-encoder-vs-decoder-in-transformers.md) | 11 min | [link](https://outcomeschool.com/blog/encoder-vs-decoder-in-transformers) |
| 84 | [What is Self Attention in Transformers?](step-03-generative-ai-and-the-transformer-architecture/084-self-attention-in-transformers.md) | 14 min | [link](https://outcomeschool.com/blog/self-attention-in-transformers) |
| 85 | [How Does Attention Work? The Math Behind Q, K, and V](step-03-generative-ai-and-the-transformer-architecture/085-math-behind-attention-qkv.md) | 14 min | [link](https://outcomeschool.com/blog/math-behind-attention-qkv) |
| 86 | [Why Do We Scale Attention by √dₖ?](step-03-generative-ai-and-the-transformer-architecture/086-scaling-dot-product-attention.md) | 17 min | [link](https://outcomeschool.com/blog/scaling-dot-product-attention) |
| 87 | [What is Causal Masking in Attention?](step-03-generative-ai-and-the-transformer-architecture/087-causal-masking-in-attention.md) | 10 min | [link](https://outcomeschool.com/blog/causal-masking-in-attention) |
| 88 | [What is Multi-Head Attention in Transformers?](step-03-generative-ai-and-the-transformer-architecture/088-multi-head-attention-in-transformers.md) | 15 min | [link](https://outcomeschool.com/blog/multi-head-attention-in-transformers) |
| 89 | [What is Cross Attention in Transformers?](step-03-generative-ai-and-the-transformer-architecture/089-cross-attention-in-transformers.md) | 16 min | [link](https://outcomeschool.com/blog/cross-attention-in-transformers) |
| 90 | [Positional Embeddings in LLMs](step-03-generative-ai-and-the-transformer-architecture/090-positional-embeddings-in-llms.md) | 1 min | [link](https://outcomeschool.substack.com/p/positional-embeddings-in-llms) |
| 91 | [What is RoPE (Rotary Position Embedding)? The Math Behind It](step-03-generative-ai-and-the-transformer-architecture/091-math-behind-rope-rotary-position-embedding.md) | 16 min | [link](https://outcomeschool.com/blog/math-behind-rope-rotary-position-embedding) |
| 92 | [What is the Feed-Forward Network in LLMs?](step-03-generative-ai-and-the-transformer-architecture/092-feed-forward-networks-in-llms.md) | 21 min | [link](https://outcomeschool.com/blog/feed-forward-networks-in-llms) |
| 93 | [How does SwiGLU work?](step-03-generative-ai-and-the-transformer-architecture/093-swiglu.md) | 16 min | [link](https://outcomeschool.com/blog/swiglu) |

## Step 4: How LLMs Generate Text

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 94 | [How does Temperature control LLM output?](step-04-how-llms-generate-text/094-how-does-temperature-control-llm-output.md) | 17 min | [link](https://outcomeschool.com/blog/how-does-temperature-control-llm-output) |
| 95 | [How do Top-k and Top-p Sampling work?](step-04-how-llms-generate-text/095-how-do-top-k-and-top-p-sampling-work.md) | 19 min | [link](https://outcomeschool.com/blog/how-do-top-k-and-top-p-sampling-work) |
| 96 | [How do Greedy Decoding and Beam Search differ?](step-04-how-llms-generate-text/096-greedy-decoding-vs-beam-search.md) | 19 min | [link](https://outcomeschool.com/blog/greedy-decoding-vs-beam-search) |
| 97 | [What are Log Probabilities (Logprobs) in LLMs?](step-04-how-llms-generate-text/097-logprobs-in-llms.md) | 15 min | [link](https://outcomeschool.com/blog/logprobs-in-llms) |
| 98 | [Stop Tokens in LLMs](step-04-how-llms-generate-text/098-stop-tokens-in-llms.md) | 19 min | [link](https://outcomeschool.com/blog/stop-tokens-in-llms) |
| 99 | [How does Constrained Decoding work?](step-04-how-llms-generate-text/099-constrained-decoding.md) | 19 min | [link](https://outcomeschool.com/blog/constrained-decoding) |
| 100 | [How does Token Streaming work?](step-04-how-llms-generate-text/100-how-does-token-streaming-work.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-token-streaming-work) |
| 101 | [How does the Context Window work?](step-04-how-llms-generate-text/101-context-window.md) | 12 min | [link](https://outcomeschool.com/blog/context-window) |
| 102 | [What is the Lost in the Middle Problem in LLMs?](step-04-how-llms-generate-text/102-lost-in-the-middle-problem-in-llms.md) | 23 min | [link](https://outcomeschool.com/blog/lost-in-the-middle-problem-in-llms) |
| 103 | [Why Do LLMs Hallucinate? The Token-Level Explanation](step-04-how-llms-generate-text/103-why-do-llms-hallucinate-the-token-level-explanation.md) | 20 min | [link](https://outcomeschool.com/blog/why-do-llms-hallucinate-the-token-level-explanation) |

## Step 5: Modern LLM Architecture

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 104 | [What is Mixture of Experts (MoE)?](step-05-modern-llm-architecture/104-mixture-of-experts.md) | 16 min | [link](https://outcomeschool.com/blog/mixture-of-experts) |
| 105 | [What is Grouped Query Attention (GQA)?](step-05-modern-llm-architecture/105-grouped-query-attention.md) | 19 min | [link](https://outcomeschool.com/blog/grouped-query-attention) |
| 106 | [How does Multi-Head Latent Attention work?](step-05-modern-llm-architecture/106-multi-head-latent-attention-mla.md) | 17 min | [link](https://outcomeschool.com/blog/multi-head-latent-attention-mla) |
| 107 | [How does Sliding Window Attention work?](step-05-modern-llm-architecture/107-how-does-sliding-window-attention-work.md) | 14 min | [link](https://outcomeschool.com/blog/how-does-sliding-window-attention-work) |
| 108 | [How do Attention Sinks work?](step-05-modern-llm-architecture/108-how-do-attention-sinks-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-do-attention-sinks-work) |
| 109 | [How does Linear Attention work?](step-05-modern-llm-architecture/109-linear-attention.md) | 18 min | [link](https://outcomeschool.com/blog/linear-attention) |
| 110 | [What is Flash Attention and Why Is It So Fast?](step-05-modern-llm-architecture/110-decoding-flash-attention.md) | 25 min | [link](https://outcomeschool.com/blog/decoding-flash-attention) |
| 111 | [What is DeepSeek-V4 and How Does It Work? Architecture Explained](step-05-modern-llm-architecture/111-decoding-deepseek-v4.md) | 21 min | [link](https://outcomeschool.com/blog/decoding-deepseek-v4) |

## Step 6: Types of Language Models

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 112 | [What are Small Language Models (SLMs)?](step-06-types-of-language-models/112-small-language-models-slms.md) | 20 min | [link](https://outcomeschool.com/blog/small-language-models-slms) |
| 113 | [What are Large Reasoning Models (LRMs)?](step-06-types-of-language-models/113-large-reasoning-models.md) | 21 min | [link](https://outcomeschool.com/blog/large-reasoning-models) |
| 114 | [What are Recursive Language Models (RLMs)?](step-06-types-of-language-models/114-recursive-language-models.md) | 13 min | [link](https://outcomeschool.com/blog/recursive-language-models) |
| 115 | [How do Diffusion Language Models (DLMs) work?](step-06-types-of-language-models/115-how-do-diffusion-language-models-dlms-work.md) | 19 min | [link](https://outcomeschool.com/blog/how-do-diffusion-language-models-dlms-work) |
| 116 | [Jev and System One Models Explained](step-06-types-of-language-models/116-jev-and-system-one-models-explained.md) | 20 min | [link](https://outcomeschool.com/blog/jev-and-system-one-models-explained) |

## Step 7: Training, Fine-Tuning, and Alignment

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 117 | [How does Pretraining work?](step-07-training-fine-tuning-and-alignment/117-llm-pretraining.md) | 16 min | [link](https://outcomeschool.com/blog/llm-pretraining) |
| 118 | [What are the Chinchilla scaling laws?](step-07-training-fine-tuning-and-alignment/118-chinchilla-scaling-laws.md) | 16 min | [link](https://outcomeschool.com/blog/chinchilla-scaling-laws) |
| 119 | [How does Fine-Tuning work?](step-07-training-fine-tuning-and-alignment/119-how-does-fine-tuning-work.md) | 15 min | [link](https://outcomeschool.com/blog/how-does-fine-tuning-work) |
| 120 | [How does Instruction Tuning work?](step-07-training-fine-tuning-and-alignment/120-instruction-tuning.md) | 17 min | [link](https://outcomeschool.com/blog/instruction-tuning) |
| 121 | [What is LoRA (Low-Rank Adaptation)?](step-07-training-fine-tuning-and-alignment/121-lora-low-rank-adaptation-of-llms.md) | 14 min | [link](https://outcomeschool.com/blog/lora-low-rank-adaptation-of-llms) |
| 122 | [How does QLoRA fine-tune on one GPU?](step-07-training-fine-tuning-and-alignment/122-quantized-low-rank-adaptation-qlora.md) | 20 min | [link](https://outcomeschool.com/blog/quantized-low-rank-adaptation-qlora) |
| 123 | [How does Prefix Tuning work?](step-07-training-fine-tuning-and-alignment/123-how-does-prefix-tuning-work.md) | 25 min | [link](https://outcomeschool.com/blog/how-does-prefix-tuning-work) |
| 124 | [How does Knowledge Distillation work?](step-07-training-fine-tuning-and-alignment/124-how-does-knowledge-distillation-work.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-knowledge-distillation-work) |
| 125 | [How does Model Merging work?](step-07-training-fine-tuning-and-alignment/125-model-merging.md) | 18 min | [link](https://outcomeschool.com/blog/model-merging) |
| 126 | [What is Continual Learning in LLMs? Solving Catastrophic Forgetting](step-07-training-fine-tuning-and-alignment/126-continual-learning-in-llms.md) | 14 min | [link](https://outcomeschool.com/blog/continual-learning-in-llms) |
| 127 | [What is Deep RL from Human Preferences? The Paper That Started RLHF](step-07-training-fine-tuning-and-alignment/127-decoding-deep-rl-from-human-preferences.md) | 16 min | [link](https://outcomeschool.com/blog/decoding-deep-rl-from-human-preferences) |
| 128 | [What is InstructGPT? How GPT-3 Learned to Follow Instructions](step-07-training-fine-tuning-and-alignment/128-decoding-instructgpt.md) | 17 min | [link](https://outcomeschool.com/blog/decoding-instructgpt) |
| 129 | [What is RLHF? Reinforcement Learning from Human Feedback Explained](step-07-training-fine-tuning-and-alignment/129-reinforcement-learning-from-human-feedback-rlhf.md) | 21 min | [link](https://outcomeschool.com/blog/reinforcement-learning-from-human-feedback-rlhf) |
| 130 | [What is a Reward Model and How Is It Trained?](step-07-training-fine-tuning-and-alignment/130-reward-model.md) | 17 min | [link](https://outcomeschool.com/blog/reward-model) |
| 131 | [What is Reward Hacking in Reinforcement Learning and How Do We Prevent It?](step-07-training-fine-tuning-and-alignment/131-reward-hacking.md) | 16 min | [link](https://outcomeschool.com/blog/reward-hacking) |
| 132 | [What is RLAIF? Reinforcement Learning from AI Feedback Explained](step-07-training-fine-tuning-and-alignment/132-reinforcement-learning-from-ai-feedback-rlaif.md) | 15 min | [link](https://outcomeschool.com/blog/reinforcement-learning-from-ai-feedback-rlaif) |
| 133 | [What is Proximal Policy Optimization (PPO)?](step-07-training-fine-tuning-and-alignment/133-proximal-policy-optimization-ppo.md) | 13 min | [link](https://outcomeschool.com/blog/proximal-policy-optimization-ppo) |
| 134 | [What is Direct Preference Optimization (DPO)?](step-07-training-fine-tuning-and-alignment/134-direct-preference-optimization-dpo.md) | 15 min | [link](https://outcomeschool.com/blog/direct-preference-optimization-dpo) |
| 135 | [What is Group Relative Policy Optimization (GRPO)?](step-07-training-fine-tuning-and-alignment/135-group-relative-policy-optimization-grpo.md) | 17 min | [link](https://outcomeschool.com/blog/group-relative-policy-optimization-grpo) |
| 136 | [What is Reinforcement Learning with Verifiable Rewards (RLVR)?](step-07-training-fine-tuning-and-alignment/136-reinforcement-learning-with-verifiable-rewards-rlvr.md) | 15 min | [link](https://outcomeschool.com/blog/reinforcement-learning-with-verifiable-rewards-rlvr) |

## Step 8: Prompt Engineering and Context Engineering

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 137 | [How does Prompt Engineering work?](step-08-prompt-engineering-and-context-engineering/137-prompt-engineering.md) | 13 min | [link](https://outcomeschool.com/blog/prompt-engineering) |
| 138 | [How does the System Prompt work?](step-08-prompt-engineering-and-context-engineering/138-system-prompt.md) | 15 min | [link](https://outcomeschool.com/blog/system-prompt) |
| 139 | [How does In-Context Learning work?](step-08-prompt-engineering-and-context-engineering/139-in-context-learning.md) | 12 min | [link](https://outcomeschool.com/blog/in-context-learning) |
| 140 | [How does Chain-of-Thought (CoT) Prompting work?](step-08-prompt-engineering-and-context-engineering/140-how-does-chain-of-thought-prompting-work.md) | 14 min | [link](https://outcomeschool.com/blog/how-does-chain-of-thought-prompting-work) |
| 141 | [How does Self-Consistency Prompting work?](step-08-prompt-engineering-and-context-engineering/141-self-consistency-prompting.md) | 14 min | [link](https://outcomeschool.com/blog/self-consistency-prompting) |
| 142 | [How does Tree of Thoughts work?](step-08-prompt-engineering-and-context-engineering/142-how-does-tree-of-thoughts-work.md) | 17 min | [link](https://outcomeschool.com/blog/how-does-tree-of-thoughts-work) |
| 143 | [How does Prompt Chaining work?](step-08-prompt-engineering-and-context-engineering/143-how-does-prompt-chaining-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-does-prompt-chaining-work) |
| 144 | [How does Prompt Caching work?](step-08-prompt-engineering-and-context-engineering/144-how-does-prompt-caching-work.md) | 19 min | [link](https://outcomeschool.com/blog/how-does-prompt-caching-work) |
| 145 | [What is Context Engineering?](step-08-prompt-engineering-and-context-engineering/145-context-engineering.md) | 21 min | [link](https://outcomeschool.com/blog/context-engineering) |
| 146 | [How does Context Compaction work?](step-08-prompt-engineering-and-context-engineering/146-how-does-context-compaction-work.md) | 17 min | [link](https://outcomeschool.com/blog/how-does-context-compaction-work) |

## Step 9: Vector Search and Retrieval-Augmented Generation (RAG)

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 147 | [How does an embedding model work?](step-09-vector-search-and-retrieval-augmented-generation-rag/147-embedding-model.md) | 17 min | [link](https://outcomeschool.com/blog/embedding-model) |
| 148 | [How does Cosine Similarity work?](step-09-vector-search-and-retrieval-augmented-generation-rag/148-cosine-similarity.md) | 14 min | [link](https://outcomeschool.com/blog/cosine-similarity) |
| 149 | [How does a Vector Database work?](step-09-vector-search-and-retrieval-augmented-generation-rag/149-how-does-a-vector-database-work.md) | 31 min | [link](https://outcomeschool.com/blog/how-does-a-vector-database-work) |
| 150 | [How does Approximate Nearest Neighbor (ANN) Search work?](step-09-vector-search-and-retrieval-augmented-generation-rag/150-how-does-approximate-nearest-neighbor-ann-search-work.md) | 22 min | [link](https://outcomeschool.com/blog/how-does-approximate-nearest-neighbor-ann-search-work) |
| 151 | [How does HNSW work?](step-09-vector-search-and-retrieval-augmented-generation-rag/151-hierarchical-navigable-small-world-hnsw.md) | 16 min | [link](https://outcomeschool.com/blog/hierarchical-navigable-small-world-hnsw) |
| 152 | [How does Semantic Search work?](step-09-vector-search-and-retrieval-augmented-generation-rag/152-how-does-semantic-search-work.md) | 21 min | [link](https://outcomeschool.com/blog/how-does-semantic-search-work) |
| 153 | [How does an Inverted Index work?](step-09-vector-search-and-retrieval-augmented-generation-rag/153-inverted-index.md) | 17 min | [link](https://outcomeschool.com/blog/inverted-index) |
| 154 | [How does BM25 work?](step-09-vector-search-and-retrieval-augmented-generation-rag/154-bm25.md) | 16 min | [link](https://outcomeschool.com/blog/bm25) |
| 155 | [How do sparse and dense embeddings differ?](step-09-vector-search-and-retrieval-augmented-generation-rag/155-sparse-vs-dense-embeddings.md) | 21 min | [link](https://outcomeschool.com/blog/sparse-vs-dense-embeddings) |
| 156 | [How does Hybrid Search work?](step-09-vector-search-and-retrieval-augmented-generation-rag/156-how-does-hybrid-search-work.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-hybrid-search-work) |
| 157 | [How does a Reranker work?](step-09-vector-search-and-retrieval-augmented-generation-rag/157-how-does-a-reranker-work.md) | 23 min | [link](https://outcomeschool.com/blog/how-does-a-reranker-work) |
| 158 | [What is ColBERT? Late Interaction Retrieval Explained](step-09-vector-search-and-retrieval-augmented-generation-rag/158-decoding-colbert.md) | 19 min | [link](https://outcomeschool.com/blog/decoding-colbert) |
| 159 | [How does RAG work?](step-09-vector-search-and-retrieval-augmented-generation-rag/159-retrieval-augmented-generation-rag.md) | 14 min | [link](https://outcomeschool.com/blog/retrieval-augmented-generation-rag) |
| 160 | [How to Chunk Documents for RAG? Chunking Strategies Explained](step-09-vector-search-and-retrieval-augmented-generation-rag/160-chunking-strategies-for-rag.md) | 31 min | [link](https://outcomeschool.com/blog/chunking-strategies-for-rag) |
| 161 | [How does Contextual Retrieval work?](step-09-vector-search-and-retrieval-augmented-generation-rag/161-how-does-contextual-retrieval-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-does-contextual-retrieval-work) |
| 162 | [How does HyDE work in RAG?](step-09-vector-search-and-retrieval-augmented-generation-rag/162-how-does-hyde-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-does-hyde-work) |
| 163 | [How do Query Rewriting and Multi-Query Retrieval work?](step-09-vector-search-and-retrieval-augmented-generation-rag/163-how-do-query-rewriting-and-multi-query-retrieval-work.md) | 15 min | [link](https://outcomeschool.com/blog/how-do-query-rewriting-and-multi-query-retrieval-work) |
| 164 | [How does an Embedding Cache work?](step-09-vector-search-and-retrieval-augmented-generation-rag/164-how-does-an-embedding-cache-work.md) | 21 min | [link](https://outcomeschool.com/blog/how-does-an-embedding-cache-work) |
| 165 | [How does Semantic Caching work?](step-09-vector-search-and-retrieval-augmented-generation-rag/165-how-does-semantic-caching-work.md) | 15 min | [link](https://outcomeschool.com/blog/how-does-semantic-caching-work) |
| 166 | [What is Agentic RAG?](step-09-vector-search-and-retrieval-augmented-generation-rag/166-agentic-rag.md) | 15 min | [link](https://outcomeschool.com/blog/agentic-rag) |
| 167 | [What is GraphRAG? How Knowledge Graphs Improve RAG](step-09-vector-search-and-retrieval-augmented-generation-rag/167-graphrag.md) | 14 min | [link](https://outcomeschool.com/blog/graphrag) |
| 168 | [What is Vectorless RAG? RAG Without Embeddings or a Vector Database](step-09-vector-search-and-retrieval-augmented-generation-rag/168-vectorless-rag.md) | 21 min | [link](https://outcomeschool.com/blog/vectorless-rag) |

## Step 10: AI Agents and Agentic Systems

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 169 | [What is an AI Agent? How It Works](step-10-ai-agents-and-agentic-systems/169-ai-agent.md) | 22 min | [link](https://outcomeschool.com/blog/ai-agent) |
| 170 | [How does Function Calling work in LLMs?](step-10-ai-agents-and-agentic-systems/170-how-does-function-calling-work-in-llms.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-function-calling-work-in-llms) |
| 171 | [What is an AI Agent Loop?](step-10-ai-agents-and-agentic-systems/171-ai-agent-loop.md) | 20 min | [link](https://outcomeschool.com/blog/ai-agent-loop) |
| 172 | [What is a ReAct Agent?](step-10-ai-agents-and-agentic-systems/172-react-agent.md) | 19 min | [link](https://outcomeschool.com/blog/react-agent) |
| 173 | [What is a Plan-and-Execute Agent?](step-10-ai-agents-and-agentic-systems/173-plan-and-execute-agent.md) | 15 min | [link](https://outcomeschool.com/blog/plan-and-execute-agent) |
| 174 | [What is a Reflection Agent?](step-10-ai-agents-and-agentic-systems/174-reflection-agent.md) | 17 min | [link](https://outcomeschool.com/blog/reflection-agent) |
| 175 | [How does AI Agent Memory work?](step-10-ai-agents-and-agentic-systems/175-ai-agent-memory.md) | 17 min | [link](https://outcomeschool.com/blog/ai-agent-memory) |
| 176 | [How does ChatGPT remember you?](step-10-ai-agents-and-agentic-systems/176-how-does-chatgpt-remember-you.md) | 15 min | [link](https://outcomeschool.com/blog/how-does-chatgpt-remember-you) |
| 177 | [What is MCP (Model Context Protocol)?](step-10-ai-agents-and-agentic-systems/177-what-is-mcp-model-context-protocol.md) | 16 min | [link](https://outcomeschool.com/blog/what-is-mcp-model-context-protocol) |
| 178 | [What are Agent Skills?](step-10-ai-agents-and-agentic-systems/178-what-are-agent-skills.md) | 20 min | [link](https://outcomeschool.com/blog/what-are-agent-skills) |
| 179 | [What is OKF (Open Knowledge Format)?](step-10-ai-agents-and-agentic-systems/179-what-is-okf-open-knowledge-format.md) | 21 min | [link](https://outcomeschool.com/blog/what-is-okf-open-knowledge-format) |
| 180 | [What are Multi-Agent Systems?](step-10-ai-agents-and-agentic-systems/180-multi-agent-systems.md) | 20 min | [link](https://outcomeschool.com/blog/multi-agent-systems) |
| 181 | [What are AI SubAgents?](step-10-ai-agents-and-agentic-systems/181-ai-subagents.md) | 9 min | [link](https://outcomeschool.com/blog/ai-subagents) |
| 182 | [How AI Agents Communicate](step-10-ai-agents-and-agentic-systems/182-how-ai-agents-communicate.md) | 19 min | [link](https://outcomeschool.com/blog/how-ai-agents-communicate) |
| 183 | [What is AI Orchestration?](step-10-ai-agents-and-agentic-systems/183-ai-orchestration.md) | 18 min | [link](https://outcomeschool.com/blog/ai-orchestration) |
| 184 | [What is Sakana Fugu? The Technical Report Explained](step-10-ai-agents-and-agentic-systems/184-decoding-sakana-fugu.md) | 33 min | [link](https://outcomeschool.com/blog/decoding-sakana-fugu) |
| 185 | [How do Computer-Use Agents work?](step-10-ai-agents-and-agentic-systems/185-how-do-computer-use-agents-work.md) | 17 min | [link](https://outcomeschool.com/blog/how-do-computer-use-agents-work) |
| 186 | [How do Browser Agents work?](step-10-ai-agents-and-agentic-systems/186-how-do-browser-agents-work.md) | 14 min | [link](https://outcomeschool.com/blog/how-do-browser-agents-work) |
| 187 | [How does a deep research agent work?](step-10-ai-agents-and-agentic-systems/187-deep-research-agent.md) | 14 min | [link](https://outcomeschool.com/blog/deep-research-agent) |
| 188 | [How do Human-in-the-Loop agents work?](step-10-ai-agents-and-agentic-systems/188-human-in-the-loop-agents.md) | 13 min | [link](https://outcomeschool.com/blog/human-in-the-loop-agents) |

## Step 11: Agentic Engineering and Agent Frameworks

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 189 | [What is Harness Engineering?](step-11-agentic-engineering-and-agent-frameworks/189-harness-engineering-in-ai.md) | 12 min | [link](https://outcomeschool.com/blog/harness-engineering-in-ai) |
| 190 | [What is Loop Engineering?](step-11-agentic-engineering-and-agent-frameworks/190-what-is-loop-engineering.md) | 21 min | [link](https://outcomeschool.com/blog/what-is-loop-engineering) |
| 191 | [What is Graph Engineering?](step-11-agentic-engineering-and-agent-frameworks/191-what-is-graph-engineering.md) | 27 min | [link](https://outcomeschool.com/blog/what-is-graph-engineering) |
| 192 | [AI Is Only as Good as Our Definition of Done](step-11-agentic-engineering-and-agent-frameworks/192-ai-is-only-as-good-as-our-definition-of-done.md) | 11 min | [link](https://outcomeschool.com/blog/ai-is-only-as-good-as-our-definition-of-done) |
| 193 | [How does LangChain work?](step-11-agentic-engineering-and-agent-frameworks/193-how-does-langchain-work.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-langchain-work) |
| 194 | [How does LangGraph work?](step-11-agentic-engineering-and-agent-frameworks/194-how-does-langgraph-work.md) | 22 min | [link](https://outcomeschool.com/blog/how-does-langgraph-work) |
| 195 | [How does Claude Code work?](step-11-agentic-engineering-and-agent-frameworks/195-how-does-claude-code-work.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-claude-code-work) |
| 196 | [How does Cursor work?](step-11-agentic-engineering-and-agent-frameworks/196-how-does-cursor-work.md) | 18 min | [link](https://outcomeschool.com/blog/how-does-cursor-work) |

## Step 12: LLM Inference Engineering

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 197 | [LLM Inference Optimization](step-12-llm-inference-engineering/197-llm-inference-optimization.md) | 13 min | [link](https://outcomeschool.com/blog/llm-inference-optimization) |
| 198 | [Prefill vs Decode: LLM Inference Optimization](step-12-llm-inference-engineering/198-prefill-vs-decode-llm-inference-optimization.md) | 35 min | [link](https://outcomeschool.com/blog/prefill-vs-decode-llm-inference-optimization) |
| 199 | [What is Prefill-Decode Disaggregation in LLM Inference?](step-12-llm-inference-engineering/199-prefill-decode-disaggregation.md) | 22 min | [link](https://outcomeschool.com/blog/prefill-decode-disaggregation) |
| 200 | [What is KV Cache in LLMs?](step-12-llm-inference-engineering/200-kv-cache-in-llms.md) | 12 min | [link](https://outcomeschool.com/blog/kv-cache-in-llms) |
| 201 | [What is KV Cache Compression?](step-12-llm-inference-engineering/201-kv-cache-compression.md) | 21 min | [link](https://outcomeschool.com/blog/kv-cache-compression) |
| 202 | [How does an LLM use GPU memory?](step-12-llm-inference-engineering/202-llm-gpu-memory.md) | 14 min | [link](https://outcomeschool.com/blog/llm-gpu-memory) |
| 203 | [What is Paged Attention in LLMs?](step-12-llm-inference-engineering/203-paged-attention-in-llms.md) | 12 min | [link](https://outcomeschool.com/blog/paged-attention-in-llms) |
| 204 | [What is Continuous Batching in LLMs?](step-12-llm-inference-engineering/204-continuous-batching-in-llms.md) | 20 min | [link](https://outcomeschool.com/blog/continuous-batching-in-llms) |
| 205 | [What is Speculative Decoding?](step-12-llm-inference-engineering/205-speculative-decoding.md) | 20 min | [link](https://outcomeschool.com/blog/speculative-decoding) |
| 206 | [What is N-gram Speculation in LLMs?](step-12-llm-inference-engineering/206-n-gram-speculation-in-llms.md) | 20 min | [link](https://outcomeschool.com/blog/n-gram-speculation-in-llms) |
| 207 | [What is Medusa? Multi-Head Speculative Decoding Explained](step-12-llm-inference-engineering/207-decoding-medusa.md) | 11 min | [link](https://outcomeschool.com/blog/decoding-medusa) |
| 208 | [What is EAGLE? Feature-Level Speculative Decoding Explained](step-12-llm-inference-engineering/208-decoding-eagle.md) | 9 min | [link](https://outcomeschool.com/blog/decoding-eagle) |
| 209 | [How does Model Quantization work?](step-12-llm-inference-engineering/209-how-does-model-quantization-work.md) | 22 min | [link](https://outcomeschool.com/blog/how-does-model-quantization-work) |
| 210 | [How does GGUF work?](step-12-llm-inference-engineering/210-how-does-gguf-work.md) | 21 min | [link](https://outcomeschool.com/blog/how-does-gguf-work) |
| 211 | [How does llama.cpp run LLMs on everyday hardware?](step-12-llm-inference-engineering/211-how-does-llama-cpp-run-llms-on-everyday-hardware.md) | 19 min | [link](https://outcomeschool.com/blog/how-does-llama-cpp-run-llms-on-everyday-hardware) |
| 212 | [How does Ollama work?](step-12-llm-inference-engineering/212-how-does-ollama-work.md) | 18 min | [link](https://outcomeschool.com/blog/how-does-ollama-work) |
| 213 | [How does vLLM work?](step-12-llm-inference-engineering/213-how-does-vllm-work.md) | 22 min | [link](https://outcomeschool.com/blog/how-does-vllm-work) |
| 214 | [How does SGLang work?](step-12-llm-inference-engineering/214-how-does-sglang-work.md) | 25 min | [link](https://outcomeschool.com/blog/how-does-sglang-work) |
| 215 | [How does TensorRT-LLM work?](step-12-llm-inference-engineering/215-how-does-tensorrt-llm-work.md) | 47 min | [link](https://outcomeschool.com/blog/how-does-tensorrt-llm-work) |

## Step 13: Evaluation and Observability

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 216 | [What is LLM Evaluation? Metrics, Benchmarks, and Methods Explained](step-13-evaluation-and-observability/216-llm-evaluation.md) | 20 min | [link](https://outcomeschool.com/blog/llm-evaluation) |
| 217 | [What is perplexity in a language model?](step-13-evaluation-and-observability/217-perplexity-in-language-models.md) | 9 min | [link](https://outcomeschool.com/blog/perplexity-in-language-models) |
| 218 | [What is LLM as a Judge?](step-13-evaluation-and-observability/218-llm-as-a-judge.md) | 20 min | [link](https://outcomeschool.com/blog/llm-as-a-judge) |
| 219 | [How do you evaluate a RAG system?](step-13-evaluation-and-observability/219-rag-evaluation.md) | 16 min | [link](https://outcomeschool.com/blog/rag-evaluation) |
| 220 | [How to Evaluate AI Agents? Metrics, Methods, and Best Practices](step-13-evaluation-and-observability/220-ai-agent-evaluation.md) | 22 min | [link](https://outcomeschool.com/blog/ai-agent-evaluation) |
| 221 | [What is AI Agent Observability? Traces, Spans, and Metrics Explained](step-13-evaluation-and-observability/221-ai-agent-observability.md) | 21 min | [link](https://outcomeschool.com/blog/ai-agent-observability) |

## Step 14: AI Safety and Security

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 222 | [How do LLM Guardrails work?](step-14-ai-safety-and-security/222-how-do-llm-guardrails-work.md) | 14 min | [link](https://outcomeschool.com/blog/how-do-llm-guardrails-work) |
| 223 | [What is Prompt Injection in LLMs and How Do We Defend Against It?](step-14-ai-safety-and-security/223-prompt-injection-in-llms.md) | 34 min | [link](https://outcomeschool.com/blog/prompt-injection-in-llms) |
| 224 | [What is jailbreaking in LLMs?](step-14-ai-safety-and-security/224-jailbreaking-in-llms.md) | 18 min | [link](https://outcomeschool.com/blog/jailbreaking-in-llms) |
| 225 | [What is data poisoning in AI?](step-14-ai-safety-and-security/225-data-poisoning.md) | 16 min | [link](https://outcomeschool.com/blog/data-poisoning) |
| 226 | [How does LLM Watermarking work?](step-14-ai-safety-and-security/226-how-does-llm-watermarking-work.md) | 24 min | [link](https://outcomeschool.com/blog/how-does-llm-watermarking-work) |

## Step 15: Multimodal AI and Generative Models

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 227 | [What is Multimodal AI?](step-15-multimodal-ai-and-generative-models/227-multimodal-ai.md) | 15 min | [link](https://outcomeschool.com/blog/multimodal-ai) |
| 228 | [What is a Vision Transformer (ViT)?](step-15-multimodal-ai-and-generative-models/228-decoding-vision-transformer-vit.md) | 15 min | [link](https://outcomeschool.com/blog/decoding-vision-transformer-vit) |
| 229 | [How do Image Embeddings work?](step-15-multimodal-ai-and-generative-models/229-how-do-image-embeddings-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-do-image-embeddings-work) |
| 230 | [How does a Vision-Language Model (VLM) work?](step-15-multimodal-ai-and-generative-models/230-vision-language-model-vlm.md) | 16 min | [link](https://outcomeschool.com/blog/vision-language-model-vlm) |
| 231 | [What are Diffusion Models and How Do They Generate Images?](step-15-multimodal-ai-and-generative-models/231-diffusion-models.md) | 18 min | [link](https://outcomeschool.com/blog/diffusion-models) |
| 232 | [How does flow matching train a generative model?](step-15-multimodal-ai-and-generative-models/232-flow-matching.md) | 17 min | [link](https://outcomeschool.com/blog/flow-matching) |
| 233 | [How does text-to-video generation work?](step-15-multimodal-ai-and-generative-models/233-text-to-video-generation.md) | 17 min | [link](https://outcomeschool.com/blog/text-to-video-generation) |
| 234 | [What are Generative Adversarial Networks (GANs)?](step-15-multimodal-ai-and-generative-models/234-generative-adversarial-networks.md) | 18 min | [link](https://outcomeschool.com/blog/generative-adversarial-networks) |
| 235 | [What are Variational Autoencoders (VAEs)?](step-15-multimodal-ai-and-generative-models/235-variational-autoencoders.md) | 19 min | [link](https://outcomeschool.com/blog/variational-autoencoders) |
| 236 | [How does Super-Resolution work?](step-15-multimodal-ai-and-generative-models/236-super-resolution.md) | 12 min | [link](https://outcomeschool.com/blog/super-resolution) |

## Step 16: AI Infrastructure, Deployment, and System Design

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 237 | [How does a GPU work for Deep Learning?](step-16-ai-infrastructure-deployment-and-system-design/237-how-does-a-gpu-work-for-deep-learning.md) | 24 min | [link](https://outcomeschool.com/blog/how-does-a-gpu-work-for-deep-learning) |
| 238 | [How do CUDA Kernels work?](step-16-ai-infrastructure-deployment-and-system-design/238-how-do-cuda-kernels-work.md) | 23 min | [link](https://outcomeschool.com/blog/how-do-cuda-kernels-work) |
| 239 | [How does a Google TPU work?](step-16-ai-infrastructure-deployment-and-system-design/239-how-does-a-google-tpu-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-does-a-google-tpu-work) |
| 240 | [How does an LPU work?](step-16-ai-infrastructure-deployment-and-system-design/240-how-does-an-lpu-work.md) | 26 min | [link](https://outcomeschool.com/blog/how-does-an-lpu-work) |
| 241 | [How does an NPU work?](step-16-ai-infrastructure-deployment-and-system-design/241-neural-processing-unit-npu.md) | 16 min | [link](https://outcomeschool.com/blog/neural-processing-unit-npu) |
| 242 | [How does distributed training work?](step-16-ai-infrastructure-deployment-and-system-design/242-distributed-training.md) | 19 min | [link](https://outcomeschool.com/blog/distributed-training) |
| 243 | [How does Mixed Precision Training work?](step-16-ai-infrastructure-deployment-and-system-design/243-mixed-precision-training.md) | 16 min | [link](https://outcomeschool.com/blog/mixed-precision-training) |
| 244 | [Cloud vs On-device Model Deployment](step-16-ai-infrastructure-deployment-and-system-design/244-cloud-vs-on-device-model-deployment.md) | 29 min | [link](https://outcomeschool.com/blog/cloud-vs-on-device-model-deployment) |
| 245 | [How does Federated Learning train without raw data?](step-16-ai-infrastructure-deployment-and-system-design/245-federated-learning.md) | 13 min | [link](https://outcomeschool.com/blog/federated-learning) |
| 246 | [How does Model Serving work?](step-16-ai-infrastructure-deployment-and-system-design/246-model-serving.md) | 17 min | [link](https://outcomeschool.com/blog/model-serving) |
| 247 | [How does a Model Registry work?](step-16-ai-infrastructure-deployment-and-system-design/247-model-registry.md) | 15 min | [link](https://outcomeschool.com/blog/model-registry) |
| 248 | [How does a feature store work?](step-16-ai-infrastructure-deployment-and-system-design/248-feature-store.md) | 15 min | [link](https://outcomeschool.com/blog/feature-store) |
| 249 | [How do data drift and concept drift differ?](step-16-ai-infrastructure-deployment-and-system-design/249-data-drift-vs-concept-drift.md) | 12 min | [link](https://outcomeschool.com/blog/data-drift-vs-concept-drift) |
| 250 | [Android TensorFlow Lite Machine Learning Example](step-16-ai-infrastructure-deployment-and-system-design/250-android-tensorflow-lite-machine-learning-example.md) | 3 min | [link](https://outcomeschool.com/blog/android-tensorflow-lite-machine-learning-example) |
| 251 | [What is LLM Routing? How to Send Each Query to the Right LLM](step-16-ai-infrastructure-deployment-and-system-design/251-llm-routing.md) | 16 min | [link](https://outcomeschool.com/blog/llm-routing) |
| 252 | [How does an LLM Gateway work?](step-16-ai-infrastructure-deployment-and-system-design/252-llm-gateway.md) | 17 min | [link](https://outcomeschool.com/blog/llm-gateway) |
| 253 | [Design a Real-Time Voice AI Agent](step-16-ai-infrastructure-deployment-and-system-design/253-design-a-real-time-voice-ai-agent.md) | 68 min | [link](https://outcomeschool.com/blog/design-a-real-time-voice-ai-agent) |
| 254 | [What is turn-taking in a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/254-what-is-turn-taking-in-a-voice-ai-agent.md) | 17 min | [link](https://outcomeschool.com/blog/what-is-turn-taking-in-a-voice-ai-agent) |
| 255 | [How does endpointing decide when the user has finished speaking?](step-16-ai-infrastructure-deployment-and-system-design/255-endpointing-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/endpointing-in-voice-agents) |
| 256 | [How do silence-based and model-based turn detection differ?](step-16-ai-infrastructure-deployment-and-system-design/256-silence-vs-model-based-turn-detection.md) | 17 min | [link](https://outcomeschool.com/blog/silence-vs-model-based-turn-detection) |
| 257 | [How does dynamic endpointing adapt to how fast a user talks?](step-16-ai-infrastructure-deployment-and-system-design/257-dynamic-endpointing.md) | 17 min | [link](https://outcomeschool.com/blog/dynamic-endpointing) |
| 258 | [How does a voice agent handle long pauses when the user is thinking?](step-16-ai-infrastructure-deployment-and-system-design/258-long-pauses-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/long-pauses-in-voice-agents) |
| 259 | [How does a voice agent know a phone number or email is not finished yet?](step-16-ai-infrastructure-deployment-and-system-design/259-unfinished-input-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/unfinished-input-in-voice-agents) |
| 260 | [Why does a voice agent cut people off mid-sentence?](step-16-ai-infrastructure-deployment-and-system-design/260-voice-agents-cutting-users-off.md) | 15 min | [link](https://outcomeschool.com/blog/voice-agents-cutting-users-off) |
| 261 | [What is barge-in in a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/261-what-is-barge-in-in-a-voice-ai-agent.md) | 17 min | [link](https://outcomeschool.com/blog/what-is-barge-in-in-a-voice-ai-agent) |
| 262 | [Cascaded vs Speech-to-Speech: How to choose the right voice agent architecture?](step-16-ai-infrastructure-deployment-and-system-design/262-cascaded-vs-speech-to-speech.md) | 16 min | [link](https://outcomeschool.com/blog/cascaded-vs-speech-to-speech) |
| 263 | [How do half-duplex and full-duplex voice agents differ?](step-16-ai-infrastructure-deployment-and-system-design/263-half-duplex-vs-full-duplex-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/half-duplex-vs-full-duplex-voice-agents) |
| 264 | [How does a voice agent tell a real interruption from a cough or background noise?](step-16-ai-infrastructure-deployment-and-system-design/264-interruption-vs-background-noise.md) | 16 min | [link](https://outcomeschool.com/blog/interruption-vs-background-noise) |
| 265 | [What are backchannels, and why should "mm-hmm" not stop the agent?](step-16-ai-infrastructure-deployment-and-system-design/265-backchannels-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/backchannels-in-voice-agents) |
| 266 | [How does a voice agent stop speaking instantly when interrupted?](step-16-ai-infrastructure-deployment-and-system-design/266-stopping-speech-on-interruption.md) | 17 min | [link](https://outcomeschool.com/blog/stopping-speech-on-interruption) |
| 267 | [Why does TTS audio buffering make interruptions slow?](step-16-ai-infrastructure-deployment-and-system-design/267-tts-audio-buffering.md) | 17 min | [link](https://outcomeschool.com/blog/tts-audio-buffering) |
| 268 | [How does a voice agent truncate its memory to only what the user actually heard?](step-16-ai-infrastructure-deployment-and-system-design/268-truncating-context-on-interruption.md) | 17 min | [link](https://outcomeschool.com/blog/truncating-context-on-interruption) |
| 269 | [How does a voice agent recover from a false interruption?](step-16-ai-infrastructure-deployment-and-system-design/269-false-interruption-recovery.md) | 15 min | [link](https://outcomeschool.com/blog/false-interruption-recovery) |
| 270 | [How does a voice agent handle the user and agent talking at the same time?](step-16-ai-infrastructure-deployment-and-system-design/270-overlapping-speech-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/overlapping-speech-in-voice-agents) |
| 271 | [How does a voice agent add its own backchannels like "okay" and "got it"?](step-16-ai-infrastructure-deployment-and-system-design/271-agent-side-backchannels.md) | 16 min | [link](https://outcomeschool.com/blog/agent-side-backchannels) |
| 272 | [How do you build a latency budget for a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/272-voice-agent-latency-budget.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-latency-budget) |
| 273 | [How does the voice-to-voice latency of a voice agent get measured?](step-16-ai-infrastructure-deployment-and-system-design/273-voice-to-voice-latency.md) | 17 min | [link](https://outcomeschool.com/blog/voice-to-voice-latency) |
| 274 | [Why does the time-to-first-audio matter more than total response time?](step-16-ai-infrastructure-deployment-and-system-design/274-time-to-first-audio.md) | 14 min | [link](https://outcomeschool.com/blog/time-to-first-audio) |
| 275 | [How does sentence chunking feed LLM output into TTS faster?](step-16-ai-infrastructure-deployment-and-system-design/275-sentence-chunking-for-tts.md) | 18 min | [link](https://outcomeschool.com/blog/sentence-chunking-for-tts) |
| 276 | [How does a TTS model start speaking before the full sentence arrives?](step-16-ai-infrastructure-deployment-and-system-design/276-streaming-tts.md) | 17 min | [link](https://outcomeschool.com/blog/streaming-tts) |
| 277 | [How does speculative LLM generation start replying before the user finishes?](step-16-ai-infrastructure-deployment-and-system-design/277-speculative-generation-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/speculative-generation-in-voice-agents) |
| 278 | [How do filler phrases hide latency in a voice agent?](step-16-ai-infrastructure-deployment-and-system-design/278-filler-phrases-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/filler-phrases-in-voice-agents) |
| 279 | [How does a voice agent hide the delay of a slow tool call?](step-16-ai-infrastructure-deployment-and-system-design/279-slow-tool-calls-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/slow-tool-calls-in-voice-agents) |
| 280 | [What are audio frames and chunk sizes in a real-time voice pipeline?](step-16-ai-infrastructure-deployment-and-system-design/280-audio-frames-and-chunk-sizes.md) | 16 min | [link](https://outcomeschool.com/blog/audio-frames-and-chunk-sizes) |
| 281 | [Why do sample rates like 8 kHz, 16 kHz, and 24 kHz matter for voice agents?](step-16-ai-infrastructure-deployment-and-system-design/281-sample-rates-for-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/sample-rates-for-voice-agents) |
| 282 | [How do WebRTC and WebSocket differ for voice AI agents?](step-16-ai-infrastructure-deployment-and-system-design/282-webrtc-vs-websocket-for-voice-ai.md) | 16 min | [link](https://outcomeschool.com/blog/webrtc-vs-websocket-for-voice-ai) |
| 283 | [How does the Opus codec compress voice for real-time calls?](step-16-ai-infrastructure-deployment-and-system-design/283-opus-codec.md) | 16 min | [link](https://outcomeschool.com/blog/opus-codec) |
| 284 | [How does a jitter buffer keep voice audio smooth over a bad network?](step-16-ai-infrastructure-deployment-and-system-design/284-jitter-buffer.md) | 16 min | [link](https://outcomeschool.com/blog/jitter-buffer) |
| 285 | [How does packet loss concealment hide missing audio?](step-16-ai-infrastructure-deployment-and-system-design/285-packet-loss-concealment.md) | 17 min | [link](https://outcomeschool.com/blog/packet-loss-concealment) |
| 286 | [How does a voice AI agent answer a phone call?](step-16-ai-infrastructure-deployment-and-system-design/286-phone-calls-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/phone-calls-in-voice-agents) |
| 287 | [How do SIP and RTP carry a phone call to a voice agent?](step-16-ai-infrastructure-deployment-and-system-design/287-sip-and-rtp.md) | 16 min | [link](https://outcomeschool.com/blog/sip-and-rtp) |
| 288 | [Why does phone audio make speech recognition worse?](step-16-ai-infrastructure-deployment-and-system-design/288-phone-audio-and-speech-recognition.md) | 17 min | [link](https://outcomeschool.com/blog/phone-audio-and-speech-recognition) |
| 289 | [How does DTMF keypad input work in a voice agent?](step-16-ai-infrastructure-deployment-and-system-design/289-dtmf-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/dtmf-in-voice-agents) |
| 290 | [How does voicemail and answering machine detection work?](step-16-ai-infrastructure-deployment-and-system-design/290-answering-machine-detection.md) | 16 min | [link](https://outcomeschool.com/blog/answering-machine-detection) |
| 291 | [How does an outbound calling voice agent work?](step-16-ai-infrastructure-deployment-and-system-design/291-outbound-calling-voice-agent.md) | 16 min | [link](https://outcomeschool.com/blog/outbound-calling-voice-agent) |
| 292 | [How does a voice agent transfer a call to a human with context?](step-16-ai-infrastructure-deployment-and-system-design/292-call-transfer-with-context.md) | 18 min | [link](https://outcomeschool.com/blog/call-transfer-with-context) |
| 293 | [How do you write a system prompt for a voice agent, not a chat bot?](step-16-ai-infrastructure-deployment-and-system-design/293-voice-agent-system-prompt.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-system-prompt) |
| 294 | [How does function calling work in a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/294-function-calling-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/function-calling-in-voice-agents) |
| 295 | [How does a voice agent handle structured inputs like dates, numbers, and addresses?](step-16-ai-infrastructure-deployment-and-system-design/295-structured-inputs-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/structured-inputs-in-voice-agents) |
| 296 | [How does a voice agent confirm and correct misheard information?](step-16-ai-infrastructure-deployment-and-system-design/296-confirm-and-correct-in-voice-agents.md) | 18 min | [link](https://outcomeschool.com/blog/confirm-and-correct-in-voice-agents) |
| 297 | [How does a voice agent manage conversation state across a long call?](step-16-ai-infrastructure-deployment-and-system-design/297-conversation-state-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/conversation-state-in-voice-agents) |
| 298 | [How do multi-agent handoffs work in a voice AI system?](step-16-ai-infrastructure-deployment-and-system-design/298-multi-agent-handoffs-in-voice-ai.md) | 17 min | [link](https://outcomeschool.com/blog/multi-agent-handoffs-in-voice-ai) |
| 299 | [How does a voice agent decide when to end the call?](step-16-ai-infrastructure-deployment-and-system-design/299-call-ending-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/call-ending-in-voice-agents) |
| 300 | [How does SSML control how a voice agent speaks?](step-16-ai-infrastructure-deployment-and-system-design/300-speech-synthesis-markup-language-ssml.md) | 18 min | [link](https://outcomeschool.com/blog/speech-synthesis-markup-language-ssml) |
| 301 | [How do pronunciation dictionaries fix how TTS says names and brands?](step-16-ai-infrastructure-deployment-and-system-design/301-pronunciation-dictionaries-for-tts.md) | 16 min | [link](https://outcomeschool.com/blog/pronunciation-dictionaries-for-tts) |
| 302 | [How does a TTS model control emotion, speed, and style from a text prompt?](step-16-ai-infrastructure-deployment-and-system-design/302-tts-emotion-and-style-control.md) | 16 min | [link](https://outcomeschool.com/blog/tts-emotion-and-style-control) |
| 303 | [How does an ASR model produce partial and final transcripts?](step-16-ai-infrastructure-deployment-and-system-design/303-partial-and-final-transcripts.md) | 15 min | [link](https://outcomeschool.com/blog/partial-and-final-transcripts) |
| 304 | [How does keyword boosting help ASR recognize domain words?](step-16-ai-infrastructure-deployment-and-system-design/304-keyword-boosting-in-asr.md) | 17 min | [link](https://outcomeschool.com/blog/keyword-boosting-in-asr) |
| 305 | [How does contextual biasing teach ASR to recognize rare words?](step-16-ai-infrastructure-deployment-and-system-design/305-contextual-biasing-in-asr.md) | 17 min | [link](https://outcomeschool.com/blog/contextual-biasing-in-asr) |
| 306 | [How does chunked attention make a speech encoder stream?](step-16-ai-infrastructure-deployment-and-system-design/306-chunked-attention-in-speech-encoders.md) | 19 min | [link](https://outcomeschool.com/blog/chunked-attention-in-speech-encoders) |
| 307 | [How does the Token-and-Duration Transducer (TDT) speed up speech recognition?](step-16-ai-infrastructure-deployment-and-system-design/307-token-and-duration-transducer-tdt.md) | 16 min | [link](https://outcomeschool.com/blog/token-and-duration-transducer-tdt) |
| 308 | [What is a Spoken Language Model?](step-16-ai-infrastructure-deployment-and-system-design/308-spoken-language-model.md) | 15 min | [link](https://outcomeschool.com/blog/spoken-language-model) |
| 309 | [How does an LLM learn to understand speech with an audio encoder and adapter?](step-16-ai-infrastructure-deployment-and-system-design/309-audio-encoder-and-adapter.md) | 16 min | [link](https://outcomeschool.com/blog/audio-encoder-and-adapter) |
| 310 | [Why do speech LLMs lose reasoning ability compared to text LLMs?](step-16-ai-infrastructure-deployment-and-system-design/310-speech-llm-reasoning-gap.md) | 16 min | [link](https://outcomeschool.com/blog/speech-llm-reasoning-gap) |
| 311 | [Why do low frame-rate codecs make speech LLMs faster?](step-16-ai-infrastructure-deployment-and-system-design/311-low-frame-rate-codecs.md) | 14 min | [link](https://outcomeschool.com/blog/low-frame-rate-codecs) |
| 312 | [How does finite scalar quantization (FSQ) work for speech tokens?](step-16-ai-infrastructure-deployment-and-system-design/312-finite-scalar-quantization-fsq.md) | 16 min | [link](https://outcomeschool.com/blog/finite-scalar-quantization-fsq) |
| 313 | [How does a voice agent handle accents and noisy environments?](step-16-ai-infrastructure-deployment-and-system-design/313-accents-and-noise-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/accents-and-noise-in-voice-agents) |
| 314 | [How does a voice agent detect and switch the user's language mid-call?](step-16-ai-infrastructure-deployment-and-system-design/314-language-switching-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/language-switching-in-voice-agents) |
| 315 | [How does a voice agent match its tone and emotion to the user?](step-16-ai-infrastructure-deployment-and-system-design/315-emotion-matching-in-voice-agents.md) | 18 min | [link](https://outcomeschool.com/blog/emotion-matching-in-voice-agents) |
| 316 | [How do you evaluate a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/316-voice-agent-evaluation.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-evaluation) |
| 317 | [How do simulated callers test a voice agent automatically?](step-16-ai-infrastructure-deployment-and-system-design/317-simulated-caller-testing.md) | 17 min | [link](https://outcomeschool.com/blog/simulated-caller-testing) |
| 318 | [What metrics matter for a production voice agent?](step-16-ai-infrastructure-deployment-and-system-design/318-voice-agent-metrics.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-metrics) |
| 319 | [How do you debug a bad voice agent call with traces and recordings?](step-16-ai-infrastructure-deployment-and-system-design/319-debugging-voice-agent-calls.md) | 17 min | [link](https://outcomeschool.com/blog/debugging-voice-agent-calls) |
| 320 | [How do guardrails keep a voice agent safe on live calls?](step-16-ai-infrastructure-deployment-and-system-design/320-voice-agent-guardrails.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-guardrails) |
| 321 | [How do you scale a voice AI agent to thousands of concurrent calls?](step-16-ai-infrastructure-deployment-and-system-design/321-scaling-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/scaling-voice-agents) |
| 322 | [What drives the cost per minute of a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/322-voice-agent-cost-per-minute.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-cost-per-minute) |

## Step 16: Supporting reads for AI System Design

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 323 | [What is System Design?](step-16b-supporting-reads/323-system-design.md) | 6 min | [link](https://outcomeschool.com/blog/system-design) |
| 324 | [HTTP Request vs HTTP Long-Polling vs WebSocket vs Server-Sent Events](step-16b-supporting-reads/324-http-request-long-polling-websocket-sse.md) | 9 min | [link](https://outcomeschool.com/blog/http-request-long-polling-websocket-sse) |
| 325 | [How do Voice and Video Call work?](step-16b-supporting-reads/325-voice-and-video-call.md) | 5 min | [link](https://outcomeschool.com/blog/voice-and-video-call) |

## Step 17: Frontier Ideas in AI

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 326 | [What is Joint Embedding Predictive Architecture (JEPA)?](step-17-frontier-ideas-in-ai/326-joint-embedding-predictive-architecture-jepa.md) | 28 min | [link](https://outcomeschool.com/blog/joint-embedding-predictive-architecture-jepa) |
| 327 | [How do World Models work?](step-17-frontier-ideas-in-ai/327-how-do-world-models-work.md) | 22 min | [link](https://outcomeschool.com/blog/how-do-world-models-work) |
| 328 | [What is Recursive Self-Improvement (RSI)?](step-17-frontier-ideas-in-ai/328-what-is-recursive-self-improvement-rsi.md) | 23 min | [link](https://outcomeschool.com/blog/what-is-recursive-self-improvement-rsi) |
