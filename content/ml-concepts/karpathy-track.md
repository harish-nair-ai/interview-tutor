# 🤖 AI/ML Build-Track — Karpathy Zero → Hero

**Philosophy:** you don't *really* understand a neural net until you've built one from scratch and watched the gradients flow. This track takes you MLP → transformer → GPT by **building each yourself**. It doubles as interview gold: you'll be able to derive backprop, attention, and normalization from first principles.

Course: https://karpathy.ai/zero-to-hero.html · Code: https://github.com/karpathy/nn-zero-to-hero

> **Do, don't watch.** For each episode: watch a segment → pause → reproduce the code yourself → make it work → then teach-back the key idea in one paragraph from memory.

## ⏱️ Reality check: budget (the full series is ~18h of video — you will NOT build all of it)

You have ~1h weekday evenings. **Build only the two that are interview gold; watch the rest at speed.**

| Ep | Mode | Budget |
|---|---|---|
| **1 — micrograd** | 🔨 **BUILD fully** (backprop derivation = gold) | Weekend, ~4–5h |
| 2 — bigram | 👀 Watch @1.5–2×, take notes | ~1h |
| 3 — MLP | 🔨 Fast build (it's a mini ML-fundamentals course) | ~2–3h |
| 4 — BatchNorm/activations | 👀 Watch @1.5–2×, note the diagnostics | ~1.5h |
| 5 — WaveNet | ✂️ **Cut** (nice-to-have, not interview-critical) | — |
| **6 — Build GPT** | 🔨 **BUILD fully** (attention = the centerpiece) | Weekend, ~6–8h |
| 7–8 — tokenizer/GPT-2 | 👀 Skim for concepts only | ~1h |

**Bottom line: build Ep 1 and Ep 6. Everything else is watch-and-note.** Depth on backprop + attention beats shallow exposure to all eight.

---

## Episode map & what to extract

### Ep 1 — micrograd (backprop from scratch) · *Week 1*
- **Build:** a scalar autograd engine (`Value` class) with `+`, `*`, `tanh`, and `.backward()`.
- **Extract for interviews:** what a derivative/gradient *is*; the **chain rule** as local-gradient × upstream-gradient; why backprop is just topological-order chain rule; vanishing/exploding gradients intuition.
- **Teach-back:** "Explain backprop through a 2-layer MLP on paper."

### Ep 2 — makemore: bigram · *Week 1*
- **Build:** a bigram character model two ways — (1) counting, (2) a single-layer neural net trained with gradient descent. Show they converge to the same thing.
- **Extract:** what a language model *is* (next-token probability); negative log-likelihood loss; softmax; one-hot encoding; smoothing.

### Ep 3 — makemore: MLP · *Week 2*
- **Build:** a multi-layer perceptron char model (Bengio 2003 style) with embeddings.
- **Extract:** **train/dev/test splits**, over/underfitting, **learning-rate finding**, minibatches, embedding tables, hyperparameter tuning. This episode *is* a mini ML-fundamentals course.

### Ep 4 — makemore: BatchNorm, activations & gradients · *Week 2*
- **Build:** diagnose dead neurons, saturated tanh, then add **BatchNorm**; inspect activation/gradient statistics.
- **Extract:** **why initialization matters** (Kaiming), why deep nets are finicky, what **BatchNorm/LayerNorm** actually do and why, the role of nonlinearities.

### Ep 5 — makemore: WaveNet / conv-style hierarchy · *Week 2–3*
- **Build:** a deeper, tree-structured (dilated-conv-like) model.
- **Extract:** hierarchical feature learning; parameter sharing; how CNNs relate; `torch.nn` module abstractions.

### Ep 6 — Build GPT from scratch (the centerpiece) · *Week 3*
- **Build:** a decoder-only transformer: token+positional embeddings → masked **multi-head self-attention** → feed-forward → residuals + LayerNorm → LM head. Train it on tiny Shakespeare.
- **Extract (memorize cold):**
  - **Self-attention:** Q, K, V; `softmax(QKᵀ/√d_k)·V`; *why divide by √d_k* (keep variance ~1, avoid softmax saturation).
  - **Multi-head:** parallel attention subspaces, then concat + project.
  - **Positional encoding:** why order needs to be injected (attention is permutation-invariant).
  - **Causal mask:** decoder can't peek at future tokens.
  - **Residual + LayerNorm:** enable deep stacks; pre-norm vs post-norm.
- **Teach-back:** whiteboard the full transformer block and the attention formula, explain each term.

### Ep 7–8 — Tokenizer (BPE) & GPT-2 reproduction · *Week 3–4 (skim for intuition)*
- **Extract:** what **tokenization** is (BPE), why vocab size matters, how real GPT-2 scales the same block. Don't rebuild fully — understand conceptually.

---

## From here to SOTA (Week 4 — your applied-LLM edge)
Karpathy gets you to a working GPT. Layer on the modern stack you already touch at work — and can now explain from *first principles*:
- **RAG** — retrieval + generation; chunking, embeddings, vector DB, re-ranking; when RAG vs fine-tuning.
- **Fine-tuning** — full vs **PEFT/LoRA** (low-rank adapters: why they're cheap and effective); RLHF/DPO at a high level.
- **Inference** — **KV-cache**, context-window limits, quantization, batching, latency/cost tradeoffs.
- **Agentic** — tool use, planning loops, multi-agent orchestration, eval of agent trajectories.
- **Evaluation** — the 2026 refrain: *"evaluation methodology is the new system design."* Offline vs online, LLM-as-judge, guardrails, monitoring.

Cross-reference the [concept bank](concept-bank.md) for crisp interview answers on all of the above.
