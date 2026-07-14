# 🧠 ML Interview Concept Bank

The signal in an ML interview isn't reciting definitions — it's explaining **why** and **when**. For each card, the bar is: explain it in your own words + answer one "why/when" follow-up. The tutor drills these as recall cards.

Organized in 5 clusters (matches the [tracker](../progress-tracker.md)). ⭐ = highest-frequency at Google.

---

## Cluster 1 — Fundamentals
- ⭐ **Bias–Variance tradeoff.** Bias = model too rigid, underfits (misses signal). Variance = model too reactive, overfits (memorizes noise). *Follow-up:* how do you diagnose which you have? (train vs val error gap). How do you fix each? (more capacity/features vs more data/regularization).
- ⭐ **Regularization.** L1 (Lasso) → sparsity/feature selection; L2 (Ridge) → shrinks weights smoothly. *Why does L1 give sparsity and L2 not?* (L1's constraint region has corners on the axes; the loss contour is likely to touch a corner → zero weights. L2's circle has no corners.) Also: dropout, early stopping, data augmentation, weight decay.
- ⭐ **Evaluation metrics.** Accuracy (bad for imbalance) · Precision vs Recall (tradeoff, when each matters) · F1 · ROC-AUC vs PR-AUC (PR for imbalance) · confusion matrix. *When do you optimize recall over precision?* (cancer screening, fraud — cost of false negative high).
- ⭐ **Loss functions.** MSE/MAE (regression) · cross-entropy (classification) · hinge (SVM). *Why cross-entropy over MSE for classification?* — the rigorous answer: with softmax outputs, **MSE's gradient keeps a σ′ factor that vanishes exactly when the model is confidently wrong**, so learning stalls; CE + softmax **fuse to gradient (p − y)**, which is largest when wrong, and CE is the MLE under a categorical likelihood. (Full derivation: [gold-standard Q3](../gold-standard-answers.md). "Calibrated with softmax" is *not* a real reason — don't say it.)
- **Calibration.** Raw model scores ≠ true probabilities. **Platt scaling / temperature scaling** recalibrate them — *the* key challenge in Ad-CTR and any thresholded decision. Know reliability diagrams / ECE.
- **Overfitting/underfitting** diagnosis via learning curves. **Cross-validation** (k-fold, why).
- **Class imbalance** — resampling, class weights, threshold moving, focal loss.
- **Feature engineering** — normalization/standardization (why & when), encoding categoricals, handling missing data, leakage.

## Cluster 2 — Classical ML
- **Linear regression** — assumptions, closed-form vs gradient descent.
- ⭐ **Logistic regression** — sigmoid, log-loss, decision boundary. *(Google may ask you to implement it in pure Python.)*
- **Decision trees / Random Forest / Gradient Boosting (XGBoost)** — how splits are chosen (Gini/entropy/info gain), bagging vs boosting, why ensembles reduce variance/bias.
- **SVM** — margin maximization, kernel trick (intuition).
- **kNN** — lazy learner, curse of dimensionality.
- **k-Means / clustering** — objective, how to pick k (elbow/silhouette), limitations. *(Also a pure-Python implement candidate.)*
- **PCA / dimensionality reduction** — variance maximization, when to use.
- **Naive Bayes** — the "naive" independence assumption.
- **Generative vs discriminative** models.

## Cluster 3 — Deep Learning
- ⭐ **Backpropagation** — chain rule over the computation graph. Be able to derive for a 2-layer net.
- **Gradient descent variants** — batch/stochastic/mini-batch; **optimizers**: SGD+momentum, RMSProp, **Adam** (what it adds). *Why Adam?*
- **Activation functions** — sigmoid/tanh (saturation, vanishing gradients) → **ReLU** (why it helped) → GELU/SiLU. *Why did ReLU replace sigmoid in hidden layers?*
- ⭐ **Vanishing/exploding gradients** — causes and fixes (init, residuals, normalization, gating).
- **Initialization** — why zeros fail, Xavier/Kaiming.
- **Normalization** — BatchNorm vs LayerNorm (what each normalizes over; *why transformers use LayerNorm not BatchNorm*).
- **Regularization in DL** — dropout (train vs inference behavior), weight decay.
- **CNNs** — convolution, parameter sharing, pooling, receptive field. **RNN/LSTM/GRU** — sequence modeling, why LSTMs handle long-range better (gates), and their limits (sequential, hard to parallelize).

## Cluster 4 — NLP / Sequence / Transformers
- **Word embeddings** — word2vec/GloVe, what the vector space captures; contextual (BERT) vs static.
- ⭐⭐ **Self-attention** — Q/K/V, `softmax(QKᵀ/√d_k)V`, *why √d_k*, permutation-invariance → need for positional encoding.
- ⭐⭐ **Transformer block** — multi-head attention, FFN, residuals, LayerNorm; encoder vs decoder vs encoder-decoder. *Why did transformers beat RNNs?* (parallelism, long-range via direct attention, scalability).
- ⭐ **Positional encoding** — **RoPE is the 2026 production default** (rotate Q/K by position-dependent angles → relative positions fall out of the dot product, extrapolates better); learned embeddings (what Karpathy's GPT uses) and sinusoidal are the historical footnotes. Know why attention needs *any* position signal (it's permutation-invariant).
- **Contrastive / InfoNCE loss** — pull positives together, push negatives apart; **how two-tower retrieval is trained** (links this cluster to the recs system-design case). In-batch negatives + log-Q correction.
- **BERT vs GPT** — bidirectional MLM (encoder) vs autoregressive (decoder); when each.
- **Seq2seq, beam search, sampling** (temperature, top-k, top-p).

## Cluster 5 — LLM / SOTA (your edge)
- ⭐ **RAG** — retrieval + generation pipeline; chunking, embeddings, vector search, re-ranking; *RAG vs fine-tuning — when each?* (fresh/proprietary knowledge & citations → RAG; behavior/format/style → fine-tune).
- ⭐ **Fine-tuning & PEFT/LoRA** — full FT vs adapters; *why LoRA works* (low-rank weight deltas, few params, no inference latency). RLHF/DPO high level.
- **Inference optimization** — **KV-cache** (what it caches & why it speeds decoding), context window, quantization, batching, speculative decoding; latency vs throughput vs cost.
- **Agents** — tool use, ReAct/planning loops, memory, multi-agent orchestration; *how do you evaluate an agent?*
- ⭐ **Evaluation methodology (2026 focus)** — offline vs online, golden sets, LLM-as-judge (and its pitfalls), guardrails, hallucination detection, monitoring/observability, A/B testing.
- **Scaling laws, MoE, hallucination causes/mitigations, prompt vs context engineering.**
- **Optimizers/training at scale:** **AdamW** (decoupled weight decay — why it beats Adam+L2), gradient clipping, **mixed precision** (bf16 vs fp16, loss scaling), distillation, DPO vs PPO one level deeper than "high level."

## Cluster 5b — Scaling & Serving Math (the AI/ML SWE differentiator)
Google *will* ask you to reason with numbers here. Own these:
- ⭐ **Transformer parameter count.** Per standard block ≈ **12·d²** params (4·d² attention QKVO + 8·d² FFN with 4× hidden). *"Params in a 32-layer, d=4096 model?"* → 32 × 12 × 4096² ≈ **6.4B** (+ embeddings). Be able to do this live.
- ⭐ **FLOPs ≈ 2 × params per token** (forward); training ≈ 6 × params per token (fwd+bwd). Back-of-envelope compute/cost from this.
- ⭐⭐ **KV-cache sizing** — `2 × n_kv_heads × head_dim × n_layers × bytes` per token; multiply by context and batch. *Why decode is memory-bandwidth-bound, not FLOP-bound* → KV memory caps batch, batch caps throughput. Full worked example: [gold-standard Q4](../gold-standard-answers.md).
- **MQA / GQA / MLA** — shrink KV heads to shrink the cache (GQA groups KV heads; MLA = low-rank latent KV).
- **FlashAttention** — tiling + online softmax; it's an **IO reduction** (fewer HBM reads/writes), not fewer FLOPs.
- **Continuous batching / PagedAttention** — block-allocated KV kills fragmentation → higher effective batch/throughput.
- **Speculative decoding** — small draft model proposes, big model verifies; attacks the per-token weight-read cost.

---

## How to practice this bank
1. **Cover the answer.** Read only the term. Explain aloud. Uncover, check.
2. **Chase the "why."** Every card has a follow-up — that's where interviews live.
3. **Connect clusters.** "How does BatchNorm relate to vanishing gradients?" "Why LayerNorm in transformers?"
4. **ML coding — implement primitives (start Week 2, one per weekend — not a Week-4 afterthought).** Google ML coding usually **permits numpy**; the scored skills are **vectorization + numerical hygiene**, not raw Python. Target set with acceptance criteria:
   - Logistic regression w/ batch GD · k-means · kNN · 2-layer MLP forward+backward by hand.
   - ⭐ **Numerically stable softmax + cross-entropy from logits** (max-subtraction, **log-sum-exp**) — a classic Google probe; naive versions overflow/underflow.
   - Single-head → **multi-head causal attention in numpy** · LayerNorm forward · AUC from scores.
   Bar: correct, vectorized, numerically stable, and you can explain each stabilization.
