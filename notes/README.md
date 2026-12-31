# AI Engineer Roadmap — Study Notes

Notes (with diagrams) for all **397** blogs in the [AI Engineer Roadmap](https://github.com/amitshekhariitbhu/ai-engineer-roadmap) by Amit Shekhar (Outcome School). Read them on the site: https://kaisarnajar.github.io/outcome-school-blogs/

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
| 9 | [How does SMOTE handle imbalanced datasets?](step-01-machine-learning-foundations/009-smote-for-imbalanced-datasets.md) | 10 min | [link](https://outcomeschool.com/blog/smote-for-imbalanced-datasets) |
| 10 | [What is Bayes' Theorem?](step-01-machine-learning-foundations/010-bayes-theorem.md) | 8 min | [link](https://outcomeschool.com/blog/bayes-theorem) |
| 11 | [How does Naive Bayes work?](step-01-machine-learning-foundations/011-naive-bayes.md) | 14 min | [link](https://outcomeschool.com/blog/naive-bayes) |
| 12 | [How does a Hidden Markov Model work?](step-01-machine-learning-foundations/012-hidden-markov-model-hmm.md) | 16 min | [link](https://outcomeschool.com/blog/hidden-markov-model-hmm) |
| 13 | [How does the ARIMA model forecast a time series?](step-01-machine-learning-foundations/013-arima-time-series-forecasting.md) | 11 min | [link](https://outcomeschool.com/blog/arima-time-series-forecasting) |
| 14 | [What is a p-value and how is it interpreted?](step-01-machine-learning-foundations/014-p-value.md) | 11 min | [link](https://outcomeschool.com/blog/p-value) |
| 15 | [How does Causal Inference work?](step-01-machine-learning-foundations/015-causal-inference.md) | 7 min | [link](https://outcomeschool.com/blog/causal-inference) |
| 16 | [What are L1 and L2 Loss Functions?](step-01-machine-learning-foundations/016-l1-and-l2-loss-functions.md) | 3 min | [link](https://outcomeschool.com/blog/l1-and-l2-loss-functions) |
| 17 | [What is Regularization in Machine Learning? L1 vs L2 Explained](step-01-machine-learning-foundations/017-regularization-in-machine-learning.md) | 3 min | [link](https://outcomeschool.com/blog/regularization-in-machine-learning) |
| 18 | [Why do we split data into train, validation, and test sets?](step-01-machine-learning-foundations/018-train-validation-test-split.md) | 14 min | [link](https://outcomeschool.com/blog/train-validation-test-split) |
| 19 | [How does Cross-Validation work?](step-01-machine-learning-foundations/019-cross-validation.md) | 17 min | [link](https://outcomeschool.com/blog/cross-validation) |
| 20 | [How does the Bias-Variance Tradeoff work?](step-01-machine-learning-foundations/020-bias-variance-tradeoff.md) | 17 min | [link](https://outcomeschool.com/blog/bias-variance-tradeoff) |
| 21 | [How do Decision Trees and Random Forests work?](step-01-machine-learning-foundations/021-decision-trees-and-random-forests.md) | 18 min | [link](https://outcomeschool.com/blog/decision-trees-and-random-forests) |
| 22 | [How does Gradient Boosting work?](step-01-machine-learning-foundations/022-gradient-boosting.md) | 17 min | [link](https://outcomeschool.com/blog/gradient-boosting) |
| 23 | [How does a Support Vector Machine (SVM) work?](step-01-machine-learning-foundations/023-support-vector-machine-svm.md) | 20 min | [link](https://outcomeschool.com/blog/support-vector-machine-svm) |
| 24 | [How does K-Means Clustering work?](step-01-machine-learning-foundations/024-k-means-clustering.md) | 16 min | [link](https://outcomeschool.com/blog/k-means-clustering) |
| 25 | [How does Hierarchical Clustering work?](step-01-machine-learning-foundations/025-hierarchical-clustering.md) | 8 min | [link](https://outcomeschool.com/blog/hierarchical-clustering) |
| 26 | [How does PCA work?](step-01-machine-learning-foundations/026-principal-component-analysis-pca.md) | 19 min | [link](https://outcomeschool.com/blog/principal-component-analysis-pca) |
| 27 | [How does t-SNE visualize high-dimensional data?](step-01-machine-learning-foundations/027-t-sne.md) | 13 min | [link](https://outcomeschool.com/blog/t-sne) |
| 28 | [How does Data Augmentation work?](step-01-machine-learning-foundations/028-data-augmentation.md) | 14 min | [link](https://outcomeschool.com/blog/data-augmentation) |
| 29 | [What is Reinforcement Learning?](step-01-machine-learning-foundations/029-reinforcement-learning.md) | 15 min | [link](https://outcomeschool.com/blog/reinforcement-learning) |
| 30 | [What is a Markov Decision Process (MDP)?](step-01-machine-learning-foundations/030-markov-decision-process-mdp.md) | 17 min | [link](https://outcomeschool.com/blog/markov-decision-process-mdp) |
| 31 | [What is Exploration vs Exploitation in Reinforcement Learning?](step-01-machine-learning-foundations/031-exploration-vs-exploitation.md) | 18 min | [link](https://outcomeschool.com/blog/exploration-vs-exploitation) |
| 32 | [What is a Value Function? Q-Learning Explained Step by Step](step-01-machine-learning-foundations/032-value-function-and-q-learning.md) | 17 min | [link](https://outcomeschool.com/blog/value-function-and-q-learning) |
| 33 | [What is Policy Gradient? The REINFORCE Algorithm Explained](step-01-machine-learning-foundations/033-policy-gradient-reinforce.md) | 18 min | [link](https://outcomeschool.com/blog/policy-gradient-reinforce) |
| 34 | [What is Actor-Critic in Reinforcement Learning? The Advantage Function Explained](step-01-machine-learning-foundations/034-actor-critic.md) | 17 min | [link](https://outcomeschool.com/blog/actor-critic) |
| 35 | [How does Self-Supervised Learning work?](step-01-machine-learning-foundations/035-self-supervised-learning.md) | 12 min | [link](https://outcomeschool.com/blog/self-supervised-learning) |
| 36 | [How does Semi-Supervised Learning work?](step-01-machine-learning-foundations/036-semi-supervised-learning.md) | 7 min | [link](https://outcomeschool.com/blog/semi-supervised-learning) |
| 37 | [How does Active Learning pick which data to label?](step-01-machine-learning-foundations/037-active-learning.md) | 15 min | [link](https://outcomeschool.com/blog/active-learning) |
| 38 | [How does domain adaptation work?](step-01-machine-learning-foundations/038-domain-adaptation.md) | 21 min | [link](https://outcomeschool.com/blog/domain-adaptation) |
| 39 | [What is Contrastive Learning?](step-01-machine-learning-foundations/039-contrastive-learning.md) | 15 min | [link](https://outcomeschool.com/blog/contrastive-learning) |
| 40 | [How does a Recommendation System work?](step-01-machine-learning-foundations/040-recommendation-system.md) | 21 min | [link](https://outcomeschool.com/blog/recommendation-system) |
| 41 | [How does learning to rank work?](step-01-machine-learning-foundations/041-learning-to-rank.md) | 15 min | [link](https://outcomeschool.com/blog/learning-to-rank) |
| 42 | [What is Explainable AI?](step-01-machine-learning-foundations/042-explainable-ai-xai.md) | 7 min | [link](https://outcomeschool.com/blog/explainable-ai-xai) |
| 43 | [How does Mechanistic Interpretability work?](step-01-machine-learning-foundations/043-mechanistic-interpretability.md) | 19 min | [link](https://outcomeschool.com/blog/mechanistic-interpretability) |
| 44 | [What are Sparse Autoencoders (SAEs)? How They Find Features Inside LLMs](step-01-machine-learning-foundations/044-sparse-autoencoder-sae.md) | 15 min | [link](https://outcomeschool.com/blog/sparse-autoencoder-sae) |

## Step 2: Deep Learning and Neural Networks

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 45 | [What is a Neural Network and How Does It Work?](step-02-deep-learning-and-neural-networks/045-neural-network.md) | 17 min | [link](https://outcomeschool.com/blog/neural-network) |
| 46 | [What is Bias in Artificial Neural Network?](step-02-deep-learning-and-neural-networks/046-bias-in-artificial-neural-network.md) | 3 min | [link](https://outcomeschool.com/blog/bias-in-artificial-neural-network) |
| 47 | [What is a Multilayer Perceptron (MLP) and How Does It Work?](step-02-deep-learning-and-neural-networks/047-multilayer-perceptron-mlp.md) | 17 min | [link](https://outcomeschool.com/blog/multilayer-perceptron-mlp) |
| 48 | [What are Activation Functions in Neural Networks? Sigmoid, Tanh, ReLU, and Softmax Explained](step-02-deep-learning-and-neural-networks/048-activation-functions.md) | 17 min | [link](https://outcomeschool.com/blog/activation-functions) |
| 49 | [What is the Softmax Function and How Does It Work?](step-02-deep-learning-and-neural-networks/049-softmax-function.md) | 15 min | [link](https://outcomeschool.com/blog/softmax-function) |
| 50 | [What are Logits in Machine Learning?](step-02-deep-learning-and-neural-networks/050-logits-in-machine-learning.md) | 15 min | [link](https://outcomeschool.com/blog/logits-in-machine-learning) |
| 51 | [How Does Matrix Multiplication Work in Neural Networks?](step-02-deep-learning-and-neural-networks/051-matrix-multiplication-in-neural-networks.md) | 19 min | [link](https://outcomeschool.com/blog/matrix-multiplication-in-neural-networks) |
| 52 | [How Does Gradient Descent Work?](step-02-deep-learning-and-neural-networks/052-math-behind-gradient-descent.md) | 15 min | [link](https://outcomeschool.com/blog/math-behind-gradient-descent) |
| 53 | [What are Epoch, Batch, Batch Size, and Iteration in Machine Learning?](step-02-deep-learning-and-neural-networks/053-epoch-batch-and-iteration.md) | 16 min | [link](https://outcomeschool.com/blog/epoch-batch-and-iteration) |
| 54 | [How Does Backpropagation Work? The Math Explained Step by Step](step-02-deep-learning-and-neural-networks/054-math-behind-backpropagation.md) | 16 min | [link](https://outcomeschool.com/blog/math-behind-backpropagation) |
| 55 | [What are Optimizers in Deep Learning? SGD, Momentum, RMSProp, and Adam Explained](step-02-deep-learning-and-neural-networks/055-optimizers-in-deep-learning.md) | 16 min | [link](https://outcomeschool.com/blog/optimizers-in-deep-learning) |
| 56 | [How do learning rate schedules and warmup work?](step-02-deep-learning-and-neural-networks/056-learning-rate-schedules-and-warmup.md) | 16 min | [link](https://outcomeschool.com/blog/learning-rate-schedules-and-warmup) |
| 57 | [Why do vanishing and exploding gradients happen?](step-02-deep-learning-and-neural-networks/057-vanishing-and-exploding-gradients.md) | 18 min | [link](https://outcomeschool.com/blog/vanishing-and-exploding-gradients) |
| 58 | [Why Do We Initialize Weights Randomly in Neural Networks?](step-02-deep-learning-and-neural-networks/058-random-weight-initialization.md) | 20 min | [link](https://outcomeschool.com/blog/random-weight-initialization) |
| 59 | [What is Entropy in Information Theory?](step-02-deep-learning-and-neural-networks/059-entropy-in-information-theory.md) | 8 min | [link](https://outcomeschool.com/blog/entropy-in-information-theory) |
| 60 | [What is Cross-Entropy Loss?](step-02-deep-learning-and-neural-networks/060-math-behind-cross-entropy-loss.md) | 17 min | [link](https://outcomeschool.com/blog/math-behind-cross-entropy-loss) |
| 61 | [What is KL Divergence? The Math Explained Step by Step](step-02-deep-learning-and-neural-networks/061-kl-divergence.md) | 16 min | [link](https://outcomeschool.com/blog/kl-divergence) |
| 62 | [What is Dropout in Neural Networks?](step-02-deep-learning-and-neural-networks/062-dropout-in-neural-networks.md) | 14 min | [link](https://outcomeschool.com/blog/dropout-in-neural-networks) |
| 63 | [How does early stopping work?](step-02-deep-learning-and-neural-networks/063-early-stopping.md) | 12 min | [link](https://outcomeschool.com/blog/early-stopping) |
| 64 | [Hyperparameter tuning](step-02-deep-learning-and-neural-networks/064-hyperparameter-tuning.md) | 16 min | [link](https://outcomeschool.com/blog/hyperparameter-tuning) |
| 65 | [What is neural architecture search?](step-02-deep-learning-and-neural-networks/065-neural-architecture-search-nas.md) | 13 min | [link](https://outcomeschool.com/blog/neural-architecture-search-nas) |
| 66 | [Batch Normalization vs Layer Normalization](step-02-deep-learning-and-neural-networks/066-batch-normalization-vs-layer-normalization.md) | 9 min | [link](https://outcomeschool.com/blog/batch-normalization-vs-layer-normalization) |
| 67 | [What is RMSNorm? Root Mean Square Layer Normalization Explained](step-02-deep-learning-and-neural-networks/067-rmsnorm-root-mean-square-layer-normalization.md) | 13 min | [link](https://outcomeschool.com/blog/rmsnorm-root-mean-square-layer-normalization) |
| 68 | [Convolutional Neural Networks](step-02-deep-learning-and-neural-networks/068-convolutional-neural-network-cnn.md) | 19 min | [link](https://outcomeschool.com/blog/convolutional-neural-network-cnn) |
| 69 | [How does Object Detection work?](step-02-deep-learning-and-neural-networks/069-object-detection.md) | 17 min | [link](https://outcomeschool.com/blog/object-detection) |
| 70 | [How does Semantic Segmentation work?](step-02-deep-learning-and-neural-networks/070-semantic-segmentation.md) | 14 min | [link](https://outcomeschool.com/blog/semantic-segmentation) |
| 71 | [How does a face recognition system work?](step-02-deep-learning-and-neural-networks/071-face-recognition.md) | 17 min | [link](https://outcomeschool.com/blog/face-recognition) |
| 72 | [How does human pose estimation work?](step-02-deep-learning-and-neural-networks/072-human-pose-estimation.md) | 16 min | [link](https://outcomeschool.com/blog/human-pose-estimation) |
| 73 | [What is a Recurrent Neural Network (RNN)?](step-02-deep-learning-and-neural-networks/073-recurrent-neural-network.md) | 4 min | [link](https://outcomeschool.com/blog/recurrent-neural-network) |
| 74 | [How do LSTM and GRU work?](step-02-deep-learning-and-neural-networks/074-lstm-and-gru.md) | 19 min | [link](https://outcomeschool.com/blog/lstm-and-gru) |
| 75 | [What is Teacher Forcing in Sequence Models?](step-02-deep-learning-and-neural-networks/075-teacher-forcing.md) | 7 min | [link](https://outcomeschool.com/blog/teacher-forcing) |
| 76 | [How does OCR with Deep Learning work?](step-02-deep-learning-and-neural-networks/076-optical-character-recognition-ocr.md) | 15 min | [link](https://outcomeschool.com/blog/optical-character-recognition-ocr) |
| 77 | [What is a graph neural network?](step-02-deep-learning-and-neural-networks/077-graph-neural-network-gnn.md) | 11 min | [link](https://outcomeschool.com/blog/graph-neural-network-gnn) |
| 78 | [How does PyTorch work?](step-02-deep-learning-and-neural-networks/078-how-does-pytorch-work.md) | 18 min | [link](https://outcomeschool.com/blog/how-does-pytorch-work) |
| 79 | [How does TensorFlow work?](step-02-deep-learning-and-neural-networks/079-how-does-the-machine-learning-library-tensorflow-work.md) | 9 min | [link](https://outcomeschool.com/blog/how-does-the-machine-learning-library-tensorflow-work) |

## Step 3: Generative AI and the Transformer Architecture

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 80 | [What is Generative AI?](step-03-generative-ai-and-the-transformer-architecture/080-what-is-generative-ai.md) | 14 min | [link](https://outcomeschool.com/blog/what-is-generative-ai) |
| 81 | [How does an LLM work?](step-03-generative-ai-and-the-transformer-architecture/081-large-language-model-llm.md) | 18 min | [link](https://outcomeschool.com/blog/large-language-model-llm) |
| 82 | [How does ChatGPT work in Simple Terms?](step-03-generative-ai-and-the-transformer-architecture/082-chatgpt.md) | 10 min | [link](https://outcomeschool.com/blog/chatgpt) |
| 83 | [Inside ChatGPT: What Happens After You Hit Enter](step-03-generative-ai-and-the-transformer-architecture/083-inside-chatgpt-what-happens-after.md) | 3 min | [link](https://outcomeschool.substack.com/p/inside-chatgpt-what-happens-after) |
| 84 | [What are Autoregressive Models?](step-03-generative-ai-and-the-transformer-architecture/084-autoregressive-models.md) | 20 min | [link](https://outcomeschool.com/blog/autoregressive-models) |
| 85 | [Tokenization in LLMs](step-03-generative-ai-and-the-transformer-architecture/085-tokenization-in-llms.md) | 18 min | [link](https://outcomeschool.com/blog/tokenization-in-llms) |
| 86 | [What is Byte Pair Encoding (BPE) in LLMs?](step-03-generative-ai-and-the-transformer-architecture/086-bpe-in-llms.md) | 12 min | [link](https://outcomeschool.com/blog/bpe-in-llms) |
| 87 | [What are Embeddings?](step-03-generative-ai-and-the-transformer-architecture/087-what-are-embeddings.md) | 19 min | [link](https://outcomeschool.com/blog/what-are-embeddings) |
| 88 | [Embeddings vs Vectors](step-03-generative-ai-and-the-transformer-architecture/088-embeddings-vs-vectors.md) | 11 min | [link](https://outcomeschool.com/blog/embeddings-vs-vectors) |
| 89 | [How does Word2Vec work?](step-03-generative-ai-and-the-transformer-architecture/089-word2vec.md) | 19 min | [link](https://outcomeschool.com/blog/word2vec) |
| 90 | [How do RNNs and Transformers differ?](step-03-generative-ai-and-the-transformer-architecture/090-how-do-rnns-and-transformers-differ.md) | 8 min | [link](https://outcomeschool.com/blog/how-do-rnns-and-transformers-differ) |
| 91 | [How Does the Transformer Architecture Work?](step-03-generative-ai-and-the-transformer-architecture/091-decoding-transformer-architecture.md) | 20 min | [link](https://outcomeschool.com/blog/decoding-transformer-architecture) |
| 92 | [Encoder vs Decoder in Transformers](step-03-generative-ai-and-the-transformer-architecture/092-encoder-vs-decoder-in-transformers.md) | 11 min | [link](https://outcomeschool.com/blog/encoder-vs-decoder-in-transformers) |
| 93 | [What is Self Attention in Transformers?](step-03-generative-ai-and-the-transformer-architecture/093-self-attention-in-transformers.md) | 14 min | [link](https://outcomeschool.com/blog/self-attention-in-transformers) |
| 94 | [How Does Attention Work? The Math Behind Q, K, and V](step-03-generative-ai-and-the-transformer-architecture/094-math-behind-attention-qkv.md) | 14 min | [link](https://outcomeschool.com/blog/math-behind-attention-qkv) |
| 95 | [Why Do We Scale Attention by √dₖ?](step-03-generative-ai-and-the-transformer-architecture/095-scaling-dot-product-attention.md) | 17 min | [link](https://outcomeschool.com/blog/scaling-dot-product-attention) |
| 96 | [What is Causal Masking in Attention?](step-03-generative-ai-and-the-transformer-architecture/096-causal-masking-in-attention.md) | 10 min | [link](https://outcomeschool.com/blog/causal-masking-in-attention) |
| 97 | [What is Multi-Head Attention in Transformers?](step-03-generative-ai-and-the-transformer-architecture/097-multi-head-attention-in-transformers.md) | 15 min | [link](https://outcomeschool.com/blog/multi-head-attention-in-transformers) |
| 98 | [What is Cross Attention in Transformers?](step-03-generative-ai-and-the-transformer-architecture/098-cross-attention-in-transformers.md) | 16 min | [link](https://outcomeschool.com/blog/cross-attention-in-transformers) |
| 99 | [Positional Embeddings in LLMs](step-03-generative-ai-and-the-transformer-architecture/099-positional-embeddings-in-llms.md) | 1 min | [link](https://outcomeschool.substack.com/p/positional-embeddings-in-llms) |
| 100 | [What is Positional Encoding in Transformers? Sinusoidal, Learned, RoPE, and ALiBi Explained](step-03-generative-ai-and-the-transformer-architecture/100-positional-encoding-in-transformers.md) | 15 min | [link](https://outcomeschool.com/blog/positional-encoding-in-transformers) |
| 101 | [What is RoPE (Rotary Position Embedding)? The Math Behind It](step-03-generative-ai-and-the-transformer-architecture/101-math-behind-rope-rotary-position-embedding.md) | 16 min | [link](https://outcomeschool.com/blog/math-behind-rope-rotary-position-embedding) |
| 102 | [How do LLMs extend their Context Window? Position Interpolation and YaRN Explained](step-03-generative-ai-and-the-transformer-architecture/102-context-window-extension.md) | 15 min | [link](https://outcomeschool.com/blog/context-window-extension) |
| 103 | [What is the Feed-Forward Network in LLMs?](step-03-generative-ai-and-the-transformer-architecture/103-feed-forward-networks-in-llms.md) | 21 min | [link](https://outcomeschool.com/blog/feed-forward-networks-in-llms) |
| 104 | [How does SwiGLU work?](step-03-generative-ai-and-the-transformer-architecture/104-swiglu.md) | 16 min | [link](https://outcomeschool.com/blog/swiglu) |

## Step 4: How LLMs Generate Text

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 105 | [How does Temperature control LLM output?](step-04-how-llms-generate-text/105-how-does-temperature-control-llm-output.md) | 17 min | [link](https://outcomeschool.com/blog/how-does-temperature-control-llm-output) |
| 106 | [How do Top-k and Top-p Sampling work?](step-04-how-llms-generate-text/106-how-do-top-k-and-top-p-sampling-work.md) | 19 min | [link](https://outcomeschool.com/blog/how-do-top-k-and-top-p-sampling-work) |
| 107 | [How do Greedy Decoding and Beam Search differ?](step-04-how-llms-generate-text/107-greedy-decoding-vs-beam-search.md) | 19 min | [link](https://outcomeschool.com/blog/greedy-decoding-vs-beam-search) |
| 108 | [What are Log Probabilities (Logprobs) in LLMs?](step-04-how-llms-generate-text/108-logprobs-in-llms.md) | 15 min | [link](https://outcomeschool.com/blog/logprobs-in-llms) |
| 109 | [Stop Tokens in LLMs](step-04-how-llms-generate-text/109-stop-tokens-in-llms.md) | 19 min | [link](https://outcomeschool.com/blog/stop-tokens-in-llms) |
| 110 | [How does Constrained Decoding work?](step-04-how-llms-generate-text/110-constrained-decoding.md) | 19 min | [link](https://outcomeschool.com/blog/constrained-decoding) |
| 111 | [What are Structured Outputs in LLMs and How Do They Work?](step-04-how-llms-generate-text/111-structured-outputs-in-llms.md) | 14 min | [link](https://outcomeschool.com/blog/structured-outputs-in-llms) |
| 112 | [How does Token Streaming work?](step-04-how-llms-generate-text/112-how-does-token-streaming-work.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-token-streaming-work) |
| 113 | [How does the Context Window work?](step-04-how-llms-generate-text/113-context-window.md) | 12 min | [link](https://outcomeschool.com/blog/context-window) |
| 114 | [What is the Lost in the Middle Problem in LLMs?](step-04-how-llms-generate-text/114-lost-in-the-middle-problem-in-llms.md) | 23 min | [link](https://outcomeschool.com/blog/lost-in-the-middle-problem-in-llms) |
| 115 | [Why Do LLMs Hallucinate? The Token-Level Explanation](step-04-how-llms-generate-text/115-why-do-llms-hallucinate-the-token-level-explanation.md) | 20 min | [link](https://outcomeschool.com/blog/why-do-llms-hallucinate-the-token-level-explanation) |

## Step 5: Modern LLM Architecture

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 116 | [What is Mixture of Experts (MoE)?](step-05-modern-llm-architecture/116-mixture-of-experts.md) | 16 min | [link](https://outcomeschool.com/blog/mixture-of-experts) |
| 117 | [What is Grouped Query Attention (GQA)?](step-05-modern-llm-architecture/117-grouped-query-attention.md) | 19 min | [link](https://outcomeschool.com/blog/grouped-query-attention) |
| 118 | [How does Multi-Head Latent Attention work?](step-05-modern-llm-architecture/118-multi-head-latent-attention-mla.md) | 17 min | [link](https://outcomeschool.com/blog/multi-head-latent-attention-mla) |
| 119 | [How does Sliding Window Attention work?](step-05-modern-llm-architecture/119-how-does-sliding-window-attention-work.md) | 14 min | [link](https://outcomeschool.com/blog/how-does-sliding-window-attention-work) |
| 120 | [How do Attention Sinks work?](step-05-modern-llm-architecture/120-how-do-attention-sinks-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-do-attention-sinks-work) |
| 121 | [How does Linear Attention work?](step-05-modern-llm-architecture/121-linear-attention.md) | 18 min | [link](https://outcomeschool.com/blog/linear-attention) |
| 122 | [How does Mamba work?](step-05-modern-llm-architecture/122-mamba.md) | 18 min | [link](https://outcomeschool.com/blog/mamba) |
| 123 | [What is a Looped Transformer and How Does It Work?](step-05-modern-llm-architecture/123-looped-transformer.md) | 18 min | [link](https://outcomeschool.com/blog/looped-transformer) |
| 124 | [What is Flash Attention and Why Is It So Fast?](step-05-modern-llm-architecture/124-decoding-flash-attention.md) | 25 min | [link](https://outcomeschool.com/blog/decoding-flash-attention) |
| 125 | [What is DeepSeek-V4 and How Does It Work? Architecture Explained](step-05-modern-llm-architecture/125-decoding-deepseek-v4.md) | 21 min | [link](https://outcomeschool.com/blog/decoding-deepseek-v4) |

## Step 6: Types of Language Models

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 126 | [What are Small Language Models (SLMs)?](step-06-types-of-language-models/126-small-language-models-slms.md) | 20 min | [link](https://outcomeschool.com/blog/small-language-models-slms) |
| 127 | [What are Large Reasoning Models (LRMs)?](step-06-types-of-language-models/127-large-reasoning-models.md) | 21 min | [link](https://outcomeschool.com/blog/large-reasoning-models) |
| 128 | [What is Test-Time Compute? How LLMs Think Longer to Get Better Answers](step-06-types-of-language-models/128-test-time-compute.md) | 15 min | [link](https://outcomeschool.com/blog/test-time-compute) |
| 129 | [What are Recursive Language Models (RLMs)?](step-06-types-of-language-models/129-recursive-language-models.md) | 13 min | [link](https://outcomeschool.com/blog/recursive-language-models) |
| 130 | [How do Diffusion Language Models (DLMs) work?](step-06-types-of-language-models/130-how-do-diffusion-language-models-dlms-work.md) | 19 min | [link](https://outcomeschool.com/blog/how-do-diffusion-language-models-dlms-work) |
| 131 | [Jev and System One Models Explained](step-06-types-of-language-models/131-jev-and-system-one-models-explained.md) | 20 min | [link](https://outcomeschool.com/blog/jev-and-system-one-models-explained) |
| 132 | [Open-Source LLM vs Closed LLM](step-06-types-of-language-models/132-open-source-llm-vs-closed-llm.md) | 11 min | [link](https://outcomeschool.com/blog/open-source-llm-vs-closed-llm) |

## Step 7: Training, Fine-Tuning, and Alignment

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 133 | [How does Pretraining work?](step-07-training-fine-tuning-and-alignment/133-llm-pretraining.md) | 16 min | [link](https://outcomeschool.com/blog/llm-pretraining) |
| 134 | [What are the Chinchilla scaling laws?](step-07-training-fine-tuning-and-alignment/134-chinchilla-scaling-laws.md) | 16 min | [link](https://outcomeschool.com/blog/chinchilla-scaling-laws) |
| 135 | [How does Model Collapse work?](step-07-training-fine-tuning-and-alignment/135-model-collapse.md) | 12 min | [link](https://outcomeschool.com/blog/model-collapse) |
| 136 | [How does Synthetic Data train LLMs?](step-07-training-fine-tuning-and-alignment/136-synthetic-data-for-llms.md) | 15 min | [link](https://outcomeschool.com/blog/synthetic-data-for-llms) |
| 137 | [How does Fine-Tuning work?](step-07-training-fine-tuning-and-alignment/137-how-does-fine-tuning-work.md) | 15 min | [link](https://outcomeschool.com/blog/how-does-fine-tuning-work) |
| 138 | [RAG vs Fine-Tuning](step-07-training-fine-tuning-and-alignment/138-rag-vs-fine-tuning.md) | 13 min | [link](https://outcomeschool.com/blog/rag-vs-fine-tuning) |
| 139 | [How does Instruction Tuning work?](step-07-training-fine-tuning-and-alignment/139-instruction-tuning.md) | 17 min | [link](https://outcomeschool.com/blog/instruction-tuning) |
| 140 | [What is LoRA (Low-Rank Adaptation)?](step-07-training-fine-tuning-and-alignment/140-lora-low-rank-adaptation-of-llms.md) | 14 min | [link](https://outcomeschool.com/blog/lora-low-rank-adaptation-of-llms) |
| 141 | [How does QLoRA fine-tune on one GPU?](step-07-training-fine-tuning-and-alignment/141-quantized-low-rank-adaptation-qlora.md) | 20 min | [link](https://outcomeschool.com/blog/quantized-low-rank-adaptation-qlora) |
| 142 | [How does Prefix Tuning work?](step-07-training-fine-tuning-and-alignment/142-how-does-prefix-tuning-work.md) | 25 min | [link](https://outcomeschool.com/blog/how-does-prefix-tuning-work) |
| 143 | [How does Knowledge Distillation work?](step-07-training-fine-tuning-and-alignment/143-how-does-knowledge-distillation-work.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-knowledge-distillation-work) |
| 144 | [How does Model Merging work?](step-07-training-fine-tuning-and-alignment/144-model-merging.md) | 18 min | [link](https://outcomeschool.com/blog/model-merging) |
| 145 | [What is Continual Learning in LLMs? Solving Catastrophic Forgetting](step-07-training-fine-tuning-and-alignment/145-continual-learning-in-llms.md) | 14 min | [link](https://outcomeschool.com/blog/continual-learning-in-llms) |
| 146 | [What is Deep RL from Human Preferences? The Paper That Started RLHF](step-07-training-fine-tuning-and-alignment/146-decoding-deep-rl-from-human-preferences.md) | 16 min | [link](https://outcomeschool.com/blog/decoding-deep-rl-from-human-preferences) |
| 147 | [What is InstructGPT? How GPT-3 Learned to Follow Instructions](step-07-training-fine-tuning-and-alignment/147-decoding-instructgpt.md) | 17 min | [link](https://outcomeschool.com/blog/decoding-instructgpt) |
| 148 | [What is RLHF? Reinforcement Learning from Human Feedback Explained](step-07-training-fine-tuning-and-alignment/148-reinforcement-learning-from-human-feedback-rlhf.md) | 21 min | [link](https://outcomeschool.com/blog/reinforcement-learning-from-human-feedback-rlhf) |
| 149 | [What is a Reward Model and How Is It Trained?](step-07-training-fine-tuning-and-alignment/149-reward-model.md) | 17 min | [link](https://outcomeschool.com/blog/reward-model) |
| 150 | [What is Reward Hacking in Reinforcement Learning and How Do We Prevent It?](step-07-training-fine-tuning-and-alignment/150-reward-hacking.md) | 16 min | [link](https://outcomeschool.com/blog/reward-hacking) |
| 151 | [What is RLAIF? Reinforcement Learning from AI Feedback Explained](step-07-training-fine-tuning-and-alignment/151-reinforcement-learning-from-ai-feedback-rlaif.md) | 15 min | [link](https://outcomeschool.com/blog/reinforcement-learning-from-ai-feedback-rlaif) |
| 152 | [What is Proximal Policy Optimization (PPO)?](step-07-training-fine-tuning-and-alignment/152-proximal-policy-optimization-ppo.md) | 13 min | [link](https://outcomeschool.com/blog/proximal-policy-optimization-ppo) |
| 153 | [What is Direct Preference Optimization (DPO)?](step-07-training-fine-tuning-and-alignment/153-direct-preference-optimization-dpo.md) | 15 min | [link](https://outcomeschool.com/blog/direct-preference-optimization-dpo) |
| 154 | [What is Group Relative Policy Optimization (GRPO)?](step-07-training-fine-tuning-and-alignment/154-group-relative-policy-optimization-grpo.md) | 17 min | [link](https://outcomeschool.com/blog/group-relative-policy-optimization-grpo) |
| 155 | [What is Reinforcement Learning with Verifiable Rewards (RLVR)?](step-07-training-fine-tuning-and-alignment/155-reinforcement-learning-with-verifiable-rewards-rlvr.md) | 15 min | [link](https://outcomeschool.com/blog/reinforcement-learning-with-verifiable-rewards-rlvr) |
| 156 | [How do Process Reward Models (PRMs) work?](step-07-training-fine-tuning-and-alignment/156-process-reward-model-prm.md) | 15 min | [link](https://outcomeschool.com/blog/process-reward-model-prm) |
| 157 | [What is AI alignment?](step-07-training-fine-tuning-and-alignment/157-ai-alignment.md) | 17 min | [link](https://outcomeschool.com/blog/ai-alignment) |

## Step 8: Prompt Engineering and Context Engineering

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 158 | [How does Prompt Engineering work?](step-08-prompt-engineering-and-context-engineering/158-prompt-engineering.md) | 13 min | [link](https://outcomeschool.com/blog/prompt-engineering) |
| 159 | [How does the System Prompt work?](step-08-prompt-engineering-and-context-engineering/159-system-prompt.md) | 15 min | [link](https://outcomeschool.com/blog/system-prompt) |
| 160 | [How does In-Context Learning work?](step-08-prompt-engineering-and-context-engineering/160-in-context-learning.md) | 12 min | [link](https://outcomeschool.com/blog/in-context-learning) |
| 161 | [How does Chain-of-Thought (CoT) Prompting work?](step-08-prompt-engineering-and-context-engineering/161-how-does-chain-of-thought-prompting-work.md) | 14 min | [link](https://outcomeschool.com/blog/how-does-chain-of-thought-prompting-work) |
| 162 | [How does Self-Consistency Prompting work?](step-08-prompt-engineering-and-context-engineering/162-self-consistency-prompting.md) | 14 min | [link](https://outcomeschool.com/blog/self-consistency-prompting) |
| 163 | [How does Tree of Thoughts work?](step-08-prompt-engineering-and-context-engineering/163-how-does-tree-of-thoughts-work.md) | 17 min | [link](https://outcomeschool.com/blog/how-does-tree-of-thoughts-work) |
| 164 | [How does Prompt Chaining work?](step-08-prompt-engineering-and-context-engineering/164-how-does-prompt-chaining-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-does-prompt-chaining-work) |
| 165 | [How does Prompt Caching work?](step-08-prompt-engineering-and-context-engineering/165-how-does-prompt-caching-work.md) | 19 min | [link](https://outcomeschool.com/blog/how-does-prompt-caching-work) |
| 166 | [What is Context Engineering?](step-08-prompt-engineering-and-context-engineering/166-context-engineering.md) | 21 min | [link](https://outcomeschool.com/blog/context-engineering) |
| 167 | [Prompt Engineering vs Context Engineering](step-08-prompt-engineering-and-context-engineering/167-prompt-engineering-vs-context-engineering.md) | 12 min | [link](https://outcomeschool.com/blog/prompt-engineering-vs-context-engineering) |
| 168 | [How does Context Compaction work?](step-08-prompt-engineering-and-context-engineering/168-how-does-context-compaction-work.md) | 17 min | [link](https://outcomeschool.com/blog/how-does-context-compaction-work) |

## Step 9: Vector Search and Retrieval-Augmented Generation (RAG)

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 169 | [How does an embedding model work?](step-09-vector-search-and-retrieval-augmented-generation-rag/169-embedding-model.md) | 17 min | [link](https://outcomeschool.com/blog/embedding-model) |
| 170 | [How does Matryoshka Representation Learning work?](step-09-vector-search-and-retrieval-augmented-generation-rag/170-matryoshka-representation-learning.md) | 13 min | [link](https://outcomeschool.com/blog/matryoshka-representation-learning) |
| 171 | [How does Cosine Similarity work?](step-09-vector-search-and-retrieval-augmented-generation-rag/171-cosine-similarity.md) | 14 min | [link](https://outcomeschool.com/blog/cosine-similarity) |
| 172 | [How does a Vector Database work?](step-09-vector-search-and-retrieval-augmented-generation-rag/172-how-does-a-vector-database-work.md) | 31 min | [link](https://outcomeschool.com/blog/how-does-a-vector-database-work) |
| 173 | [Vector Database vs Relational Database](step-09-vector-search-and-retrieval-augmented-generation-rag/173-vector-database-vs-relational-database.md) | 12 min | [link](https://outcomeschool.com/blog/vector-database-vs-relational-database) |
| 174 | [How does Approximate Nearest Neighbor (ANN) Search work?](step-09-vector-search-and-retrieval-augmented-generation-rag/174-how-does-approximate-nearest-neighbor-ann-search-work.md) | 22 min | [link](https://outcomeschool.com/blog/how-does-approximate-nearest-neighbor-ann-search-work) |
| 175 | [How does HNSW work?](step-09-vector-search-and-retrieval-augmented-generation-rag/175-hierarchical-navigable-small-world-hnsw.md) | 16 min | [link](https://outcomeschool.com/blog/hierarchical-navigable-small-world-hnsw) |
| 176 | [How does Product Quantization work?](step-09-vector-search-and-retrieval-augmented-generation-rag/176-product-quantization.md) | 20 min | [link](https://outcomeschool.com/blog/product-quantization) |
| 177 | [How does Semantic Search work?](step-09-vector-search-and-retrieval-augmented-generation-rag/177-how-does-semantic-search-work.md) | 21 min | [link](https://outcomeschool.com/blog/how-does-semantic-search-work) |
| 178 | [How does an Inverted Index work?](step-09-vector-search-and-retrieval-augmented-generation-rag/178-inverted-index.md) | 17 min | [link](https://outcomeschool.com/blog/inverted-index) |
| 179 | [How does BM25 work?](step-09-vector-search-and-retrieval-augmented-generation-rag/179-bm25.md) | 16 min | [link](https://outcomeschool.com/blog/bm25) |
| 180 | [How do sparse and dense embeddings differ?](step-09-vector-search-and-retrieval-augmented-generation-rag/180-sparse-vs-dense-embeddings.md) | 21 min | [link](https://outcomeschool.com/blog/sparse-vs-dense-embeddings) |
| 181 | [How does Hybrid Search work?](step-09-vector-search-and-retrieval-augmented-generation-rag/181-how-does-hybrid-search-work.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-hybrid-search-work) |
| 182 | [How does a Reranker work?](step-09-vector-search-and-retrieval-augmented-generation-rag/182-how-does-a-reranker-work.md) | 23 min | [link](https://outcomeschool.com/blog/how-does-a-reranker-work) |
| 183 | [What is ColBERT? Late Interaction Retrieval Explained](step-09-vector-search-and-retrieval-augmented-generation-rag/183-decoding-colbert.md) | 19 min | [link](https://outcomeschool.com/blog/decoding-colbert) |
| 184 | [How does RAG work?](step-09-vector-search-and-retrieval-augmented-generation-rag/184-retrieval-augmented-generation-rag.md) | 14 min | [link](https://outcomeschool.com/blog/retrieval-augmented-generation-rag) |
| 185 | [How to Chunk Documents for RAG? Chunking Strategies Explained](step-09-vector-search-and-retrieval-augmented-generation-rag/185-chunking-strategies-for-rag.md) | 31 min | [link](https://outcomeschool.com/blog/chunking-strategies-for-rag) |
| 186 | [How does Contextual Retrieval work?](step-09-vector-search-and-retrieval-augmented-generation-rag/186-how-does-contextual-retrieval-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-does-contextual-retrieval-work) |
| 187 | [How does HyDE work in RAG?](step-09-vector-search-and-retrieval-augmented-generation-rag/187-how-does-hyde-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-does-hyde-work) |
| 188 | [How do Query Rewriting and Multi-Query Retrieval work?](step-09-vector-search-and-retrieval-augmented-generation-rag/188-how-do-query-rewriting-and-multi-query-retrieval-work.md) | 15 min | [link](https://outcomeschool.com/blog/how-do-query-rewriting-and-multi-query-retrieval-work) |
| 189 | [How does an Embedding Cache work?](step-09-vector-search-and-retrieval-augmented-generation-rag/189-how-does-an-embedding-cache-work.md) | 21 min | [link](https://outcomeschool.com/blog/how-does-an-embedding-cache-work) |
| 190 | [How does Semantic Caching work?](step-09-vector-search-and-retrieval-augmented-generation-rag/190-how-does-semantic-caching-work.md) | 15 min | [link](https://outcomeschool.com/blog/how-does-semantic-caching-work) |
| 191 | [RAG vs CAG](step-09-vector-search-and-retrieval-augmented-generation-rag/191-rag-vs-cag.md) | 12 min | [link](https://outcomeschool.com/blog/rag-vs-cag) |
| 192 | [What is Agentic RAG?](step-09-vector-search-and-retrieval-augmented-generation-rag/192-agentic-rag.md) | 15 min | [link](https://outcomeschool.com/blog/agentic-rag) |
| 193 | [What is GraphRAG? How Knowledge Graphs Improve RAG](step-09-vector-search-and-retrieval-augmented-generation-rag/193-graphrag.md) | 14 min | [link](https://outcomeschool.com/blog/graphrag) |
| 194 | [What is Vectorless RAG? RAG Without Embeddings or a Vector Database](step-09-vector-search-and-retrieval-augmented-generation-rag/194-vectorless-rag.md) | 21 min | [link](https://outcomeschool.com/blog/vectorless-rag) |
| 195 | [How does Text-to-SQL work with LLMs?](step-09-vector-search-and-retrieval-augmented-generation-rag/195-text-to-sql.md) | 15 min | [link](https://outcomeschool.com/blog/text-to-sql) |

## Step 10: AI Agents and Agentic Systems

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 196 | [What is an AI Agent? How It Works](step-10-ai-agents-and-agentic-systems/196-ai-agent.md) | 22 min | [link](https://outcomeschool.com/blog/ai-agent) |
| 197 | [What is Agentic AI? Agentic AI vs Generative AI Explained](step-10-ai-agents-and-agentic-systems/197-agentic-ai-vs-generative-ai.md) | 13 min | [link](https://outcomeschool.com/blog/agentic-ai-vs-generative-ai) |
| 198 | [LLM vs AI Agent](step-10-ai-agents-and-agentic-systems/198-llm-vs-ai-agent.md) | 13 min | [link](https://outcomeschool.com/blog/llm-vs-ai-agent) |
| 199 | [AI Agent vs Chatbot](step-10-ai-agents-and-agentic-systems/199-ai-agent-vs-chatbot.md) | 13 min | [link](https://outcomeschool.com/blog/ai-agent-vs-chatbot) |
| 200 | [AI Agent vs Agentic AI](step-10-ai-agents-and-agentic-systems/200-ai-agent-vs-agentic-ai.md) | 12 min | [link](https://outcomeschool.com/blog/ai-agent-vs-agentic-ai) |
| 201 | [What is an Agentic Workflow? AI Agent vs Workflow Explained](step-10-ai-agents-and-agentic-systems/201-agentic-workflow.md) | 11 min | [link](https://outcomeschool.com/blog/agentic-workflow) |
| 202 | [How does Function Calling work in LLMs?](step-10-ai-agents-and-agentic-systems/202-how-does-function-calling-work-in-llms.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-function-calling-work-in-llms) |
| 203 | [What is an AI Agent Loop?](step-10-ai-agents-and-agentic-systems/203-ai-agent-loop.md) | 20 min | [link](https://outcomeschool.com/blog/ai-agent-loop) |
| 204 | [What is a ReAct Agent?](step-10-ai-agents-and-agentic-systems/204-react-agent.md) | 19 min | [link](https://outcomeschool.com/blog/react-agent) |
| 205 | [What is a Plan-and-Execute Agent?](step-10-ai-agents-and-agentic-systems/205-plan-and-execute-agent.md) | 15 min | [link](https://outcomeschool.com/blog/plan-and-execute-agent) |
| 206 | [What is a Reflection Agent?](step-10-ai-agents-and-agentic-systems/206-reflection-agent.md) | 17 min | [link](https://outcomeschool.com/blog/reflection-agent) |
| 207 | [How does AI Agent Memory work?](step-10-ai-agents-and-agentic-systems/207-ai-agent-memory.md) | 17 min | [link](https://outcomeschool.com/blog/ai-agent-memory) |
| 208 | [How does ChatGPT remember you?](step-10-ai-agents-and-agentic-systems/208-how-does-chatgpt-remember-you.md) | 15 min | [link](https://outcomeschool.com/blog/how-does-chatgpt-remember-you) |
| 209 | [What is MCP (Model Context Protocol)?](step-10-ai-agents-and-agentic-systems/209-what-is-mcp-model-context-protocol.md) | 16 min | [link](https://outcomeschool.com/blog/what-is-mcp-model-context-protocol) |
| 210 | [MCP vs API](step-10-ai-agents-and-agentic-systems/210-mcp-vs-api.md) | 16 min | [link](https://outcomeschool.com/blog/mcp-vs-api) |
| 211 | [What is an MCP Server and How Do You Build One?](step-10-ai-agents-and-agentic-systems/211-mcp-server.md) | 12 min | [link](https://outcomeschool.com/blog/mcp-server) |
| 212 | [MCP vs CLI](step-10-ai-agents-and-agentic-systems/212-mcp-vs-cli.md) | 13 min | [link](https://outcomeschool.com/blog/mcp-vs-cli) |
| 213 | [What are Agent Skills?](step-10-ai-agents-and-agentic-systems/213-what-are-agent-skills.md) | 20 min | [link](https://outcomeschool.com/blog/what-are-agent-skills) |
| 214 | [MCP vs Agent Skills](step-10-ai-agents-and-agentic-systems/214-mcp-vs-agent-skills.md) | 12 min | [link](https://outcomeschool.com/blog/mcp-vs-agent-skills) |
| 215 | [What is OKF (Open Knowledge Format)?](step-10-ai-agents-and-agentic-systems/215-what-is-okf-open-knowledge-format.md) | 21 min | [link](https://outcomeschool.com/blog/what-is-okf-open-knowledge-format) |
| 216 | [What are Multi-Agent Systems?](step-10-ai-agents-and-agentic-systems/216-multi-agent-systems.md) | 20 min | [link](https://outcomeschool.com/blog/multi-agent-systems) |
| 217 | [What are AI SubAgents?](step-10-ai-agents-and-agentic-systems/217-ai-subagents.md) | 9 min | [link](https://outcomeschool.com/blog/ai-subagents) |
| 218 | [How AI Agents Communicate](step-10-ai-agents-and-agentic-systems/218-how-ai-agents-communicate.md) | 19 min | [link](https://outcomeschool.com/blog/how-ai-agents-communicate) |
| 219 | [How does the Agent-to-Agent (A2A) Protocol work?](step-10-ai-agents-and-agentic-systems/219-agent-to-agent-protocol-a2a.md) | 16 min | [link](https://outcomeschool.com/blog/agent-to-agent-protocol-a2a) |
| 220 | [MCP vs A2A](step-10-ai-agents-and-agentic-systems/220-mcp-vs-a2a.md) | 13 min | [link](https://outcomeschool.com/blog/mcp-vs-a2a) |
| 221 | [What is AI Orchestration?](step-10-ai-agents-and-agentic-systems/221-ai-orchestration.md) | 18 min | [link](https://outcomeschool.com/blog/ai-orchestration) |
| 222 | [What is Sakana Fugu? The Technical Report Explained](step-10-ai-agents-and-agentic-systems/222-decoding-sakana-fugu.md) | 33 min | [link](https://outcomeschool.com/blog/decoding-sakana-fugu) |
| 223 | [How do Computer-Use Agents work?](step-10-ai-agents-and-agentic-systems/223-how-do-computer-use-agents-work.md) | 17 min | [link](https://outcomeschool.com/blog/how-do-computer-use-agents-work) |
| 224 | [How do Browser Agents work?](step-10-ai-agents-and-agentic-systems/224-how-do-browser-agents-work.md) | 14 min | [link](https://outcomeschool.com/blog/how-do-browser-agents-work) |
| 225 | [How does a deep research agent work?](step-10-ai-agents-and-agentic-systems/225-deep-research-agent.md) | 14 min | [link](https://outcomeschool.com/blog/deep-research-agent) |
| 226 | [How do Human-in-the-Loop agents work?](step-10-ai-agents-and-agentic-systems/226-human-in-the-loop-agents.md) | 13 min | [link](https://outcomeschool.com/blog/human-in-the-loop-agents) |

## Step 11: Agentic Engineering and Agent Frameworks

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 227 | [What is Harness Engineering?](step-11-agentic-engineering-and-agent-frameworks/227-harness-engineering-in-ai.md) | 12 min | [link](https://outcomeschool.com/blog/harness-engineering-in-ai) |
| 228 | [What is Loop Engineering?](step-11-agentic-engineering-and-agent-frameworks/228-what-is-loop-engineering.md) | 21 min | [link](https://outcomeschool.com/blog/what-is-loop-engineering) |
| 229 | [What is Graph Engineering?](step-11-agentic-engineering-and-agent-frameworks/229-what-is-graph-engineering.md) | 27 min | [link](https://outcomeschool.com/blog/what-is-graph-engineering) |
| 230 | [AI Is Only as Good as Our Definition of Done](step-11-agentic-engineering-and-agent-frameworks/230-ai-is-only-as-good-as-our-definition-of-done.md) | 11 min | [link](https://outcomeschool.com/blog/ai-is-only-as-good-as-our-definition-of-done) |
| 231 | [What is Spec-Driven Development (SDD) with AI?](step-11-agentic-engineering-and-agent-frameworks/231-spec-driven-development-sdd.md) | 15 min | [link](https://outcomeschool.com/blog/spec-driven-development-sdd) |
| 232 | [How does LangChain work?](step-11-agentic-engineering-and-agent-frameworks/232-how-does-langchain-work.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-langchain-work) |
| 233 | [How does LangGraph work?](step-11-agentic-engineering-and-agent-frameworks/233-how-does-langgraph-work.md) | 22 min | [link](https://outcomeschool.com/blog/how-does-langgraph-work) |
| 234 | [LangChain vs LangGraph vs LangSmith](step-11-agentic-engineering-and-agent-frameworks/234-langchain-vs-langgraph-vs-langsmith.md) | 14 min | [link](https://outcomeschool.com/blog/langchain-vs-langgraph-vs-langsmith) |
| 235 | [What is Durable Execution for AI Agents?](step-11-agentic-engineering-and-agent-frameworks/235-durable-execution-for-ai-agents.md) | 15 min | [link](https://outcomeschool.com/blog/durable-execution-for-ai-agents) |
| 236 | [How does Claude Code work?](step-11-agentic-engineering-and-agent-frameworks/236-how-does-claude-code-work.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-claude-code-work) |
| 237 | [How does Cursor work?](step-11-agentic-engineering-and-agent-frameworks/237-how-does-cursor-work.md) | 18 min | [link](https://outcomeschool.com/blog/how-does-cursor-work) |

## Step 12: LLM Inference Engineering

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 238 | [LLM Inference Optimization](step-12-llm-inference-engineering/238-llm-inference-optimization.md) | 13 min | [link](https://outcomeschool.com/blog/llm-inference-optimization) |
| 239 | [Prefill vs Decode: LLM Inference Optimization](step-12-llm-inference-engineering/239-prefill-vs-decode-llm-inference-optimization.md) | 35 min | [link](https://outcomeschool.com/blog/prefill-vs-decode-llm-inference-optimization) |
| 240 | [What is Prefill-Decode Disaggregation in LLM Inference?](step-12-llm-inference-engineering/240-prefill-decode-disaggregation.md) | 22 min | [link](https://outcomeschool.com/blog/prefill-decode-disaggregation) |
| 241 | [What is KV Cache in LLMs?](step-12-llm-inference-engineering/241-kv-cache-in-llms.md) | 12 min | [link](https://outcomeschool.com/blog/kv-cache-in-llms) |
| 242 | [What is KV Cache Compression?](step-12-llm-inference-engineering/242-kv-cache-compression.md) | 21 min | [link](https://outcomeschool.com/blog/kv-cache-compression) |
| 243 | [How does an LLM use GPU memory?](step-12-llm-inference-engineering/243-llm-gpu-memory.md) | 14 min | [link](https://outcomeschool.com/blog/llm-gpu-memory) |
| 244 | [How Much GPU Memory Does a 70B Model Need?](step-12-llm-inference-engineering/244-gpu-memory-for-70b-model.md) | 12 min | [link](https://outcomeschool.com/blog/gpu-memory-for-70b-model) |
| 245 | [What is Paged Attention in LLMs?](step-12-llm-inference-engineering/245-paged-attention-in-llms.md) | 12 min | [link](https://outcomeschool.com/blog/paged-attention-in-llms) |
| 246 | [What is Continuous Batching in LLMs?](step-12-llm-inference-engineering/246-continuous-batching-in-llms.md) | 20 min | [link](https://outcomeschool.com/blog/continuous-batching-in-llms) |
| 247 | [What is Speculative Decoding?](step-12-llm-inference-engineering/247-speculative-decoding.md) | 20 min | [link](https://outcomeschool.com/blog/speculative-decoding) |
| 248 | [What is N-gram Speculation in LLMs?](step-12-llm-inference-engineering/248-n-gram-speculation-in-llms.md) | 20 min | [link](https://outcomeschool.com/blog/n-gram-speculation-in-llms) |
| 249 | [What is Medusa? Multi-Head Speculative Decoding Explained](step-12-llm-inference-engineering/249-decoding-medusa.md) | 11 min | [link](https://outcomeschool.com/blog/decoding-medusa) |
| 250 | [What is EAGLE? Feature-Level Speculative Decoding Explained](step-12-llm-inference-engineering/250-decoding-eagle.md) | 9 min | [link](https://outcomeschool.com/blog/decoding-eagle) |
| 251 | [Multi-Token Prediction (MTP)](step-12-llm-inference-engineering/251-multi-token-prediction-mtp.md) | 15 min | [link](https://outcomeschool.com/blog/multi-token-prediction-mtp) |
| 252 | [How does Model Quantization work?](step-12-llm-inference-engineering/252-how-does-model-quantization-work.md) | 22 min | [link](https://outcomeschool.com/blog/how-does-model-quantization-work) |
| 253 | [How does Model Pruning work?](step-12-llm-inference-engineering/253-model-pruning.md) | 14 min | [link](https://outcomeschool.com/blog/model-pruning) |
| 254 | [How does GGUF work?](step-12-llm-inference-engineering/254-how-does-gguf-work.md) | 21 min | [link](https://outcomeschool.com/blog/how-does-gguf-work) |
| 255 | [Q4 vs Q5 vs Q8: Which Quantization Should You Use?](step-12-llm-inference-engineering/255-q4-vs-q5-vs-q8-quantization.md) | 12 min | [link](https://outcomeschool.com/blog/q4-vs-q5-vs-q8-quantization) |
| 256 | [How does llama.cpp run LLMs on everyday hardware?](step-12-llm-inference-engineering/256-how-does-llama-cpp-run-llms-on-everyday-hardware.md) | 19 min | [link](https://outcomeschool.com/blog/how-does-llama-cpp-run-llms-on-everyday-hardware) |
| 257 | [How does Ollama work?](step-12-llm-inference-engineering/257-how-does-ollama-work.md) | 18 min | [link](https://outcomeschool.com/blog/how-does-ollama-work) |
| 258 | [How does vLLM work?](step-12-llm-inference-engineering/258-how-does-vllm-work.md) | 22 min | [link](https://outcomeschool.com/blog/how-does-vllm-work) |
| 259 | [How Many Users Can One GPU Serve with vLLM?](step-12-llm-inference-engineering/259-vllm-concurrent-users.md) | 13 min | [link](https://outcomeschool.com/blog/vllm-concurrent-users) |
| 260 | [How Do You Fix CUDA Out of Memory in vLLM?](step-12-llm-inference-engineering/260-cuda-out-of-memory-in-vllm.md) | 13 min | [link](https://outcomeschool.com/blog/cuda-out-of-memory-in-vllm) |
| 261 | [How does SGLang work?](step-12-llm-inference-engineering/261-how-does-sglang-work.md) | 25 min | [link](https://outcomeschool.com/blog/how-does-sglang-work) |
| 262 | [How does TensorRT-LLM work?](step-12-llm-inference-engineering/262-how-does-tensorrt-llm-work.md) | 47 min | [link](https://outcomeschool.com/blog/how-does-tensorrt-llm-work) |

## Step 13: Evaluation and Observability

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 263 | [What is LLM Evaluation? Metrics, Benchmarks, and Methods Explained](step-13-evaluation-and-observability/263-llm-evaluation.md) | 20 min | [link](https://outcomeschool.com/blog/llm-evaluation) |
| 264 | [What is perplexity in a language model?](step-13-evaluation-and-observability/264-perplexity-in-language-models.md) | 9 min | [link](https://outcomeschool.com/blog/perplexity-in-language-models) |
| 265 | [What is LLM as a Judge?](step-13-evaluation-and-observability/265-llm-as-a-judge.md) | 20 min | [link](https://outcomeschool.com/blog/llm-as-a-judge) |
| 266 | [How do you evaluate a RAG system?](step-13-evaluation-and-observability/266-rag-evaluation.md) | 16 min | [link](https://outcomeschool.com/blog/rag-evaluation) |
| 267 | [How to Evaluate AI Agents? Metrics, Methods, and Best Practices](step-13-evaluation-and-observability/267-ai-agent-evaluation.md) | 22 min | [link](https://outcomeschool.com/blog/ai-agent-evaluation) |
| 268 | [What is AI Agent Observability? Traces, Spans, and Metrics Explained](step-13-evaluation-and-observability/268-ai-agent-observability.md) | 21 min | [link](https://outcomeschool.com/blog/ai-agent-observability) |

## Step 14: AI Safety and Security

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 269 | [How do LLM Guardrails work?](step-14-ai-safety-and-security/269-how-do-llm-guardrails-work.md) | 14 min | [link](https://outcomeschool.com/blog/how-do-llm-guardrails-work) |
| 270 | [What is Prompt Injection in LLMs and How Do We Defend Against It?](step-14-ai-safety-and-security/270-prompt-injection-in-llms.md) | 34 min | [link](https://outcomeschool.com/blog/prompt-injection-in-llms) |
| 271 | [What is jailbreaking in LLMs?](step-14-ai-safety-and-security/271-jailbreaking-in-llms.md) | 18 min | [link](https://outcomeschool.com/blog/jailbreaking-in-llms) |
| 272 | [How do we secure AI Agents? Tool Poisoning, Sandboxing, and Least Privilege Explained](step-14-ai-safety-and-security/272-ai-agent-security.md) | 17 min | [link](https://outcomeschool.com/blog/ai-agent-security) |
| 273 | [What is data poisoning in AI?](step-14-ai-safety-and-security/273-data-poisoning.md) | 16 min | [link](https://outcomeschool.com/blog/data-poisoning) |
| 274 | [How does LLM Watermarking work?](step-14-ai-safety-and-security/274-how-does-llm-watermarking-work.md) | 24 min | [link](https://outcomeschool.com/blog/how-does-llm-watermarking-work) |

## Step 15: Multimodal AI and Generative Models

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 275 | [What is Multimodal AI?](step-15-multimodal-ai-and-generative-models/275-multimodal-ai.md) | 15 min | [link](https://outcomeschool.com/blog/multimodal-ai) |
| 276 | [What is a Vision Transformer (ViT)?](step-15-multimodal-ai-and-generative-models/276-decoding-vision-transformer-vit.md) | 15 min | [link](https://outcomeschool.com/blog/decoding-vision-transformer-vit) |
| 277 | [How do Image Embeddings work?](step-15-multimodal-ai-and-generative-models/277-how-do-image-embeddings-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-do-image-embeddings-work) |
| 278 | [How does CLIP work? Connecting Images and Text](step-15-multimodal-ai-and-generative-models/278-contrastive-language-image-pretraining-clip.md) | 14 min | [link](https://outcomeschool.com/blog/contrastive-language-image-pretraining-clip) |
| 279 | [How does a Vision-Language Model (VLM) work?](step-15-multimodal-ai-and-generative-models/279-vision-language-model-vlm.md) | 16 min | [link](https://outcomeschool.com/blog/vision-language-model-vlm) |
| 280 | [What are Vision-Language-Action (VLA) Models and How Do They Work?](step-15-multimodal-ai-and-generative-models/280-vision-language-action-model-vla.md) | 15 min | [link](https://outcomeschool.com/blog/vision-language-action-model-vla) |
| 281 | [What are Diffusion Models and How Do They Generate Images?](step-15-multimodal-ai-and-generative-models/281-diffusion-models.md) | 18 min | [link](https://outcomeschool.com/blog/diffusion-models) |
| 282 | [How does flow matching train a generative model?](step-15-multimodal-ai-and-generative-models/282-flow-matching.md) | 17 min | [link](https://outcomeschool.com/blog/flow-matching) |
| 283 | [How does text-to-video generation work?](step-15-multimodal-ai-and-generative-models/283-text-to-video-generation.md) | 17 min | [link](https://outcomeschool.com/blog/text-to-video-generation) |
| 284 | [What are Generative Adversarial Networks (GANs)?](step-15-multimodal-ai-and-generative-models/284-generative-adversarial-networks.md) | 18 min | [link](https://outcomeschool.com/blog/generative-adversarial-networks) |
| 285 | [What are Variational Autoencoders (VAEs)?](step-15-multimodal-ai-and-generative-models/285-variational-autoencoders.md) | 19 min | [link](https://outcomeschool.com/blog/variational-autoencoders) |
| 286 | [How does Super-Resolution work?](step-15-multimodal-ai-and-generative-models/286-super-resolution.md) | 12 min | [link](https://outcomeschool.com/blog/super-resolution) |
| 287 | [How does NeRF (Neural Radiance Fields) work?](step-15-multimodal-ai-and-generative-models/287-neural-radiance-fields-nerf.md) | 17 min | [link](https://outcomeschool.com/blog/neural-radiance-fields-nerf) |
| 288 | [How does deepfake detection spot AI-generated video?](step-15-multimodal-ai-and-generative-models/288-deepfake-detection.md) | 16 min | [link](https://outcomeschool.com/blog/deepfake-detection) |

## Step 16: AI Infrastructure, Deployment, and System Design

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 289 | [How does a GPU work for Deep Learning?](step-16-ai-infrastructure-deployment-and-system-design/289-how-does-a-gpu-work-for-deep-learning.md) | 24 min | [link](https://outcomeschool.com/blog/how-does-a-gpu-work-for-deep-learning) |
| 290 | [How do CUDA Kernels work?](step-16-ai-infrastructure-deployment-and-system-design/290-how-do-cuda-kernels-work.md) | 23 min | [link](https://outcomeschool.com/blog/how-do-cuda-kernels-work) |
| 291 | [How does a Google TPU work?](step-16-ai-infrastructure-deployment-and-system-design/291-how-does-a-google-tpu-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-does-a-google-tpu-work) |
| 292 | [How does an LPU work?](step-16-ai-infrastructure-deployment-and-system-design/292-how-does-an-lpu-work.md) | 26 min | [link](https://outcomeschool.com/blog/how-does-an-lpu-work) |
| 293 | [How does an NPU work?](step-16-ai-infrastructure-deployment-and-system-design/293-neural-processing-unit-npu.md) | 16 min | [link](https://outcomeschool.com/blog/neural-processing-unit-npu) |
| 294 | [How does distributed training work?](step-16-ai-infrastructure-deployment-and-system-design/294-distributed-training.md) | 19 min | [link](https://outcomeschool.com/blog/distributed-training) |
| 295 | [How does Mixed Precision Training work?](step-16-ai-infrastructure-deployment-and-system-design/295-mixed-precision-training.md) | 16 min | [link](https://outcomeschool.com/blog/mixed-precision-training) |
| 296 | [How does Gradient Checkpointing trade compute for memory?](step-16-ai-infrastructure-deployment-and-system-design/296-gradient-checkpointing.md) | 14 min | [link](https://outcomeschool.com/blog/gradient-checkpointing) |
| 297 | [Cloud vs On-device Model Deployment](step-16-ai-infrastructure-deployment-and-system-design/297-cloud-vs-on-device-model-deployment.md) | 29 min | [link](https://outcomeschool.com/blog/cloud-vs-on-device-model-deployment) |
| 298 | [How does Federated Learning train without raw data?](step-16-ai-infrastructure-deployment-and-system-design/298-federated-learning.md) | 13 min | [link](https://outcomeschool.com/blog/federated-learning) |
| 299 | [How does Model Serving work?](step-16-ai-infrastructure-deployment-and-system-design/299-model-serving.md) | 17 min | [link](https://outcomeschool.com/blog/model-serving) |
| 300 | [How does a Model Registry work?](step-16-ai-infrastructure-deployment-and-system-design/300-model-registry.md) | 15 min | [link](https://outcomeschool.com/blog/model-registry) |
| 301 | [How does a feature store work?](step-16-ai-infrastructure-deployment-and-system-design/301-feature-store.md) | 15 min | [link](https://outcomeschool.com/blog/feature-store) |
| 302 | [How do data drift and concept drift differ?](step-16-ai-infrastructure-deployment-and-system-design/302-data-drift-vs-concept-drift.md) | 12 min | [link](https://outcomeschool.com/blog/data-drift-vs-concept-drift) |
| 303 | [How does shadow deployment work?](step-16-ai-infrastructure-deployment-and-system-design/303-shadow-deployment.md) | 12 min | [link](https://outcomeschool.com/blog/shadow-deployment) |
| 304 | [How do LLMOps and MLOps differ?](step-16-ai-infrastructure-deployment-and-system-design/304-llmops-vs-mlops.md) | 15 min | [link](https://outcomeschool.com/blog/llmops-vs-mlops) |
| 305 | [What is LLM Routing? How to Send Each Query to the Right LLM](step-16-ai-infrastructure-deployment-and-system-design/305-llm-routing.md) | 16 min | [link](https://outcomeschool.com/blog/llm-routing) |
| 306 | [How does an LLM Gateway work?](step-16-ai-infrastructure-deployment-and-system-design/306-llm-gateway.md) | 17 min | [link](https://outcomeschool.com/blog/llm-gateway) |
| 307 | [How to Deploy an LLM in Production?](step-16-ai-infrastructure-deployment-and-system-design/307-llm-deployment-in-production.md) | 13 min | [link](https://outcomeschool.com/blog/llm-deployment-in-production) |
| 308 | [Self-Hosted LLM vs API: When Does Self-Hosting Become Cheaper?](step-16-ai-infrastructure-deployment-and-system-design/308-self-hosted-llm-vs-api.md) | 13 min | [link](https://outcomeschool.com/blog/self-hosted-llm-vs-api) |
| 309 | [Design a Real-Time Voice AI Agent](step-16-ai-infrastructure-deployment-and-system-design/309-design-a-real-time-voice-ai-agent.md) | 68 min | [link](https://outcomeschool.com/blog/design-a-real-time-voice-ai-agent) |
| 310 | [What is turn-taking in a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/310-what-is-turn-taking-in-a-voice-ai-agent.md) | 17 min | [link](https://outcomeschool.com/blog/what-is-turn-taking-in-a-voice-ai-agent) |
| 311 | [How does endpointing decide when the user has finished speaking?](step-16-ai-infrastructure-deployment-and-system-design/311-endpointing-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/endpointing-in-voice-agents) |
| 312 | [How do silence-based and model-based turn detection differ?](step-16-ai-infrastructure-deployment-and-system-design/312-silence-vs-model-based-turn-detection.md) | 17 min | [link](https://outcomeschool.com/blog/silence-vs-model-based-turn-detection) |
| 313 | [How does Voice Activity Projection (VAP) predict who speaks next?](step-16-ai-infrastructure-deployment-and-system-design/313-voice-activity-projection-vap.md) | 19 min | [link](https://outcomeschool.com/blog/voice-activity-projection-vap) |
| 314 | [How do you train a turn detection model on conversation data?](step-16-ai-infrastructure-deployment-and-system-design/314-turn-detection-model-training.md) | 19 min | [link](https://outcomeschool.com/blog/turn-detection-model-training) |
| 315 | [How does dynamic endpointing adapt to how fast a user talks?](step-16-ai-infrastructure-deployment-and-system-design/315-dynamic-endpointing.md) | 17 min | [link](https://outcomeschool.com/blog/dynamic-endpointing) |
| 316 | [How does a voice agent handle long pauses when the user is thinking?](step-16-ai-infrastructure-deployment-and-system-design/316-long-pauses-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/long-pauses-in-voice-agents) |
| 317 | [How does a voice agent know a phone number or email is not finished yet?](step-16-ai-infrastructure-deployment-and-system-design/317-unfinished-input-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/unfinished-input-in-voice-agents) |
| 318 | [Why does a voice agent cut people off mid-sentence?](step-16-ai-infrastructure-deployment-and-system-design/318-voice-agents-cutting-users-off.md) | 15 min | [link](https://outcomeschool.com/blog/voice-agents-cutting-users-off) |
| 319 | [What is barge-in in a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/319-what-is-barge-in-in-a-voice-ai-agent.md) | 17 min | [link](https://outcomeschool.com/blog/what-is-barge-in-in-a-voice-ai-agent) |
| 320 | [Cascaded vs Speech-to-Speech: How to choose the right voice agent architecture?](step-16-ai-infrastructure-deployment-and-system-design/320-cascaded-vs-speech-to-speech.md) | 16 min | [link](https://outcomeschool.com/blog/cascaded-vs-speech-to-speech) |
| 321 | [How do half-duplex and full-duplex voice agents differ?](step-16-ai-infrastructure-deployment-and-system-design/321-half-duplex-vs-full-duplex-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/half-duplex-vs-full-duplex-voice-agents) |
| 322 | [How does a voice agent tell a real interruption from a cough or background noise?](step-16-ai-infrastructure-deployment-and-system-design/322-interruption-vs-background-noise.md) | 16 min | [link](https://outcomeschool.com/blog/interruption-vs-background-noise) |
| 323 | [What are backchannels, and why should "mm-hmm" not stop the agent?](step-16-ai-infrastructure-deployment-and-system-design/323-backchannels-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/backchannels-in-voice-agents) |
| 324 | [How does a voice agent stop speaking instantly when interrupted?](step-16-ai-infrastructure-deployment-and-system-design/324-stopping-speech-on-interruption.md) | 17 min | [link](https://outcomeschool.com/blog/stopping-speech-on-interruption) |
| 325 | [Why does TTS audio buffering make interruptions slow?](step-16-ai-infrastructure-deployment-and-system-design/325-tts-audio-buffering.md) | 17 min | [link](https://outcomeschool.com/blog/tts-audio-buffering) |
| 326 | [How does a voice agent truncate its memory to only what the user actually heard?](step-16-ai-infrastructure-deployment-and-system-design/326-truncating-context-on-interruption.md) | 17 min | [link](https://outcomeschool.com/blog/truncating-context-on-interruption) |
| 327 | [How does a voice agent recover from a false interruption?](step-16-ai-infrastructure-deployment-and-system-design/327-false-interruption-recovery.md) | 15 min | [link](https://outcomeschool.com/blog/false-interruption-recovery) |
| 328 | [How does a voice agent handle the user and agent talking at the same time?](step-16-ai-infrastructure-deployment-and-system-design/328-overlapping-speech-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/overlapping-speech-in-voice-agents) |
| 329 | [How does a voice agent add its own backchannels like "okay" and "got it"?](step-16-ai-infrastructure-deployment-and-system-design/329-agent-side-backchannels.md) | 16 min | [link](https://outcomeschool.com/blog/agent-side-backchannels) |
| 330 | [How does a full-duplex model learn to stay silent?](step-16-ai-infrastructure-deployment-and-system-design/330-silence-in-full-duplex-models.md) | 17 min | [link](https://outcomeschool.com/blog/silence-in-full-duplex-models) |
| 331 | [How do speech models predict backchannels like "mm-hmm"?](step-16-ai-infrastructure-deployment-and-system-design/331-backchannel-prediction.md) | 17 min | [link](https://outcomeschool.com/blog/backchannel-prediction) |
| 332 | [How does GRPO reinforcement learning improve a full-duplex speech model?](step-16-ai-infrastructure-deployment-and-system-design/332-grpo-for-full-duplex-speech-models.md) | 17 min | [link](https://outcomeschool.com/blog/grpo-for-full-duplex-speech-models) |
| 333 | [How do you benchmark a full-duplex speech model?](step-16-ai-infrastructure-deployment-and-system-design/333-full-duplex-model-benchmarks.md) | 16 min | [link](https://outcomeschool.com/blog/full-duplex-model-benchmarks) |
| 334 | [How do you build a latency budget for a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/334-voice-agent-latency-budget.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-latency-budget) |
| 335 | [How does the voice-to-voice latency of a voice agent get measured?](step-16-ai-infrastructure-deployment-and-system-design/335-voice-to-voice-latency.md) | 17 min | [link](https://outcomeschool.com/blog/voice-to-voice-latency) |
| 336 | [Why does the time-to-first-audio matter more than total response time?](step-16-ai-infrastructure-deployment-and-system-design/336-time-to-first-audio.md) | 14 min | [link](https://outcomeschool.com/blog/time-to-first-audio) |
| 337 | [How does sentence chunking feed LLM output into TTS faster?](step-16-ai-infrastructure-deployment-and-system-design/337-sentence-chunking-for-tts.md) | 18 min | [link](https://outcomeschool.com/blog/sentence-chunking-for-tts) |
| 338 | [How does a TTS model start speaking before the full sentence arrives?](step-16-ai-infrastructure-deployment-and-system-design/338-streaming-tts.md) | 17 min | [link](https://outcomeschool.com/blog/streaming-tts) |
| 339 | [How does speculative LLM generation start replying before the user finishes?](step-16-ai-infrastructure-deployment-and-system-design/339-speculative-generation-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/speculative-generation-in-voice-agents) |
| 340 | [How do filler phrases hide latency in a voice agent?](step-16-ai-infrastructure-deployment-and-system-design/340-filler-phrases-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/filler-phrases-in-voice-agents) |
| 341 | [How does a voice agent hide the delay of a slow tool call?](step-16-ai-infrastructure-deployment-and-system-design/341-slow-tool-calls-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/slow-tool-calls-in-voice-agents) |
| 342 | [What are audio frames and chunk sizes in a real-time voice pipeline?](step-16-ai-infrastructure-deployment-and-system-design/342-audio-frames-and-chunk-sizes.md) | 16 min | [link](https://outcomeschool.com/blog/audio-frames-and-chunk-sizes) |
| 343 | [Why do sample rates like 8 kHz, 16 kHz, and 24 kHz matter for voice agents?](step-16-ai-infrastructure-deployment-and-system-design/343-sample-rates-for-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/sample-rates-for-voice-agents) |
| 344 | [How do WebRTC and WebSocket differ for voice AI agents?](step-16-ai-infrastructure-deployment-and-system-design/344-webrtc-vs-websocket-for-voice-ai.md) | 16 min | [link](https://outcomeschool.com/blog/webrtc-vs-websocket-for-voice-ai) |
| 345 | [How does the Opus codec compress voice for real-time calls?](step-16-ai-infrastructure-deployment-and-system-design/345-opus-codec.md) | 16 min | [link](https://outcomeschool.com/blog/opus-codec) |
| 346 | [How does a jitter buffer keep voice audio smooth over a bad network?](step-16-ai-infrastructure-deployment-and-system-design/346-jitter-buffer.md) | 16 min | [link](https://outcomeschool.com/blog/jitter-buffer) |
| 347 | [How does packet loss concealment hide missing audio?](step-16-ai-infrastructure-deployment-and-system-design/347-packet-loss-concealment.md) | 17 min | [link](https://outcomeschool.com/blog/packet-loss-concealment) |
| 348 | [How does a voice AI agent answer a phone call?](step-16-ai-infrastructure-deployment-and-system-design/348-phone-calls-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/phone-calls-in-voice-agents) |
| 349 | [How do SIP and RTP carry a phone call to a voice agent?](step-16-ai-infrastructure-deployment-and-system-design/349-sip-and-rtp.md) | 16 min | [link](https://outcomeschool.com/blog/sip-and-rtp) |
| 350 | [Why does phone audio make speech recognition worse?](step-16-ai-infrastructure-deployment-and-system-design/350-phone-audio-and-speech-recognition.md) | 17 min | [link](https://outcomeschool.com/blog/phone-audio-and-speech-recognition) |
| 351 | [How does DTMF keypad input work in a voice agent?](step-16-ai-infrastructure-deployment-and-system-design/351-dtmf-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/dtmf-in-voice-agents) |
| 352 | [How does voicemail and answering machine detection work?](step-16-ai-infrastructure-deployment-and-system-design/352-answering-machine-detection.md) | 16 min | [link](https://outcomeschool.com/blog/answering-machine-detection) |
| 353 | [How does an outbound calling voice agent work?](step-16-ai-infrastructure-deployment-and-system-design/353-outbound-calling-voice-agent.md) | 16 min | [link](https://outcomeschool.com/blog/outbound-calling-voice-agent) |
| 354 | [How does a voice agent transfer a call to a human with context?](step-16-ai-infrastructure-deployment-and-system-design/354-call-transfer-with-context.md) | 18 min | [link](https://outcomeschool.com/blog/call-transfer-with-context) |
| 355 | [How do you write a system prompt for a voice agent, not a chat bot?](step-16-ai-infrastructure-deployment-and-system-design/355-voice-agent-system-prompt.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-system-prompt) |
| 356 | [How does function calling work in a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/356-function-calling-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/function-calling-in-voice-agents) |
| 357 | [How does a voice agent handle structured inputs like dates, numbers, and addresses?](step-16-ai-infrastructure-deployment-and-system-design/357-structured-inputs-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/structured-inputs-in-voice-agents) |
| 358 | [How does a voice agent confirm and correct misheard information?](step-16-ai-infrastructure-deployment-and-system-design/358-confirm-and-correct-in-voice-agents.md) | 18 min | [link](https://outcomeschool.com/blog/confirm-and-correct-in-voice-agents) |
| 359 | [How does a voice agent manage conversation state across a long call?](step-16-ai-infrastructure-deployment-and-system-design/359-conversation-state-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/conversation-state-in-voice-agents) |
| 360 | [How do multi-agent handoffs work in a voice AI system?](step-16-ai-infrastructure-deployment-and-system-design/360-multi-agent-handoffs-in-voice-ai.md) | 17 min | [link](https://outcomeschool.com/blog/multi-agent-handoffs-in-voice-ai) |
| 361 | [How does a voice agent decide when to end the call?](step-16-ai-infrastructure-deployment-and-system-design/361-call-ending-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/call-ending-in-voice-agents) |
| 362 | [How does SSML control how a voice agent speaks?](step-16-ai-infrastructure-deployment-and-system-design/362-speech-synthesis-markup-language-ssml.md) | 18 min | [link](https://outcomeschool.com/blog/speech-synthesis-markup-language-ssml) |
| 363 | [How do pronunciation dictionaries fix how TTS says names and brands?](step-16-ai-infrastructure-deployment-and-system-design/363-pronunciation-dictionaries-for-tts.md) | 16 min | [link](https://outcomeschool.com/blog/pronunciation-dictionaries-for-tts) |
| 364 | [How does a TTS model control emotion, speed, and style from a text prompt?](step-16-ai-infrastructure-deployment-and-system-design/364-tts-emotion-and-style-control.md) | 16 min | [link](https://outcomeschool.com/blog/tts-emotion-and-style-control) |
| 365 | [How do you fine-tune a TTS model on a new voice?](step-16-ai-infrastructure-deployment-and-system-design/365-tts-voice-fine-tuning.md) | 16 min | [link](https://outcomeschool.com/blog/tts-voice-fine-tuning) |
| 366 | [How does preference optimization (DPO) fix TTS mistakes?](step-16-ai-infrastructure-deployment-and-system-design/366-dpo-for-tts.md) | 16 min | [link](https://outcomeschool.com/blog/dpo-for-tts) |
| 367 | [How does an ASR model produce partial and final transcripts?](step-16-ai-infrastructure-deployment-and-system-design/367-partial-and-final-transcripts.md) | 15 min | [link](https://outcomeschool.com/blog/partial-and-final-transcripts) |
| 368 | [How does keyword boosting help ASR recognize domain words?](step-16-ai-infrastructure-deployment-and-system-design/368-keyword-boosting-in-asr.md) | 17 min | [link](https://outcomeschool.com/blog/keyword-boosting-in-asr) |
| 369 | [How does contextual biasing teach ASR to recognize rare words?](step-16-ai-infrastructure-deployment-and-system-design/369-contextual-biasing-in-asr.md) | 17 min | [link](https://outcomeschool.com/blog/contextual-biasing-in-asr) |
| 370 | [How do you fine-tune an ASR model on a new domain or accent?](step-16-ai-infrastructure-deployment-and-system-design/370-asr-fine-tuning.md) | 17 min | [link](https://outcomeschool.com/blog/asr-fine-tuning) |
| 371 | [How does chunked attention make a speech encoder stream?](step-16-ai-infrastructure-deployment-and-system-design/371-chunked-attention-in-speech-encoders.md) | 19 min | [link](https://outcomeschool.com/blog/chunked-attention-in-speech-encoders) |
| 372 | [How does the Token-and-Duration Transducer (TDT) speed up speech recognition?](step-16-ai-infrastructure-deployment-and-system-design/372-token-and-duration-transducer-tdt.md) | 16 min | [link](https://outcomeschool.com/blog/token-and-duration-transducer-tdt) |
| 373 | [What is a Spoken Language Model?](step-16-ai-infrastructure-deployment-and-system-design/373-spoken-language-model.md) | 15 min | [link](https://outcomeschool.com/blog/spoken-language-model) |
| 374 | [How does an LLM learn to understand speech with an audio encoder and adapter?](step-16-ai-infrastructure-deployment-and-system-design/374-audio-encoder-and-adapter.md) | 16 min | [link](https://outcomeschool.com/blog/audio-encoder-and-adapter) |
| 375 | [Why do speech LLMs lose reasoning ability compared to text LLMs?](step-16-ai-infrastructure-deployment-and-system-design/375-speech-llm-reasoning-gap.md) | 16 min | [link](https://outcomeschool.com/blog/speech-llm-reasoning-gap) |
| 376 | [Why do low frame-rate codecs make speech LLMs faster?](step-16-ai-infrastructure-deployment-and-system-design/376-low-frame-rate-codecs.md) | 14 min | [link](https://outcomeschool.com/blog/low-frame-rate-codecs) |
| 377 | [How does finite scalar quantization (FSQ) work for speech tokens?](step-16-ai-infrastructure-deployment-and-system-design/377-finite-scalar-quantization-fsq.md) | 16 min | [link](https://outcomeschool.com/blog/finite-scalar-quantization-fsq) |
| 378 | [How does a streaming codec decode audio with low latency?](step-16-ai-infrastructure-deployment-and-system-design/378-streaming-audio-codecs.md) | 16 min | [link](https://outcomeschool.com/blog/streaming-audio-codecs) |
| 379 | [How do you build training data for a speech-to-speech model?](step-16-ai-infrastructure-deployment-and-system-design/379-speech-to-speech-training-data.md) | 15 min | [link](https://outcomeschool.com/blog/speech-to-speech-training-data) |
| 380 | [How does a voice agent handle accents and noisy environments?](step-16-ai-infrastructure-deployment-and-system-design/380-accents-and-noise-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/accents-and-noise-in-voice-agents) |
| 381 | [How does a voice agent detect and switch the user's language mid-call?](step-16-ai-infrastructure-deployment-and-system-design/381-language-switching-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/language-switching-in-voice-agents) |
| 382 | [How does a voice agent match its tone and emotion to the user?](step-16-ai-infrastructure-deployment-and-system-design/382-emotion-matching-in-voice-agents.md) | 18 min | [link](https://outcomeschool.com/blog/emotion-matching-in-voice-agents) |
| 383 | [How do you evaluate a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/383-voice-agent-evaluation.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-evaluation) |
| 384 | [How do simulated callers test a voice agent automatically?](step-16-ai-infrastructure-deployment-and-system-design/384-simulated-caller-testing.md) | 17 min | [link](https://outcomeschool.com/blog/simulated-caller-testing) |
| 385 | [What metrics matter for a production voice agent?](step-16-ai-infrastructure-deployment-and-system-design/385-voice-agent-metrics.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-metrics) |
| 386 | [How do you debug a bad voice agent call with traces and recordings?](step-16-ai-infrastructure-deployment-and-system-design/386-debugging-voice-agent-calls.md) | 17 min | [link](https://outcomeschool.com/blog/debugging-voice-agent-calls) |
| 387 | [How do guardrails keep a voice agent safe on live calls?](step-16-ai-infrastructure-deployment-and-system-design/387-voice-agent-guardrails.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-guardrails) |
| 388 | [How do you scale a voice AI agent to thousands of concurrent calls?](step-16-ai-infrastructure-deployment-and-system-design/388-scaling-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/scaling-voice-agents) |
| 389 | [How do you serve a speech LLM with low latency?](step-16-ai-infrastructure-deployment-and-system-design/389-speech-llm-serving.md) | 17 min | [link](https://outcomeschool.com/blog/speech-llm-serving) |
| 390 | [How does speculative decoding speed up speech token generation?](step-16-ai-infrastructure-deployment-and-system-design/390-speculative-decoding-for-speech-tokens.md) | 14 min | [link](https://outcomeschool.com/blog/speculative-decoding-for-speech-tokens) |
| 391 | [What drives the cost per minute of a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/391-voice-agent-cost-per-minute.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-cost-per-minute) |

## Step 16: Supporting reads for AI System Design

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 392 | [What is System Design?](step-16b-supporting-reads/392-system-design.md) | 6 min | [link](https://outcomeschool.com/blog/system-design) |
| 393 | [HTTP Request vs HTTP Long-Polling vs WebSocket vs Server-Sent Events](step-16b-supporting-reads/393-http-request-long-polling-websocket-sse.md) | 9 min | [link](https://outcomeschool.com/blog/http-request-long-polling-websocket-sse) |
| 394 | [How do Voice and Video Call work?](step-16b-supporting-reads/394-voice-and-video-call.md) | 5 min | [link](https://outcomeschool.com/blog/voice-and-video-call) |

## Step 17: Frontier Ideas in AI

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 395 | [What is Joint Embedding Predictive Architecture (JEPA)?](step-17-frontier-ideas-in-ai/395-joint-embedding-predictive-architecture-jepa.md) | 28 min | [link](https://outcomeschool.com/blog/joint-embedding-predictive-architecture-jepa) |
| 396 | [How do World Models work?](step-17-frontier-ideas-in-ai/396-how-do-world-models-work.md) | 22 min | [link](https://outcomeschool.com/blog/how-do-world-models-work) |
| 397 | [What is Recursive Self-Improvement (RSI)?](step-17-frontier-ideas-in-ai/397-what-is-recursive-self-improvement-rsi.md) | 23 min | [link](https://outcomeschool.com/blog/what-is-recursive-self-improvement-rsi) |
