# AI Engineer Roadmap — Study Notes

Notes (with diagrams) for all **358** blogs in the [AI Engineer Roadmap](https://github.com/amitshekhariitbhu/ai-engineer-roadmap) by Amit Shekhar (Outcome School). Read them on the site: https://kaisarnajar.github.io/outcome-school-blogs/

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
| 15 | [What are L1 and L2 Loss Functions?](step-01-machine-learning-foundations/015-l1-and-l2-loss-functions.md) | 3 min | [link](https://outcomeschool.com/blog/l1-and-l2-loss-functions) |
| 16 | [What is Regularization in Machine Learning? L1 vs L2 Explained](step-01-machine-learning-foundations/016-regularization-in-machine-learning.md) | 3 min | [link](https://outcomeschool.com/blog/regularization-in-machine-learning) |
| 17 | [Why do we split data into train, validation, and test sets?](step-01-machine-learning-foundations/017-train-validation-test-split.md) | 14 min | [link](https://outcomeschool.com/blog/train-validation-test-split) |
| 18 | [How does Cross-Validation work?](step-01-machine-learning-foundations/018-cross-validation.md) | 17 min | [link](https://outcomeschool.com/blog/cross-validation) |
| 19 | [How does the Bias-Variance Tradeoff work?](step-01-machine-learning-foundations/019-bias-variance-tradeoff.md) | 17 min | [link](https://outcomeschool.com/blog/bias-variance-tradeoff) |
| 20 | [How do Decision Trees and Random Forests work?](step-01-machine-learning-foundations/020-decision-trees-and-random-forests.md) | 18 min | [link](https://outcomeschool.com/blog/decision-trees-and-random-forests) |
| 21 | [How does Gradient Boosting work?](step-01-machine-learning-foundations/021-gradient-boosting.md) | 17 min | [link](https://outcomeschool.com/blog/gradient-boosting) |
| 22 | [How does a Support Vector Machine (SVM) work?](step-01-machine-learning-foundations/022-support-vector-machine-svm.md) | 20 min | [link](https://outcomeschool.com/blog/support-vector-machine-svm) |
| 23 | [How does K-Means Clustering work?](step-01-machine-learning-foundations/023-k-means-clustering.md) | 16 min | [link](https://outcomeschool.com/blog/k-means-clustering) |
| 24 | [How does Hierarchical Clustering work?](step-01-machine-learning-foundations/024-hierarchical-clustering.md) | 8 min | [link](https://outcomeschool.com/blog/hierarchical-clustering) |
| 25 | [How does PCA work?](step-01-machine-learning-foundations/025-principal-component-analysis-pca.md) | 19 min | [link](https://outcomeschool.com/blog/principal-component-analysis-pca) |
| 26 | [How does t-SNE visualize high-dimensional data?](step-01-machine-learning-foundations/026-t-sne.md) | 13 min | [link](https://outcomeschool.com/blog/t-sne) |
| 27 | [How does Data Augmentation work?](step-01-machine-learning-foundations/027-data-augmentation.md) | 14 min | [link](https://outcomeschool.com/blog/data-augmentation) |
| 28 | [What is Reinforcement Learning?](step-01-machine-learning-foundations/028-reinforcement-learning.md) | 15 min | [link](https://outcomeschool.com/blog/reinforcement-learning) |
| 29 | [What is a Markov Decision Process (MDP)?](step-01-machine-learning-foundations/029-markov-decision-process-mdp.md) | 17 min | [link](https://outcomeschool.com/blog/markov-decision-process-mdp) |
| 30 | [What is Exploration vs Exploitation in Reinforcement Learning?](step-01-machine-learning-foundations/030-exploration-vs-exploitation.md) | 18 min | [link](https://outcomeschool.com/blog/exploration-vs-exploitation) |
| 31 | [What is a Value Function? Q-Learning Explained Step by Step](step-01-machine-learning-foundations/031-value-function-and-q-learning.md) | 17 min | [link](https://outcomeschool.com/blog/value-function-and-q-learning) |
| 32 | [What is Policy Gradient? The REINFORCE Algorithm Explained](step-01-machine-learning-foundations/032-policy-gradient-reinforce.md) | 18 min | [link](https://outcomeschool.com/blog/policy-gradient-reinforce) |
| 33 | [What is Actor-Critic in Reinforcement Learning? The Advantage Function Explained](step-01-machine-learning-foundations/033-actor-critic.md) | 17 min | [link](https://outcomeschool.com/blog/actor-critic) |
| 34 | [How does Self-Supervised Learning work?](step-01-machine-learning-foundations/034-self-supervised-learning.md) | 12 min | [link](https://outcomeschool.com/blog/self-supervised-learning) |
| 35 | [How does Semi-Supervised Learning work?](step-01-machine-learning-foundations/035-semi-supervised-learning.md) | 7 min | [link](https://outcomeschool.com/blog/semi-supervised-learning) |
| 36 | [How does Active Learning pick which data to label?](step-01-machine-learning-foundations/036-active-learning.md) | 15 min | [link](https://outcomeschool.com/blog/active-learning) |
| 37 | [How does domain adaptation work?](step-01-machine-learning-foundations/037-domain-adaptation.md) | 21 min | [link](https://outcomeschool.com/blog/domain-adaptation) |
| 38 | [What is Contrastive Learning?](step-01-machine-learning-foundations/038-contrastive-learning.md) | 15 min | [link](https://outcomeschool.com/blog/contrastive-learning) |
| 39 | [How does a Recommendation System work?](step-01-machine-learning-foundations/039-recommendation-system.md) | 21 min | [link](https://outcomeschool.com/blog/recommendation-system) |
| 40 | [How does learning to rank work?](step-01-machine-learning-foundations/040-learning-to-rank.md) | 15 min | [link](https://outcomeschool.com/blog/learning-to-rank) |
| 41 | [What is Explainable AI?](step-01-machine-learning-foundations/041-explainable-ai-xai.md) | 7 min | [link](https://outcomeschool.com/blog/explainable-ai-xai) |
| 42 | [How does Mechanistic Interpretability work?](step-01-machine-learning-foundations/042-mechanistic-interpretability.md) | 19 min | [link](https://outcomeschool.com/blog/mechanistic-interpretability) |

## Step 2: Deep Learning and Neural Networks

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 43 | [What is a Neural Network and How Does It Work?](step-02-deep-learning-and-neural-networks/043-neural-network.md) | 17 min | [link](https://outcomeschool.com/blog/neural-network) |
| 44 | [What is Bias in Artificial Neural Network?](step-02-deep-learning-and-neural-networks/044-bias-in-artificial-neural-network.md) | 3 min | [link](https://outcomeschool.com/blog/bias-in-artificial-neural-network) |
| 45 | [What is a Multilayer Perceptron (MLP) and How Does It Work?](step-02-deep-learning-and-neural-networks/045-multilayer-perceptron-mlp.md) | 17 min | [link](https://outcomeschool.com/blog/multilayer-perceptron-mlp) |
| 46 | [What are Activation Functions in Neural Networks? Sigmoid, Tanh, ReLU, and Softmax Explained](step-02-deep-learning-and-neural-networks/046-activation-functions.md) | 17 min | [link](https://outcomeschool.com/blog/activation-functions) |
| 47 | [What is the Softmax Function and How Does It Work?](step-02-deep-learning-and-neural-networks/047-softmax-function.md) | 15 min | [link](https://outcomeschool.com/blog/softmax-function) |
| 48 | [What are Logits in Machine Learning?](step-02-deep-learning-and-neural-networks/048-logits-in-machine-learning.md) | 15 min | [link](https://outcomeschool.com/blog/logits-in-machine-learning) |
| 49 | [How Does Matrix Multiplication Work in Neural Networks?](step-02-deep-learning-and-neural-networks/049-matrix-multiplication-in-neural-networks.md) | 19 min | [link](https://outcomeschool.com/blog/matrix-multiplication-in-neural-networks) |
| 50 | [How Does Gradient Descent Work?](step-02-deep-learning-and-neural-networks/050-math-behind-gradient-descent.md) | 15 min | [link](https://outcomeschool.com/blog/math-behind-gradient-descent) |
| 51 | [What are Epoch, Batch, Batch Size, and Iteration in Machine Learning?](step-02-deep-learning-and-neural-networks/051-epoch-batch-and-iteration.md) | 16 min | [link](https://outcomeschool.com/blog/epoch-batch-and-iteration) |
| 52 | [How Does Backpropagation Work? The Math Explained Step by Step](step-02-deep-learning-and-neural-networks/052-math-behind-backpropagation.md) | 16 min | [link](https://outcomeschool.com/blog/math-behind-backpropagation) |
| 53 | [What are Optimizers in Deep Learning? SGD, Momentum, RMSProp, and Adam Explained](step-02-deep-learning-and-neural-networks/053-optimizers-in-deep-learning.md) | 16 min | [link](https://outcomeschool.com/blog/optimizers-in-deep-learning) |
| 54 | [How do learning rate schedules and warmup work?](step-02-deep-learning-and-neural-networks/054-learning-rate-schedules-and-warmup.md) | 16 min | [link](https://outcomeschool.com/blog/learning-rate-schedules-and-warmup) |
| 55 | [Why do vanishing and exploding gradients happen?](step-02-deep-learning-and-neural-networks/055-vanishing-and-exploding-gradients.md) | 18 min | [link](https://outcomeschool.com/blog/vanishing-and-exploding-gradients) |
| 56 | [Why Do We Initialize Weights Randomly in Neural Networks?](step-02-deep-learning-and-neural-networks/056-random-weight-initialization.md) | 20 min | [link](https://outcomeschool.com/blog/random-weight-initialization) |
| 57 | [What is Entropy in Information Theory?](step-02-deep-learning-and-neural-networks/057-entropy-in-information-theory.md) | 8 min | [link](https://outcomeschool.com/blog/entropy-in-information-theory) |
| 58 | [What is Cross-Entropy Loss?](step-02-deep-learning-and-neural-networks/058-math-behind-cross-entropy-loss.md) | 17 min | [link](https://outcomeschool.com/blog/math-behind-cross-entropy-loss) |
| 59 | [What is KL Divergence? The Math Explained Step by Step](step-02-deep-learning-and-neural-networks/059-kl-divergence.md) | 16 min | [link](https://outcomeschool.com/blog/kl-divergence) |
| 60 | [What is Dropout in Neural Networks?](step-02-deep-learning-and-neural-networks/060-dropout-in-neural-networks.md) | 14 min | [link](https://outcomeschool.com/blog/dropout-in-neural-networks) |
| 61 | [How does early stopping work?](step-02-deep-learning-and-neural-networks/061-early-stopping.md) | 12 min | [link](https://outcomeschool.com/blog/early-stopping) |
| 62 | [Hyperparameter tuning](step-02-deep-learning-and-neural-networks/062-hyperparameter-tuning.md) | 16 min | [link](https://outcomeschool.com/blog/hyperparameter-tuning) |
| 63 | [What is neural architecture search?](step-02-deep-learning-and-neural-networks/063-neural-architecture-search-nas.md) | 13 min | [link](https://outcomeschool.com/blog/neural-architecture-search-nas) |
| 64 | [Batch Normalization vs Layer Normalization](step-02-deep-learning-and-neural-networks/064-batch-normalization-vs-layer-normalization.md) | 9 min | [link](https://outcomeschool.com/blog/batch-normalization-vs-layer-normalization) |
| 65 | [What is RMSNorm? Root Mean Square Layer Normalization Explained](step-02-deep-learning-and-neural-networks/065-rmsnorm-root-mean-square-layer-normalization.md) | 13 min | [link](https://outcomeschool.com/blog/rmsnorm-root-mean-square-layer-normalization) |
| 66 | [Convolutional Neural Networks](step-02-deep-learning-and-neural-networks/066-convolutional-neural-network-cnn.md) | 19 min | [link](https://outcomeschool.com/blog/convolutional-neural-network-cnn) |
| 67 | [How does Object Detection work?](step-02-deep-learning-and-neural-networks/067-object-detection.md) | 17 min | [link](https://outcomeschool.com/blog/object-detection) |
| 68 | [How does Semantic Segmentation work?](step-02-deep-learning-and-neural-networks/068-semantic-segmentation.md) | 14 min | [link](https://outcomeschool.com/blog/semantic-segmentation) |
| 69 | [How does a face recognition system work?](step-02-deep-learning-and-neural-networks/069-face-recognition.md) | 17 min | [link](https://outcomeschool.com/blog/face-recognition) |
| 70 | [How does human pose estimation work?](step-02-deep-learning-and-neural-networks/070-human-pose-estimation.md) | 16 min | [link](https://outcomeschool.com/blog/human-pose-estimation) |
| 71 | [What is a Recurrent Neural Network (RNN)?](step-02-deep-learning-and-neural-networks/071-recurrent-neural-network.md) | 4 min | [link](https://outcomeschool.com/blog/recurrent-neural-network) |
| 72 | [How do LSTM and GRU work?](step-02-deep-learning-and-neural-networks/072-lstm-and-gru.md) | 19 min | [link](https://outcomeschool.com/blog/lstm-and-gru) |
| 73 | [What is Teacher Forcing in Sequence Models?](step-02-deep-learning-and-neural-networks/073-teacher-forcing.md) | 7 min | [link](https://outcomeschool.com/blog/teacher-forcing) |
| 74 | [How does OCR with Deep Learning work?](step-02-deep-learning-and-neural-networks/074-optical-character-recognition-ocr.md) | 15 min | [link](https://outcomeschool.com/blog/optical-character-recognition-ocr) |
| 75 | [What is a graph neural network?](step-02-deep-learning-and-neural-networks/075-graph-neural-network-gnn.md) | 11 min | [link](https://outcomeschool.com/blog/graph-neural-network-gnn) |
| 76 | [How does PyTorch work?](step-02-deep-learning-and-neural-networks/076-how-does-pytorch-work.md) | 18 min | [link](https://outcomeschool.com/blog/how-does-pytorch-work) |
| 77 | [How does TensorFlow work?](step-02-deep-learning-and-neural-networks/077-how-does-the-machine-learning-library-tensorflow-work.md) | 9 min | [link](https://outcomeschool.com/blog/how-does-the-machine-learning-library-tensorflow-work) |

## Step 3: Generative AI and the Transformer Architecture

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 78 | [What is Generative AI?](step-03-generative-ai-and-the-transformer-architecture/078-what-is-generative-ai.md) | 14 min | [link](https://outcomeschool.com/blog/what-is-generative-ai) |
| 79 | [How does an LLM work?](step-03-generative-ai-and-the-transformer-architecture/079-large-language-model-llm.md) | 18 min | [link](https://outcomeschool.com/blog/large-language-model-llm) |
| 80 | [Inside ChatGPT: What Happens After You Hit Enter](step-03-generative-ai-and-the-transformer-architecture/080-inside-chatgpt-what-happens-after.md) | 3 min | [link](https://outcomeschool.substack.com/p/inside-chatgpt-what-happens-after) |
| 81 | [What are Autoregressive Models?](step-03-generative-ai-and-the-transformer-architecture/081-autoregressive-models.md) | 20 min | [link](https://outcomeschool.com/blog/autoregressive-models) |
| 82 | [Tokenization in LLMs](step-03-generative-ai-and-the-transformer-architecture/082-tokenization-in-llms.md) | 18 min | [link](https://outcomeschool.com/blog/tokenization-in-llms) |
| 83 | [What is Byte Pair Encoding (BPE) in LLMs?](step-03-generative-ai-and-the-transformer-architecture/083-bpe-in-llms.md) | 12 min | [link](https://outcomeschool.com/blog/bpe-in-llms) |
| 84 | [What are Embeddings?](step-03-generative-ai-and-the-transformer-architecture/084-what-are-embeddings.md) | 19 min | [link](https://outcomeschool.com/blog/what-are-embeddings) |
| 85 | [How does Word2Vec work?](step-03-generative-ai-and-the-transformer-architecture/085-word2vec.md) | 19 min | [link](https://outcomeschool.com/blog/word2vec) |
| 86 | [How do RNNs and Transformers differ?](step-03-generative-ai-and-the-transformer-architecture/086-how-do-rnns-and-transformers-differ.md) | 8 min | [link](https://outcomeschool.com/blog/how-do-rnns-and-transformers-differ) |
| 87 | [How Does the Transformer Architecture Work?](step-03-generative-ai-and-the-transformer-architecture/087-decoding-transformer-architecture.md) | 20 min | [link](https://outcomeschool.com/blog/decoding-transformer-architecture) |
| 88 | [Encoder vs Decoder in Transformers](step-03-generative-ai-and-the-transformer-architecture/088-encoder-vs-decoder-in-transformers.md) | 11 min | [link](https://outcomeschool.com/blog/encoder-vs-decoder-in-transformers) |
| 89 | [What is Self Attention in Transformers?](step-03-generative-ai-and-the-transformer-architecture/089-self-attention-in-transformers.md) | 14 min | [link](https://outcomeschool.com/blog/self-attention-in-transformers) |
| 90 | [How Does Attention Work? The Math Behind Q, K, and V](step-03-generative-ai-and-the-transformer-architecture/090-math-behind-attention-qkv.md) | 14 min | [link](https://outcomeschool.com/blog/math-behind-attention-qkv) |
| 91 | [Why Do We Scale Attention by √dₖ?](step-03-generative-ai-and-the-transformer-architecture/091-scaling-dot-product-attention.md) | 17 min | [link](https://outcomeschool.com/blog/scaling-dot-product-attention) |
| 92 | [What is Causal Masking in Attention?](step-03-generative-ai-and-the-transformer-architecture/092-causal-masking-in-attention.md) | 10 min | [link](https://outcomeschool.com/blog/causal-masking-in-attention) |
| 93 | [What is Multi-Head Attention in Transformers?](step-03-generative-ai-and-the-transformer-architecture/093-multi-head-attention-in-transformers.md) | 15 min | [link](https://outcomeschool.com/blog/multi-head-attention-in-transformers) |
| 94 | [What is Cross Attention in Transformers?](step-03-generative-ai-and-the-transformer-architecture/094-cross-attention-in-transformers.md) | 16 min | [link](https://outcomeschool.com/blog/cross-attention-in-transformers) |
| 95 | [Positional Embeddings in LLMs](step-03-generative-ai-and-the-transformer-architecture/095-positional-embeddings-in-llms.md) | 1 min | [link](https://outcomeschool.substack.com/p/positional-embeddings-in-llms) |
| 96 | [What is RoPE (Rotary Position Embedding)? The Math Behind It](step-03-generative-ai-and-the-transformer-architecture/096-math-behind-rope-rotary-position-embedding.md) | 16 min | [link](https://outcomeschool.com/blog/math-behind-rope-rotary-position-embedding) |
| 97 | [What is the Feed-Forward Network in LLMs?](step-03-generative-ai-and-the-transformer-architecture/097-feed-forward-networks-in-llms.md) | 21 min | [link](https://outcomeschool.com/blog/feed-forward-networks-in-llms) |
| 98 | [How does SwiGLU work?](step-03-generative-ai-and-the-transformer-architecture/098-swiglu.md) | 16 min | [link](https://outcomeschool.com/blog/swiglu) |

## Step 4: How LLMs Generate Text

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 99 | [How does Temperature control LLM output?](step-04-how-llms-generate-text/099-how-does-temperature-control-llm-output.md) | 17 min | [link](https://outcomeschool.com/blog/how-does-temperature-control-llm-output) |
| 100 | [How do Top-k and Top-p Sampling work?](step-04-how-llms-generate-text/100-how-do-top-k-and-top-p-sampling-work.md) | 19 min | [link](https://outcomeschool.com/blog/how-do-top-k-and-top-p-sampling-work) |
| 101 | [How do Greedy Decoding and Beam Search differ?](step-04-how-llms-generate-text/101-greedy-decoding-vs-beam-search.md) | 19 min | [link](https://outcomeschool.com/blog/greedy-decoding-vs-beam-search) |
| 102 | [What are Log Probabilities (Logprobs) in LLMs?](step-04-how-llms-generate-text/102-logprobs-in-llms.md) | 15 min | [link](https://outcomeschool.com/blog/logprobs-in-llms) |
| 103 | [Stop Tokens in LLMs](step-04-how-llms-generate-text/103-stop-tokens-in-llms.md) | 19 min | [link](https://outcomeschool.com/blog/stop-tokens-in-llms) |
| 104 | [How does Constrained Decoding work?](step-04-how-llms-generate-text/104-constrained-decoding.md) | 19 min | [link](https://outcomeschool.com/blog/constrained-decoding) |
| 105 | [How does Token Streaming work?](step-04-how-llms-generate-text/105-how-does-token-streaming-work.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-token-streaming-work) |
| 106 | [How does the Context Window work?](step-04-how-llms-generate-text/106-context-window.md) | 12 min | [link](https://outcomeschool.com/blog/context-window) |
| 107 | [What is the Lost in the Middle Problem in LLMs?](step-04-how-llms-generate-text/107-lost-in-the-middle-problem-in-llms.md) | 23 min | [link](https://outcomeschool.com/blog/lost-in-the-middle-problem-in-llms) |
| 108 | [Why Do LLMs Hallucinate? The Token-Level Explanation](step-04-how-llms-generate-text/108-why-do-llms-hallucinate-the-token-level-explanation.md) | 20 min | [link](https://outcomeschool.com/blog/why-do-llms-hallucinate-the-token-level-explanation) |

## Step 5: Modern LLM Architecture

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 109 | [What is Mixture of Experts (MoE)?](step-05-modern-llm-architecture/109-mixture-of-experts.md) | 16 min | [link](https://outcomeschool.com/blog/mixture-of-experts) |
| 110 | [What is Grouped Query Attention (GQA)?](step-05-modern-llm-architecture/110-grouped-query-attention.md) | 19 min | [link](https://outcomeschool.com/blog/grouped-query-attention) |
| 111 | [How does Multi-Head Latent Attention work?](step-05-modern-llm-architecture/111-multi-head-latent-attention-mla.md) | 17 min | [link](https://outcomeschool.com/blog/multi-head-latent-attention-mla) |
| 112 | [How does Sliding Window Attention work?](step-05-modern-llm-architecture/112-how-does-sliding-window-attention-work.md) | 14 min | [link](https://outcomeschool.com/blog/how-does-sliding-window-attention-work) |
| 113 | [How do Attention Sinks work?](step-05-modern-llm-architecture/113-how-do-attention-sinks-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-do-attention-sinks-work) |
| 114 | [How does Linear Attention work?](step-05-modern-llm-architecture/114-linear-attention.md) | 18 min | [link](https://outcomeschool.com/blog/linear-attention) |
| 115 | [How does Mamba work?](step-05-modern-llm-architecture/115-mamba.md) | 18 min | [link](https://outcomeschool.com/blog/mamba) |
| 116 | [What is Flash Attention and Why Is It So Fast?](step-05-modern-llm-architecture/116-decoding-flash-attention.md) | 25 min | [link](https://outcomeschool.com/blog/decoding-flash-attention) |
| 117 | [What is DeepSeek-V4 and How Does It Work? Architecture Explained](step-05-modern-llm-architecture/117-decoding-deepseek-v4.md) | 21 min | [link](https://outcomeschool.com/blog/decoding-deepseek-v4) |

## Step 6: Types of Language Models

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 118 | [What are Small Language Models (SLMs)?](step-06-types-of-language-models/118-small-language-models-slms.md) | 20 min | [link](https://outcomeschool.com/blog/small-language-models-slms) |
| 119 | [What are Large Reasoning Models (LRMs)?](step-06-types-of-language-models/119-large-reasoning-models.md) | 21 min | [link](https://outcomeschool.com/blog/large-reasoning-models) |
| 120 | [What are Recursive Language Models (RLMs)?](step-06-types-of-language-models/120-recursive-language-models.md) | 13 min | [link](https://outcomeschool.com/blog/recursive-language-models) |
| 121 | [How do Diffusion Language Models (DLMs) work?](step-06-types-of-language-models/121-how-do-diffusion-language-models-dlms-work.md) | 19 min | [link](https://outcomeschool.com/blog/how-do-diffusion-language-models-dlms-work) |
| 122 | [Jev and System One Models Explained](step-06-types-of-language-models/122-jev-and-system-one-models-explained.md) | 20 min | [link](https://outcomeschool.com/blog/jev-and-system-one-models-explained) |

## Step 7: Training, Fine-Tuning, and Alignment

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 123 | [How does Pretraining work?](step-07-training-fine-tuning-and-alignment/123-llm-pretraining.md) | 16 min | [link](https://outcomeschool.com/blog/llm-pretraining) |
| 124 | [What are the Chinchilla scaling laws?](step-07-training-fine-tuning-and-alignment/124-chinchilla-scaling-laws.md) | 16 min | [link](https://outcomeschool.com/blog/chinchilla-scaling-laws) |
| 125 | [How does Model Collapse work?](step-07-training-fine-tuning-and-alignment/125-model-collapse.md) | 12 min | [link](https://outcomeschool.com/blog/model-collapse) |
| 126 | [How does Fine-Tuning work?](step-07-training-fine-tuning-and-alignment/126-how-does-fine-tuning-work.md) | 15 min | [link](https://outcomeschool.com/blog/how-does-fine-tuning-work) |
| 127 | [How does Instruction Tuning work?](step-07-training-fine-tuning-and-alignment/127-instruction-tuning.md) | 17 min | [link](https://outcomeschool.com/blog/instruction-tuning) |
| 128 | [What is LoRA (Low-Rank Adaptation)?](step-07-training-fine-tuning-and-alignment/128-lora-low-rank-adaptation-of-llms.md) | 14 min | [link](https://outcomeschool.com/blog/lora-low-rank-adaptation-of-llms) |
| 129 | [How does QLoRA fine-tune on one GPU?](step-07-training-fine-tuning-and-alignment/129-quantized-low-rank-adaptation-qlora.md) | 20 min | [link](https://outcomeschool.com/blog/quantized-low-rank-adaptation-qlora) |
| 130 | [How does Prefix Tuning work?](step-07-training-fine-tuning-and-alignment/130-how-does-prefix-tuning-work.md) | 25 min | [link](https://outcomeschool.com/blog/how-does-prefix-tuning-work) |
| 131 | [How does Knowledge Distillation work?](step-07-training-fine-tuning-and-alignment/131-how-does-knowledge-distillation-work.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-knowledge-distillation-work) |
| 132 | [How does Model Merging work?](step-07-training-fine-tuning-and-alignment/132-model-merging.md) | 18 min | [link](https://outcomeschool.com/blog/model-merging) |
| 133 | [What is Continual Learning in LLMs? Solving Catastrophic Forgetting](step-07-training-fine-tuning-and-alignment/133-continual-learning-in-llms.md) | 14 min | [link](https://outcomeschool.com/blog/continual-learning-in-llms) |
| 134 | [What is Deep RL from Human Preferences? The Paper That Started RLHF](step-07-training-fine-tuning-and-alignment/134-decoding-deep-rl-from-human-preferences.md) | 16 min | [link](https://outcomeschool.com/blog/decoding-deep-rl-from-human-preferences) |
| 135 | [What is InstructGPT? How GPT-3 Learned to Follow Instructions](step-07-training-fine-tuning-and-alignment/135-decoding-instructgpt.md) | 17 min | [link](https://outcomeschool.com/blog/decoding-instructgpt) |
| 136 | [What is RLHF? Reinforcement Learning from Human Feedback Explained](step-07-training-fine-tuning-and-alignment/136-reinforcement-learning-from-human-feedback-rlhf.md) | 21 min | [link](https://outcomeschool.com/blog/reinforcement-learning-from-human-feedback-rlhf) |
| 137 | [What is a Reward Model and How Is It Trained?](step-07-training-fine-tuning-and-alignment/137-reward-model.md) | 17 min | [link](https://outcomeschool.com/blog/reward-model) |
| 138 | [What is Reward Hacking in Reinforcement Learning and How Do We Prevent It?](step-07-training-fine-tuning-and-alignment/138-reward-hacking.md) | 16 min | [link](https://outcomeschool.com/blog/reward-hacking) |
| 139 | [What is RLAIF? Reinforcement Learning from AI Feedback Explained](step-07-training-fine-tuning-and-alignment/139-reinforcement-learning-from-ai-feedback-rlaif.md) | 15 min | [link](https://outcomeschool.com/blog/reinforcement-learning-from-ai-feedback-rlaif) |
| 140 | [What is Proximal Policy Optimization (PPO)?](step-07-training-fine-tuning-and-alignment/140-proximal-policy-optimization-ppo.md) | 13 min | [link](https://outcomeschool.com/blog/proximal-policy-optimization-ppo) |
| 141 | [What is Direct Preference Optimization (DPO)?](step-07-training-fine-tuning-and-alignment/141-direct-preference-optimization-dpo.md) | 15 min | [link](https://outcomeschool.com/blog/direct-preference-optimization-dpo) |
| 142 | [What is Group Relative Policy Optimization (GRPO)?](step-07-training-fine-tuning-and-alignment/142-group-relative-policy-optimization-grpo.md) | 17 min | [link](https://outcomeschool.com/blog/group-relative-policy-optimization-grpo) |
| 143 | [What is Reinforcement Learning with Verifiable Rewards (RLVR)?](step-07-training-fine-tuning-and-alignment/143-reinforcement-learning-with-verifiable-rewards-rlvr.md) | 15 min | [link](https://outcomeschool.com/blog/reinforcement-learning-with-verifiable-rewards-rlvr) |
| 144 | [What is AI alignment?](step-07-training-fine-tuning-and-alignment/144-ai-alignment.md) | 17 min | [link](https://outcomeschool.com/blog/ai-alignment) |

## Step 8: Prompt Engineering and Context Engineering

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 145 | [How does Prompt Engineering work?](step-08-prompt-engineering-and-context-engineering/145-prompt-engineering.md) | 13 min | [link](https://outcomeschool.com/blog/prompt-engineering) |
| 146 | [How does the System Prompt work?](step-08-prompt-engineering-and-context-engineering/146-system-prompt.md) | 15 min | [link](https://outcomeschool.com/blog/system-prompt) |
| 147 | [How does In-Context Learning work?](step-08-prompt-engineering-and-context-engineering/147-in-context-learning.md) | 12 min | [link](https://outcomeschool.com/blog/in-context-learning) |
| 148 | [How does Chain-of-Thought (CoT) Prompting work?](step-08-prompt-engineering-and-context-engineering/148-how-does-chain-of-thought-prompting-work.md) | 14 min | [link](https://outcomeschool.com/blog/how-does-chain-of-thought-prompting-work) |
| 149 | [How does Self-Consistency Prompting work?](step-08-prompt-engineering-and-context-engineering/149-self-consistency-prompting.md) | 14 min | [link](https://outcomeschool.com/blog/self-consistency-prompting) |
| 150 | [How does Tree of Thoughts work?](step-08-prompt-engineering-and-context-engineering/150-how-does-tree-of-thoughts-work.md) | 17 min | [link](https://outcomeschool.com/blog/how-does-tree-of-thoughts-work) |
| 151 | [How does Prompt Chaining work?](step-08-prompt-engineering-and-context-engineering/151-how-does-prompt-chaining-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-does-prompt-chaining-work) |
| 152 | [How does Prompt Caching work?](step-08-prompt-engineering-and-context-engineering/152-how-does-prompt-caching-work.md) | 19 min | [link](https://outcomeschool.com/blog/how-does-prompt-caching-work) |
| 153 | [What is Context Engineering?](step-08-prompt-engineering-and-context-engineering/153-context-engineering.md) | 21 min | [link](https://outcomeschool.com/blog/context-engineering) |
| 154 | [How does Context Compaction work?](step-08-prompt-engineering-and-context-engineering/154-how-does-context-compaction-work.md) | 17 min | [link](https://outcomeschool.com/blog/how-does-context-compaction-work) |

## Step 9: Vector Search and Retrieval-Augmented Generation (RAG)

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 155 | [How does an embedding model work?](step-09-vector-search-and-retrieval-augmented-generation-rag/155-embedding-model.md) | 17 min | [link](https://outcomeschool.com/blog/embedding-model) |
| 156 | [How does Matryoshka Representation Learning work?](step-09-vector-search-and-retrieval-augmented-generation-rag/156-matryoshka-representation-learning.md) | 13 min | [link](https://outcomeschool.com/blog/matryoshka-representation-learning) |
| 157 | [How does Cosine Similarity work?](step-09-vector-search-and-retrieval-augmented-generation-rag/157-cosine-similarity.md) | 14 min | [link](https://outcomeschool.com/blog/cosine-similarity) |
| 158 | [How does a Vector Database work?](step-09-vector-search-and-retrieval-augmented-generation-rag/158-how-does-a-vector-database-work.md) | 31 min | [link](https://outcomeschool.com/blog/how-does-a-vector-database-work) |
| 159 | [How does Approximate Nearest Neighbor (ANN) Search work?](step-09-vector-search-and-retrieval-augmented-generation-rag/159-how-does-approximate-nearest-neighbor-ann-search-work.md) | 22 min | [link](https://outcomeschool.com/blog/how-does-approximate-nearest-neighbor-ann-search-work) |
| 160 | [How does HNSW work?](step-09-vector-search-and-retrieval-augmented-generation-rag/160-hierarchical-navigable-small-world-hnsw.md) | 16 min | [link](https://outcomeschool.com/blog/hierarchical-navigable-small-world-hnsw) |
| 161 | [How does Product Quantization work?](step-09-vector-search-and-retrieval-augmented-generation-rag/161-product-quantization.md) | 20 min | [link](https://outcomeschool.com/blog/product-quantization) |
| 162 | [How does Semantic Search work?](step-09-vector-search-and-retrieval-augmented-generation-rag/162-how-does-semantic-search-work.md) | 21 min | [link](https://outcomeschool.com/blog/how-does-semantic-search-work) |
| 163 | [How does an Inverted Index work?](step-09-vector-search-and-retrieval-augmented-generation-rag/163-inverted-index.md) | 17 min | [link](https://outcomeschool.com/blog/inverted-index) |
| 164 | [How does BM25 work?](step-09-vector-search-and-retrieval-augmented-generation-rag/164-bm25.md) | 16 min | [link](https://outcomeschool.com/blog/bm25) |
| 165 | [How do sparse and dense embeddings differ?](step-09-vector-search-and-retrieval-augmented-generation-rag/165-sparse-vs-dense-embeddings.md) | 21 min | [link](https://outcomeschool.com/blog/sparse-vs-dense-embeddings) |
| 166 | [How does Hybrid Search work?](step-09-vector-search-and-retrieval-augmented-generation-rag/166-how-does-hybrid-search-work.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-hybrid-search-work) |
| 167 | [How does a Reranker work?](step-09-vector-search-and-retrieval-augmented-generation-rag/167-how-does-a-reranker-work.md) | 23 min | [link](https://outcomeschool.com/blog/how-does-a-reranker-work) |
| 168 | [What is ColBERT? Late Interaction Retrieval Explained](step-09-vector-search-and-retrieval-augmented-generation-rag/168-decoding-colbert.md) | 19 min | [link](https://outcomeschool.com/blog/decoding-colbert) |
| 169 | [How does RAG work?](step-09-vector-search-and-retrieval-augmented-generation-rag/169-retrieval-augmented-generation-rag.md) | 14 min | [link](https://outcomeschool.com/blog/retrieval-augmented-generation-rag) |
| 170 | [How to Chunk Documents for RAG? Chunking Strategies Explained](step-09-vector-search-and-retrieval-augmented-generation-rag/170-chunking-strategies-for-rag.md) | 31 min | [link](https://outcomeschool.com/blog/chunking-strategies-for-rag) |
| 171 | [How does Contextual Retrieval work?](step-09-vector-search-and-retrieval-augmented-generation-rag/171-how-does-contextual-retrieval-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-does-contextual-retrieval-work) |
| 172 | [How does HyDE work in RAG?](step-09-vector-search-and-retrieval-augmented-generation-rag/172-how-does-hyde-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-does-hyde-work) |
| 173 | [How do Query Rewriting and Multi-Query Retrieval work?](step-09-vector-search-and-retrieval-augmented-generation-rag/173-how-do-query-rewriting-and-multi-query-retrieval-work.md) | 15 min | [link](https://outcomeschool.com/blog/how-do-query-rewriting-and-multi-query-retrieval-work) |
| 174 | [How does an Embedding Cache work?](step-09-vector-search-and-retrieval-augmented-generation-rag/174-how-does-an-embedding-cache-work.md) | 21 min | [link](https://outcomeschool.com/blog/how-does-an-embedding-cache-work) |
| 175 | [How does Semantic Caching work?](step-09-vector-search-and-retrieval-augmented-generation-rag/175-how-does-semantic-caching-work.md) | 15 min | [link](https://outcomeschool.com/blog/how-does-semantic-caching-work) |
| 176 | [What is Agentic RAG?](step-09-vector-search-and-retrieval-augmented-generation-rag/176-agentic-rag.md) | 15 min | [link](https://outcomeschool.com/blog/agentic-rag) |
| 177 | [What is GraphRAG? How Knowledge Graphs Improve RAG](step-09-vector-search-and-retrieval-augmented-generation-rag/177-graphrag.md) | 14 min | [link](https://outcomeschool.com/blog/graphrag) |
| 178 | [What is Vectorless RAG? RAG Without Embeddings or a Vector Database](step-09-vector-search-and-retrieval-augmented-generation-rag/178-vectorless-rag.md) | 21 min | [link](https://outcomeschool.com/blog/vectorless-rag) |

## Step 10: AI Agents and Agentic Systems

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 179 | [What is an AI Agent? How It Works](step-10-ai-agents-and-agentic-systems/179-ai-agent.md) | 22 min | [link](https://outcomeschool.com/blog/ai-agent) |
| 180 | [How does Function Calling work in LLMs?](step-10-ai-agents-and-agentic-systems/180-how-does-function-calling-work-in-llms.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-function-calling-work-in-llms) |
| 181 | [What is an AI Agent Loop?](step-10-ai-agents-and-agentic-systems/181-ai-agent-loop.md) | 20 min | [link](https://outcomeschool.com/blog/ai-agent-loop) |
| 182 | [What is a ReAct Agent?](step-10-ai-agents-and-agentic-systems/182-react-agent.md) | 19 min | [link](https://outcomeschool.com/blog/react-agent) |
| 183 | [What is a Plan-and-Execute Agent?](step-10-ai-agents-and-agentic-systems/183-plan-and-execute-agent.md) | 15 min | [link](https://outcomeschool.com/blog/plan-and-execute-agent) |
| 184 | [What is a Reflection Agent?](step-10-ai-agents-and-agentic-systems/184-reflection-agent.md) | 17 min | [link](https://outcomeschool.com/blog/reflection-agent) |
| 185 | [How does AI Agent Memory work?](step-10-ai-agents-and-agentic-systems/185-ai-agent-memory.md) | 17 min | [link](https://outcomeschool.com/blog/ai-agent-memory) |
| 186 | [How does ChatGPT remember you?](step-10-ai-agents-and-agentic-systems/186-how-does-chatgpt-remember-you.md) | 15 min | [link](https://outcomeschool.com/blog/how-does-chatgpt-remember-you) |
| 187 | [What is MCP (Model Context Protocol)?](step-10-ai-agents-and-agentic-systems/187-what-is-mcp-model-context-protocol.md) | 16 min | [link](https://outcomeschool.com/blog/what-is-mcp-model-context-protocol) |
| 188 | [What are Agent Skills?](step-10-ai-agents-and-agentic-systems/188-what-are-agent-skills.md) | 20 min | [link](https://outcomeschool.com/blog/what-are-agent-skills) |
| 189 | [What is OKF (Open Knowledge Format)?](step-10-ai-agents-and-agentic-systems/189-what-is-okf-open-knowledge-format.md) | 21 min | [link](https://outcomeschool.com/blog/what-is-okf-open-knowledge-format) |
| 190 | [What are Multi-Agent Systems?](step-10-ai-agents-and-agentic-systems/190-multi-agent-systems.md) | 20 min | [link](https://outcomeschool.com/blog/multi-agent-systems) |
| 191 | [What are AI SubAgents?](step-10-ai-agents-and-agentic-systems/191-ai-subagents.md) | 9 min | [link](https://outcomeschool.com/blog/ai-subagents) |
| 192 | [How AI Agents Communicate](step-10-ai-agents-and-agentic-systems/192-how-ai-agents-communicate.md) | 19 min | [link](https://outcomeschool.com/blog/how-ai-agents-communicate) |
| 193 | [How does the Agent-to-Agent (A2A) Protocol work?](step-10-ai-agents-and-agentic-systems/193-agent-to-agent-protocol-a2a.md) | 16 min | [link](https://outcomeschool.com/blog/agent-to-agent-protocol-a2a) |
| 194 | [What is AI Orchestration?](step-10-ai-agents-and-agentic-systems/194-ai-orchestration.md) | 18 min | [link](https://outcomeschool.com/blog/ai-orchestration) |
| 195 | [What is Sakana Fugu? The Technical Report Explained](step-10-ai-agents-and-agentic-systems/195-decoding-sakana-fugu.md) | 33 min | [link](https://outcomeschool.com/blog/decoding-sakana-fugu) |
| 196 | [How do Computer-Use Agents work?](step-10-ai-agents-and-agentic-systems/196-how-do-computer-use-agents-work.md) | 17 min | [link](https://outcomeschool.com/blog/how-do-computer-use-agents-work) |
| 197 | [How do Browser Agents work?](step-10-ai-agents-and-agentic-systems/197-how-do-browser-agents-work.md) | 14 min | [link](https://outcomeschool.com/blog/how-do-browser-agents-work) |
| 198 | [How does a deep research agent work?](step-10-ai-agents-and-agentic-systems/198-deep-research-agent.md) | 14 min | [link](https://outcomeschool.com/blog/deep-research-agent) |
| 199 | [How do Human-in-the-Loop agents work?](step-10-ai-agents-and-agentic-systems/199-human-in-the-loop-agents.md) | 13 min | [link](https://outcomeschool.com/blog/human-in-the-loop-agents) |

## Step 11: Agentic Engineering and Agent Frameworks

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 200 | [What is Harness Engineering?](step-11-agentic-engineering-and-agent-frameworks/200-harness-engineering-in-ai.md) | 12 min | [link](https://outcomeschool.com/blog/harness-engineering-in-ai) |
| 201 | [What is Loop Engineering?](step-11-agentic-engineering-and-agent-frameworks/201-what-is-loop-engineering.md) | 21 min | [link](https://outcomeschool.com/blog/what-is-loop-engineering) |
| 202 | [What is Graph Engineering?](step-11-agentic-engineering-and-agent-frameworks/202-what-is-graph-engineering.md) | 27 min | [link](https://outcomeschool.com/blog/what-is-graph-engineering) |
| 203 | [AI Is Only as Good as Our Definition of Done](step-11-agentic-engineering-and-agent-frameworks/203-ai-is-only-as-good-as-our-definition-of-done.md) | 11 min | [link](https://outcomeschool.com/blog/ai-is-only-as-good-as-our-definition-of-done) |
| 204 | [How does LangChain work?](step-11-agentic-engineering-and-agent-frameworks/204-how-does-langchain-work.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-langchain-work) |
| 205 | [How does LangGraph work?](step-11-agentic-engineering-and-agent-frameworks/205-how-does-langgraph-work.md) | 22 min | [link](https://outcomeschool.com/blog/how-does-langgraph-work) |
| 206 | [How does Claude Code work?](step-11-agentic-engineering-and-agent-frameworks/206-how-does-claude-code-work.md) | 20 min | [link](https://outcomeschool.com/blog/how-does-claude-code-work) |
| 207 | [How does Cursor work?](step-11-agentic-engineering-and-agent-frameworks/207-how-does-cursor-work.md) | 18 min | [link](https://outcomeschool.com/blog/how-does-cursor-work) |

## Step 12: LLM Inference Engineering

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 208 | [LLM Inference Optimization](step-12-llm-inference-engineering/208-llm-inference-optimization.md) | 13 min | [link](https://outcomeschool.com/blog/llm-inference-optimization) |
| 209 | [Prefill vs Decode: LLM Inference Optimization](step-12-llm-inference-engineering/209-prefill-vs-decode-llm-inference-optimization.md) | 35 min | [link](https://outcomeschool.com/blog/prefill-vs-decode-llm-inference-optimization) |
| 210 | [What is Prefill-Decode Disaggregation in LLM Inference?](step-12-llm-inference-engineering/210-prefill-decode-disaggregation.md) | 22 min | [link](https://outcomeschool.com/blog/prefill-decode-disaggregation) |
| 211 | [What is KV Cache in LLMs?](step-12-llm-inference-engineering/211-kv-cache-in-llms.md) | 12 min | [link](https://outcomeschool.com/blog/kv-cache-in-llms) |
| 212 | [What is KV Cache Compression?](step-12-llm-inference-engineering/212-kv-cache-compression.md) | 21 min | [link](https://outcomeschool.com/blog/kv-cache-compression) |
| 213 | [How does an LLM use GPU memory?](step-12-llm-inference-engineering/213-llm-gpu-memory.md) | 14 min | [link](https://outcomeschool.com/blog/llm-gpu-memory) |
| 214 | [What is Paged Attention in LLMs?](step-12-llm-inference-engineering/214-paged-attention-in-llms.md) | 12 min | [link](https://outcomeschool.com/blog/paged-attention-in-llms) |
| 215 | [What is Continuous Batching in LLMs?](step-12-llm-inference-engineering/215-continuous-batching-in-llms.md) | 20 min | [link](https://outcomeschool.com/blog/continuous-batching-in-llms) |
| 216 | [What is Speculative Decoding?](step-12-llm-inference-engineering/216-speculative-decoding.md) | 20 min | [link](https://outcomeschool.com/blog/speculative-decoding) |
| 217 | [What is N-gram Speculation in LLMs?](step-12-llm-inference-engineering/217-n-gram-speculation-in-llms.md) | 20 min | [link](https://outcomeschool.com/blog/n-gram-speculation-in-llms) |
| 218 | [What is Medusa? Multi-Head Speculative Decoding Explained](step-12-llm-inference-engineering/218-decoding-medusa.md) | 11 min | [link](https://outcomeschool.com/blog/decoding-medusa) |
| 219 | [What is EAGLE? Feature-Level Speculative Decoding Explained](step-12-llm-inference-engineering/219-decoding-eagle.md) | 9 min | [link](https://outcomeschool.com/blog/decoding-eagle) |
| 220 | [Multi-Token Prediction (MTP)](step-12-llm-inference-engineering/220-multi-token-prediction-mtp.md) | 15 min | [link](https://outcomeschool.com/blog/multi-token-prediction-mtp) |
| 221 | [How does Model Quantization work?](step-12-llm-inference-engineering/221-how-does-model-quantization-work.md) | 22 min | [link](https://outcomeschool.com/blog/how-does-model-quantization-work) |
| 222 | [How does Model Pruning work?](step-12-llm-inference-engineering/222-model-pruning.md) | 14 min | [link](https://outcomeschool.com/blog/model-pruning) |
| 223 | [How does GGUF work?](step-12-llm-inference-engineering/223-how-does-gguf-work.md) | 21 min | [link](https://outcomeschool.com/blog/how-does-gguf-work) |
| 224 | [How does llama.cpp run LLMs on everyday hardware?](step-12-llm-inference-engineering/224-how-does-llama-cpp-run-llms-on-everyday-hardware.md) | 19 min | [link](https://outcomeschool.com/blog/how-does-llama-cpp-run-llms-on-everyday-hardware) |
| 225 | [How does Ollama work?](step-12-llm-inference-engineering/225-how-does-ollama-work.md) | 18 min | [link](https://outcomeschool.com/blog/how-does-ollama-work) |
| 226 | [How does vLLM work?](step-12-llm-inference-engineering/226-how-does-vllm-work.md) | 22 min | [link](https://outcomeschool.com/blog/how-does-vllm-work) |
| 227 | [How does SGLang work?](step-12-llm-inference-engineering/227-how-does-sglang-work.md) | 25 min | [link](https://outcomeschool.com/blog/how-does-sglang-work) |
| 228 | [How does TensorRT-LLM work?](step-12-llm-inference-engineering/228-how-does-tensorrt-llm-work.md) | 47 min | [link](https://outcomeschool.com/blog/how-does-tensorrt-llm-work) |

## Step 13: Evaluation and Observability

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 229 | [What is LLM Evaluation? Metrics, Benchmarks, and Methods Explained](step-13-evaluation-and-observability/229-llm-evaluation.md) | 20 min | [link](https://outcomeschool.com/blog/llm-evaluation) |
| 230 | [What is perplexity in a language model?](step-13-evaluation-and-observability/230-perplexity-in-language-models.md) | 9 min | [link](https://outcomeschool.com/blog/perplexity-in-language-models) |
| 231 | [What is LLM as a Judge?](step-13-evaluation-and-observability/231-llm-as-a-judge.md) | 20 min | [link](https://outcomeschool.com/blog/llm-as-a-judge) |
| 232 | [How do you evaluate a RAG system?](step-13-evaluation-and-observability/232-rag-evaluation.md) | 16 min | [link](https://outcomeschool.com/blog/rag-evaluation) |
| 233 | [How to Evaluate AI Agents? Metrics, Methods, and Best Practices](step-13-evaluation-and-observability/233-ai-agent-evaluation.md) | 22 min | [link](https://outcomeschool.com/blog/ai-agent-evaluation) |
| 234 | [What is AI Agent Observability? Traces, Spans, and Metrics Explained](step-13-evaluation-and-observability/234-ai-agent-observability.md) | 21 min | [link](https://outcomeschool.com/blog/ai-agent-observability) |

## Step 14: AI Safety and Security

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 235 | [How do LLM Guardrails work?](step-14-ai-safety-and-security/235-how-do-llm-guardrails-work.md) | 14 min | [link](https://outcomeschool.com/blog/how-do-llm-guardrails-work) |
| 236 | [What is Prompt Injection in LLMs and How Do We Defend Against It?](step-14-ai-safety-and-security/236-prompt-injection-in-llms.md) | 34 min | [link](https://outcomeschool.com/blog/prompt-injection-in-llms) |
| 237 | [What is jailbreaking in LLMs?](step-14-ai-safety-and-security/237-jailbreaking-in-llms.md) | 18 min | [link](https://outcomeschool.com/blog/jailbreaking-in-llms) |
| 238 | [What is data poisoning in AI?](step-14-ai-safety-and-security/238-data-poisoning.md) | 16 min | [link](https://outcomeschool.com/blog/data-poisoning) |
| 239 | [How does LLM Watermarking work?](step-14-ai-safety-and-security/239-how-does-llm-watermarking-work.md) | 24 min | [link](https://outcomeschool.com/blog/how-does-llm-watermarking-work) |

## Step 15: Multimodal AI and Generative Models

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 240 | [What is Multimodal AI?](step-15-multimodal-ai-and-generative-models/240-multimodal-ai.md) | 15 min | [link](https://outcomeschool.com/blog/multimodal-ai) |
| 241 | [What is a Vision Transformer (ViT)?](step-15-multimodal-ai-and-generative-models/241-decoding-vision-transformer-vit.md) | 15 min | [link](https://outcomeschool.com/blog/decoding-vision-transformer-vit) |
| 242 | [How do Image Embeddings work?](step-15-multimodal-ai-and-generative-models/242-how-do-image-embeddings-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-do-image-embeddings-work) |
| 243 | [How does a Vision-Language Model (VLM) work?](step-15-multimodal-ai-and-generative-models/243-vision-language-model-vlm.md) | 16 min | [link](https://outcomeschool.com/blog/vision-language-model-vlm) |
| 244 | [What are Diffusion Models and How Do They Generate Images?](step-15-multimodal-ai-and-generative-models/244-diffusion-models.md) | 18 min | [link](https://outcomeschool.com/blog/diffusion-models) |
| 245 | [How does flow matching train a generative model?](step-15-multimodal-ai-and-generative-models/245-flow-matching.md) | 17 min | [link](https://outcomeschool.com/blog/flow-matching) |
| 246 | [How does text-to-video generation work?](step-15-multimodal-ai-and-generative-models/246-text-to-video-generation.md) | 17 min | [link](https://outcomeschool.com/blog/text-to-video-generation) |
| 247 | [What are Generative Adversarial Networks (GANs)?](step-15-multimodal-ai-and-generative-models/247-generative-adversarial-networks.md) | 18 min | [link](https://outcomeschool.com/blog/generative-adversarial-networks) |
| 248 | [What are Variational Autoencoders (VAEs)?](step-15-multimodal-ai-and-generative-models/248-variational-autoencoders.md) | 19 min | [link](https://outcomeschool.com/blog/variational-autoencoders) |
| 249 | [How does Super-Resolution work?](step-15-multimodal-ai-and-generative-models/249-super-resolution.md) | 12 min | [link](https://outcomeschool.com/blog/super-resolution) |
| 250 | [How does NeRF (Neural Radiance Fields) work?](step-15-multimodal-ai-and-generative-models/250-neural-radiance-fields-nerf.md) | 17 min | [link](https://outcomeschool.com/blog/neural-radiance-fields-nerf) |
| 251 | [How does deepfake detection spot AI-generated video?](step-15-multimodal-ai-and-generative-models/251-deepfake-detection.md) | 16 min | [link](https://outcomeschool.com/blog/deepfake-detection) |

## Step 16: AI Infrastructure, Deployment, and System Design

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 252 | [How does a GPU work for Deep Learning?](step-16-ai-infrastructure-deployment-and-system-design/252-how-does-a-gpu-work-for-deep-learning.md) | 24 min | [link](https://outcomeschool.com/blog/how-does-a-gpu-work-for-deep-learning) |
| 253 | [How do CUDA Kernels work?](step-16-ai-infrastructure-deployment-and-system-design/253-how-do-cuda-kernels-work.md) | 23 min | [link](https://outcomeschool.com/blog/how-do-cuda-kernels-work) |
| 254 | [How does a Google TPU work?](step-16-ai-infrastructure-deployment-and-system-design/254-how-does-a-google-tpu-work.md) | 16 min | [link](https://outcomeschool.com/blog/how-does-a-google-tpu-work) |
| 255 | [How does an LPU work?](step-16-ai-infrastructure-deployment-and-system-design/255-how-does-an-lpu-work.md) | 26 min | [link](https://outcomeschool.com/blog/how-does-an-lpu-work) |
| 256 | [How does an NPU work?](step-16-ai-infrastructure-deployment-and-system-design/256-neural-processing-unit-npu.md) | 16 min | [link](https://outcomeschool.com/blog/neural-processing-unit-npu) |
| 257 | [How does distributed training work?](step-16-ai-infrastructure-deployment-and-system-design/257-distributed-training.md) | 19 min | [link](https://outcomeschool.com/blog/distributed-training) |
| 258 | [How does Mixed Precision Training work?](step-16-ai-infrastructure-deployment-and-system-design/258-mixed-precision-training.md) | 16 min | [link](https://outcomeschool.com/blog/mixed-precision-training) |
| 259 | [How does Gradient Checkpointing trade compute for memory?](step-16-ai-infrastructure-deployment-and-system-design/259-gradient-checkpointing.md) | 14 min | [link](https://outcomeschool.com/blog/gradient-checkpointing) |
| 260 | [Cloud vs On-device Model Deployment](step-16-ai-infrastructure-deployment-and-system-design/260-cloud-vs-on-device-model-deployment.md) | 29 min | [link](https://outcomeschool.com/blog/cloud-vs-on-device-model-deployment) |
| 261 | [How does Federated Learning train without raw data?](step-16-ai-infrastructure-deployment-and-system-design/261-federated-learning.md) | 13 min | [link](https://outcomeschool.com/blog/federated-learning) |
| 262 | [How does Model Serving work?](step-16-ai-infrastructure-deployment-and-system-design/262-model-serving.md) | 17 min | [link](https://outcomeschool.com/blog/model-serving) |
| 263 | [How does a Model Registry work?](step-16-ai-infrastructure-deployment-and-system-design/263-model-registry.md) | 15 min | [link](https://outcomeschool.com/blog/model-registry) |
| 264 | [How does a feature store work?](step-16-ai-infrastructure-deployment-and-system-design/264-feature-store.md) | 15 min | [link](https://outcomeschool.com/blog/feature-store) |
| 265 | [How do data drift and concept drift differ?](step-16-ai-infrastructure-deployment-and-system-design/265-data-drift-vs-concept-drift.md) | 12 min | [link](https://outcomeschool.com/blog/data-drift-vs-concept-drift) |
| 266 | [How does shadow deployment work?](step-16-ai-infrastructure-deployment-and-system-design/266-shadow-deployment.md) | 12 min | [link](https://outcomeschool.com/blog/shadow-deployment) |
| 267 | [How do LLMOps and MLOps differ?](step-16-ai-infrastructure-deployment-and-system-design/267-llmops-vs-mlops.md) | 15 min | [link](https://outcomeschool.com/blog/llmops-vs-mlops) |
| 268 | [Android TensorFlow Lite Machine Learning Example](step-16-ai-infrastructure-deployment-and-system-design/268-android-tensorflow-lite-machine-learning-example.md) | 3 min | [link](https://outcomeschool.com/blog/android-tensorflow-lite-machine-learning-example) |
| 269 | [What is LLM Routing? How to Send Each Query to the Right LLM](step-16-ai-infrastructure-deployment-and-system-design/269-llm-routing.md) | 16 min | [link](https://outcomeschool.com/blog/llm-routing) |
| 270 | [How does an LLM Gateway work?](step-16-ai-infrastructure-deployment-and-system-design/270-llm-gateway.md) | 17 min | [link](https://outcomeschool.com/blog/llm-gateway) |
| 271 | [Design a Real-Time Voice AI Agent](step-16-ai-infrastructure-deployment-and-system-design/271-design-a-real-time-voice-ai-agent.md) | 68 min | [link](https://outcomeschool.com/blog/design-a-real-time-voice-ai-agent) |
| 272 | [What is turn-taking in a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/272-what-is-turn-taking-in-a-voice-ai-agent.md) | 17 min | [link](https://outcomeschool.com/blog/what-is-turn-taking-in-a-voice-ai-agent) |
| 273 | [How does endpointing decide when the user has finished speaking?](step-16-ai-infrastructure-deployment-and-system-design/273-endpointing-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/endpointing-in-voice-agents) |
| 274 | [How do silence-based and model-based turn detection differ?](step-16-ai-infrastructure-deployment-and-system-design/274-silence-vs-model-based-turn-detection.md) | 17 min | [link](https://outcomeschool.com/blog/silence-vs-model-based-turn-detection) |
| 275 | [How does Voice Activity Projection (VAP) predict who speaks next?](step-16-ai-infrastructure-deployment-and-system-design/275-voice-activity-projection-vap.md) | 19 min | [link](https://outcomeschool.com/blog/voice-activity-projection-vap) |
| 276 | [How do you train a turn detection model on conversation data?](step-16-ai-infrastructure-deployment-and-system-design/276-turn-detection-model-training.md) | 19 min | [link](https://outcomeschool.com/blog/turn-detection-model-training) |
| 277 | [How does dynamic endpointing adapt to how fast a user talks?](step-16-ai-infrastructure-deployment-and-system-design/277-dynamic-endpointing.md) | 17 min | [link](https://outcomeschool.com/blog/dynamic-endpointing) |
| 278 | [How does a voice agent handle long pauses when the user is thinking?](step-16-ai-infrastructure-deployment-and-system-design/278-long-pauses-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/long-pauses-in-voice-agents) |
| 279 | [How does a voice agent know a phone number or email is not finished yet?](step-16-ai-infrastructure-deployment-and-system-design/279-unfinished-input-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/unfinished-input-in-voice-agents) |
| 280 | [Why does a voice agent cut people off mid-sentence?](step-16-ai-infrastructure-deployment-and-system-design/280-voice-agents-cutting-users-off.md) | 15 min | [link](https://outcomeschool.com/blog/voice-agents-cutting-users-off) |
| 281 | [What is barge-in in a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/281-what-is-barge-in-in-a-voice-ai-agent.md) | 17 min | [link](https://outcomeschool.com/blog/what-is-barge-in-in-a-voice-ai-agent) |
| 282 | [Cascaded vs Speech-to-Speech: How to choose the right voice agent architecture?](step-16-ai-infrastructure-deployment-and-system-design/282-cascaded-vs-speech-to-speech.md) | 16 min | [link](https://outcomeschool.com/blog/cascaded-vs-speech-to-speech) |
| 283 | [How do half-duplex and full-duplex voice agents differ?](step-16-ai-infrastructure-deployment-and-system-design/283-half-duplex-vs-full-duplex-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/half-duplex-vs-full-duplex-voice-agents) |
| 284 | [How does a voice agent tell a real interruption from a cough or background noise?](step-16-ai-infrastructure-deployment-and-system-design/284-interruption-vs-background-noise.md) | 16 min | [link](https://outcomeschool.com/blog/interruption-vs-background-noise) |
| 285 | [What are backchannels, and why should "mm-hmm" not stop the agent?](step-16-ai-infrastructure-deployment-and-system-design/285-backchannels-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/backchannels-in-voice-agents) |
| 286 | [How does a voice agent stop speaking instantly when interrupted?](step-16-ai-infrastructure-deployment-and-system-design/286-stopping-speech-on-interruption.md) | 17 min | [link](https://outcomeschool.com/blog/stopping-speech-on-interruption) |
| 287 | [Why does TTS audio buffering make interruptions slow?](step-16-ai-infrastructure-deployment-and-system-design/287-tts-audio-buffering.md) | 17 min | [link](https://outcomeschool.com/blog/tts-audio-buffering) |
| 288 | [How does a voice agent truncate its memory to only what the user actually heard?](step-16-ai-infrastructure-deployment-and-system-design/288-truncating-context-on-interruption.md) | 17 min | [link](https://outcomeschool.com/blog/truncating-context-on-interruption) |
| 289 | [How does a voice agent recover from a false interruption?](step-16-ai-infrastructure-deployment-and-system-design/289-false-interruption-recovery.md) | 15 min | [link](https://outcomeschool.com/blog/false-interruption-recovery) |
| 290 | [How does a voice agent handle the user and agent talking at the same time?](step-16-ai-infrastructure-deployment-and-system-design/290-overlapping-speech-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/overlapping-speech-in-voice-agents) |
| 291 | [How does a voice agent add its own backchannels like "okay" and "got it"?](step-16-ai-infrastructure-deployment-and-system-design/291-agent-side-backchannels.md) | 16 min | [link](https://outcomeschool.com/blog/agent-side-backchannels) |
| 292 | [How does a full-duplex model learn to stay silent?](step-16-ai-infrastructure-deployment-and-system-design/292-silence-in-full-duplex-models.md) | 17 min | [link](https://outcomeschool.com/blog/silence-in-full-duplex-models) |
| 293 | [How do speech models predict backchannels like "mm-hmm"?](step-16-ai-infrastructure-deployment-and-system-design/293-backchannel-prediction.md) | 17 min | [link](https://outcomeschool.com/blog/backchannel-prediction) |
| 294 | [How does GRPO reinforcement learning improve a full-duplex speech model?](step-16-ai-infrastructure-deployment-and-system-design/294-grpo-for-full-duplex-speech-models.md) | 17 min | [link](https://outcomeschool.com/blog/grpo-for-full-duplex-speech-models) |
| 295 | [How do you build a latency budget for a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/295-voice-agent-latency-budget.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-latency-budget) |
| 296 | [How does the voice-to-voice latency of a voice agent get measured?](step-16-ai-infrastructure-deployment-and-system-design/296-voice-to-voice-latency.md) | 17 min | [link](https://outcomeschool.com/blog/voice-to-voice-latency) |
| 297 | [Why does the time-to-first-audio matter more than total response time?](step-16-ai-infrastructure-deployment-and-system-design/297-time-to-first-audio.md) | 14 min | [link](https://outcomeschool.com/blog/time-to-first-audio) |
| 298 | [How does sentence chunking feed LLM output into TTS faster?](step-16-ai-infrastructure-deployment-and-system-design/298-sentence-chunking-for-tts.md) | 18 min | [link](https://outcomeschool.com/blog/sentence-chunking-for-tts) |
| 299 | [How does a TTS model start speaking before the full sentence arrives?](step-16-ai-infrastructure-deployment-and-system-design/299-streaming-tts.md) | 17 min | [link](https://outcomeschool.com/blog/streaming-tts) |
| 300 | [How does speculative LLM generation start replying before the user finishes?](step-16-ai-infrastructure-deployment-and-system-design/300-speculative-generation-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/speculative-generation-in-voice-agents) |
| 301 | [How do filler phrases hide latency in a voice agent?](step-16-ai-infrastructure-deployment-and-system-design/301-filler-phrases-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/filler-phrases-in-voice-agents) |
| 302 | [How does a voice agent hide the delay of a slow tool call?](step-16-ai-infrastructure-deployment-and-system-design/302-slow-tool-calls-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/slow-tool-calls-in-voice-agents) |
| 303 | [What are audio frames and chunk sizes in a real-time voice pipeline?](step-16-ai-infrastructure-deployment-and-system-design/303-audio-frames-and-chunk-sizes.md) | 16 min | [link](https://outcomeschool.com/blog/audio-frames-and-chunk-sizes) |
| 304 | [Why do sample rates like 8 kHz, 16 kHz, and 24 kHz matter for voice agents?](step-16-ai-infrastructure-deployment-and-system-design/304-sample-rates-for-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/sample-rates-for-voice-agents) |
| 305 | [How do WebRTC and WebSocket differ for voice AI agents?](step-16-ai-infrastructure-deployment-and-system-design/305-webrtc-vs-websocket-for-voice-ai.md) | 16 min | [link](https://outcomeschool.com/blog/webrtc-vs-websocket-for-voice-ai) |
| 306 | [How does the Opus codec compress voice for real-time calls?](step-16-ai-infrastructure-deployment-and-system-design/306-opus-codec.md) | 16 min | [link](https://outcomeschool.com/blog/opus-codec) |
| 307 | [How does a jitter buffer keep voice audio smooth over a bad network?](step-16-ai-infrastructure-deployment-and-system-design/307-jitter-buffer.md) | 16 min | [link](https://outcomeschool.com/blog/jitter-buffer) |
| 308 | [How does packet loss concealment hide missing audio?](step-16-ai-infrastructure-deployment-and-system-design/308-packet-loss-concealment.md) | 17 min | [link](https://outcomeschool.com/blog/packet-loss-concealment) |
| 309 | [How does a voice AI agent answer a phone call?](step-16-ai-infrastructure-deployment-and-system-design/309-phone-calls-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/phone-calls-in-voice-agents) |
| 310 | [How do SIP and RTP carry a phone call to a voice agent?](step-16-ai-infrastructure-deployment-and-system-design/310-sip-and-rtp.md) | 16 min | [link](https://outcomeschool.com/blog/sip-and-rtp) |
| 311 | [Why does phone audio make speech recognition worse?](step-16-ai-infrastructure-deployment-and-system-design/311-phone-audio-and-speech-recognition.md) | 17 min | [link](https://outcomeschool.com/blog/phone-audio-and-speech-recognition) |
| 312 | [How does DTMF keypad input work in a voice agent?](step-16-ai-infrastructure-deployment-and-system-design/312-dtmf-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/dtmf-in-voice-agents) |
| 313 | [How does voicemail and answering machine detection work?](step-16-ai-infrastructure-deployment-and-system-design/313-answering-machine-detection.md) | 16 min | [link](https://outcomeschool.com/blog/answering-machine-detection) |
| 314 | [How does an outbound calling voice agent work?](step-16-ai-infrastructure-deployment-and-system-design/314-outbound-calling-voice-agent.md) | 16 min | [link](https://outcomeschool.com/blog/outbound-calling-voice-agent) |
| 315 | [How does a voice agent transfer a call to a human with context?](step-16-ai-infrastructure-deployment-and-system-design/315-call-transfer-with-context.md) | 18 min | [link](https://outcomeschool.com/blog/call-transfer-with-context) |
| 316 | [How do you write a system prompt for a voice agent, not a chat bot?](step-16-ai-infrastructure-deployment-and-system-design/316-voice-agent-system-prompt.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-system-prompt) |
| 317 | [How does function calling work in a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/317-function-calling-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/function-calling-in-voice-agents) |
| 318 | [How does a voice agent handle structured inputs like dates, numbers, and addresses?](step-16-ai-infrastructure-deployment-and-system-design/318-structured-inputs-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/structured-inputs-in-voice-agents) |
| 319 | [How does a voice agent confirm and correct misheard information?](step-16-ai-infrastructure-deployment-and-system-design/319-confirm-and-correct-in-voice-agents.md) | 18 min | [link](https://outcomeschool.com/blog/confirm-and-correct-in-voice-agents) |
| 320 | [How does a voice agent manage conversation state across a long call?](step-16-ai-infrastructure-deployment-and-system-design/320-conversation-state-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/conversation-state-in-voice-agents) |
| 321 | [How do multi-agent handoffs work in a voice AI system?](step-16-ai-infrastructure-deployment-and-system-design/321-multi-agent-handoffs-in-voice-ai.md) | 17 min | [link](https://outcomeschool.com/blog/multi-agent-handoffs-in-voice-ai) |
| 322 | [How does a voice agent decide when to end the call?](step-16-ai-infrastructure-deployment-and-system-design/322-call-ending-in-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/call-ending-in-voice-agents) |
| 323 | [How does SSML control how a voice agent speaks?](step-16-ai-infrastructure-deployment-and-system-design/323-speech-synthesis-markup-language-ssml.md) | 18 min | [link](https://outcomeschool.com/blog/speech-synthesis-markup-language-ssml) |
| 324 | [How do pronunciation dictionaries fix how TTS says names and brands?](step-16-ai-infrastructure-deployment-and-system-design/324-pronunciation-dictionaries-for-tts.md) | 16 min | [link](https://outcomeschool.com/blog/pronunciation-dictionaries-for-tts) |
| 325 | [How does a TTS model control emotion, speed, and style from a text prompt?](step-16-ai-infrastructure-deployment-and-system-design/325-tts-emotion-and-style-control.md) | 16 min | [link](https://outcomeschool.com/blog/tts-emotion-and-style-control) |
| 326 | [How do you fine-tune a TTS model on a new voice?](step-16-ai-infrastructure-deployment-and-system-design/326-tts-voice-fine-tuning.md) | 16 min | [link](https://outcomeschool.com/blog/tts-voice-fine-tuning) |
| 327 | [How does preference optimization (DPO) fix TTS mistakes?](step-16-ai-infrastructure-deployment-and-system-design/327-dpo-for-tts.md) | 16 min | [link](https://outcomeschool.com/blog/dpo-for-tts) |
| 328 | [How does an ASR model produce partial and final transcripts?](step-16-ai-infrastructure-deployment-and-system-design/328-partial-and-final-transcripts.md) | 15 min | [link](https://outcomeschool.com/blog/partial-and-final-transcripts) |
| 329 | [How does keyword boosting help ASR recognize domain words?](step-16-ai-infrastructure-deployment-and-system-design/329-keyword-boosting-in-asr.md) | 17 min | [link](https://outcomeschool.com/blog/keyword-boosting-in-asr) |
| 330 | [How does contextual biasing teach ASR to recognize rare words?](step-16-ai-infrastructure-deployment-and-system-design/330-contextual-biasing-in-asr.md) | 17 min | [link](https://outcomeschool.com/blog/contextual-biasing-in-asr) |
| 331 | [How do you fine-tune an ASR model on a new domain or accent?](step-16-ai-infrastructure-deployment-and-system-design/331-asr-fine-tuning.md) | 17 min | [link](https://outcomeschool.com/blog/asr-fine-tuning) |
| 332 | [How does chunked attention make a speech encoder stream?](step-16-ai-infrastructure-deployment-and-system-design/332-chunked-attention-in-speech-encoders.md) | 19 min | [link](https://outcomeschool.com/blog/chunked-attention-in-speech-encoders) |
| 333 | [How does the Token-and-Duration Transducer (TDT) speed up speech recognition?](step-16-ai-infrastructure-deployment-and-system-design/333-token-and-duration-transducer-tdt.md) | 16 min | [link](https://outcomeschool.com/blog/token-and-duration-transducer-tdt) |
| 334 | [What is a Spoken Language Model?](step-16-ai-infrastructure-deployment-and-system-design/334-spoken-language-model.md) | 15 min | [link](https://outcomeschool.com/blog/spoken-language-model) |
| 335 | [How does an LLM learn to understand speech with an audio encoder and adapter?](step-16-ai-infrastructure-deployment-and-system-design/335-audio-encoder-and-adapter.md) | 16 min | [link](https://outcomeschool.com/blog/audio-encoder-and-adapter) |
| 336 | [Why do speech LLMs lose reasoning ability compared to text LLMs?](step-16-ai-infrastructure-deployment-and-system-design/336-speech-llm-reasoning-gap.md) | 16 min | [link](https://outcomeschool.com/blog/speech-llm-reasoning-gap) |
| 337 | [Why do low frame-rate codecs make speech LLMs faster?](step-16-ai-infrastructure-deployment-and-system-design/337-low-frame-rate-codecs.md) | 14 min | [link](https://outcomeschool.com/blog/low-frame-rate-codecs) |
| 338 | [How does finite scalar quantization (FSQ) work for speech tokens?](step-16-ai-infrastructure-deployment-and-system-design/338-finite-scalar-quantization-fsq.md) | 16 min | [link](https://outcomeschool.com/blog/finite-scalar-quantization-fsq) |
| 339 | [How does a streaming codec decode audio with low latency?](step-16-ai-infrastructure-deployment-and-system-design/339-streaming-audio-codecs.md) | 16 min | [link](https://outcomeschool.com/blog/streaming-audio-codecs) |
| 340 | [How do you build training data for a speech-to-speech model?](step-16-ai-infrastructure-deployment-and-system-design/340-speech-to-speech-training-data.md) | 15 min | [link](https://outcomeschool.com/blog/speech-to-speech-training-data) |
| 341 | [How does a voice agent handle accents and noisy environments?](step-16-ai-infrastructure-deployment-and-system-design/341-accents-and-noise-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/accents-and-noise-in-voice-agents) |
| 342 | [How does a voice agent detect and switch the user's language mid-call?](step-16-ai-infrastructure-deployment-and-system-design/342-language-switching-in-voice-agents.md) | 16 min | [link](https://outcomeschool.com/blog/language-switching-in-voice-agents) |
| 343 | [How does a voice agent match its tone and emotion to the user?](step-16-ai-infrastructure-deployment-and-system-design/343-emotion-matching-in-voice-agents.md) | 18 min | [link](https://outcomeschool.com/blog/emotion-matching-in-voice-agents) |
| 344 | [How do you evaluate a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/344-voice-agent-evaluation.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-evaluation) |
| 345 | [How do simulated callers test a voice agent automatically?](step-16-ai-infrastructure-deployment-and-system-design/345-simulated-caller-testing.md) | 17 min | [link](https://outcomeschool.com/blog/simulated-caller-testing) |
| 346 | [What metrics matter for a production voice agent?](step-16-ai-infrastructure-deployment-and-system-design/346-voice-agent-metrics.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-metrics) |
| 347 | [How do you debug a bad voice agent call with traces and recordings?](step-16-ai-infrastructure-deployment-and-system-design/347-debugging-voice-agent-calls.md) | 17 min | [link](https://outcomeschool.com/blog/debugging-voice-agent-calls) |
| 348 | [How do guardrails keep a voice agent safe on live calls?](step-16-ai-infrastructure-deployment-and-system-design/348-voice-agent-guardrails.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-guardrails) |
| 349 | [How do you scale a voice AI agent to thousands of concurrent calls?](step-16-ai-infrastructure-deployment-and-system-design/349-scaling-voice-agents.md) | 17 min | [link](https://outcomeschool.com/blog/scaling-voice-agents) |
| 350 | [How do you serve a speech LLM with low latency?](step-16-ai-infrastructure-deployment-and-system-design/350-speech-llm-serving.md) | 17 min | [link](https://outcomeschool.com/blog/speech-llm-serving) |
| 351 | [How does speculative decoding speed up speech token generation?](step-16-ai-infrastructure-deployment-and-system-design/351-speculative-decoding-for-speech-tokens.md) | 14 min | [link](https://outcomeschool.com/blog/speculative-decoding-for-speech-tokens) |
| 352 | [What drives the cost per minute of a voice AI agent?](step-16-ai-infrastructure-deployment-and-system-design/352-voice-agent-cost-per-minute.md) | 17 min | [link](https://outcomeschool.com/blog/voice-agent-cost-per-minute) |

## Step 16: Supporting reads for AI System Design

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 353 | [What is System Design?](step-16b-supporting-reads/353-system-design.md) | 6 min | [link](https://outcomeschool.com/blog/system-design) |
| 354 | [HTTP Request vs HTTP Long-Polling vs WebSocket vs Server-Sent Events](step-16b-supporting-reads/354-http-request-long-polling-websocket-sse.md) | 9 min | [link](https://outcomeschool.com/blog/http-request-long-polling-websocket-sse) |
| 355 | [How do Voice and Video Call work?](step-16b-supporting-reads/355-voice-and-video-call.md) | 5 min | [link](https://outcomeschool.com/blog/voice-and-video-call) |

## Step 17: Frontier Ideas in AI

| # | Note | Read time | Original |
|:-:|:--|:-:|:-:|
| 356 | [What is Joint Embedding Predictive Architecture (JEPA)?](step-17-frontier-ideas-in-ai/356-joint-embedding-predictive-architecture-jepa.md) | 28 min | [link](https://outcomeschool.com/blog/joint-embedding-predictive-architecture-jepa) |
| 357 | [How do World Models work?](step-17-frontier-ideas-in-ai/357-how-do-world-models-work.md) | 22 min | [link](https://outcomeschool.com/blog/how-do-world-models-work) |
| 358 | [What is Recursive Self-Improvement (RSI)?](step-17-frontier-ideas-in-ai/358-what-is-recursive-self-improvement-rsi.md) | 23 min | [link](https://outcomeschool.com/blog/what-is-recursive-self-improvement-rsi) |
