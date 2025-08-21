# 📒 Transformers -- Study Notes

## 🔹 Core Idea

-   Transformers solve the **long context problem** of RNNs (which
    forget older words in long sentences).
-   They use **attention**: each word asks *"How related am I to other
    words in this sentence?"*
-   Attention is computed with **Query (Q), Key (K), Value (V)**.
-   To avoid huge values exploding, they **scale & normalize** the
    scores.

------------------------------------------------------------------------

## 🔹 Positional Embeddings

-   Since word order matters ("dog bites man" ≠ "man bites dog"),
    Transformers add **positional embeddings** to word embeddings.
-   This helps the model **know the position of words** in a sentence.

------------------------------------------------------------------------

## 🔹 Multi-Head Attention

-   Instead of one perspective, Transformers use **multiple attention
    heads**.
-   Like asking: *"What if I look at grammar? What if I look at meaning?
    What if I look at position?"*
-   This prevents the model from being like a *father who always agrees
    with the child without checking other viewpoints*.

------------------------------------------------------------------------

## 🔹 Residual Connections + Layer Normalization

-   **Residual connections**: give the model the choice to *"copy input
    forward or change it."*
    -   Helps gradients flow better during backpropagation.
-   **Layer normalization**: stabilizes the range of values → avoids
    exploding/vanishing gradients.

------------------------------------------------------------------------

## 🔹 Masked Language Modeling (MLM)

-   Training trick used in **BERT**.
-   Randomly hide some words, then ask model to guess them.
-   Example: *"The \[MASK\] chased the cat"* → model predicts *"dog"*.
-   Limitation: sometimes the predicted word makes no sense.

------------------------------------------------------------------------

## 🔹 Encoder vs Decoder

-   **Encoder**: good at understanding long input (like a team analyzing
    risks).
-   **Decoder**: good at generating output (like a team leader speaking
    for the group).
-   Together (encoder--decoder): one part understands, the other
    explains.

------------------------------------------------------------------------

## 🔹 Self-Attention vs Cross-Attention

-   **Self-attention**: looks within the same sequence (encoder looks at
    input words, decoder looks at its own outputs so far).
-   **Cross-attention**: decoder looks at **encoder outputs** to guide
    generation.
-   GPT only uses **self-attention (causal, can't peek ahead)** → no
    cross-attention.

------------------------------------------------------------------------

## 🔹 The Transformer Family

Everything comes from the 2017 paper *"Attention is All You Need."*
Different models = different uses:

### 🧩 BERT (Encoder-only)

-   Training: Masked Language Modeling.
-   Best for: **Understanding** (classification, Q&A, sentiment).

### 🧩 GPT (Decoder-only)

-   Training: Next-word prediction (causal).
-   Best for: **Generating** (chat, stories, code).

### 🧩 T5 / BART (Encoder + Decoder)

-   Training: Corrupt text → fix it.
-   Best for: **Summarization, translation, paraphrasing**.

### 🧩 ViT (Vision Transformer)

-   Input: image patches.
-   Best for: **Image classification**.

------------------------------------------------------------------------

## 🔹 Quick Applications

-   **Sentiment classification** → BERT.
-   **Story generation** → GPT.
-   **Summarization** → T5 / BART.
-   **Image recognition** → ViT.
