# The Hidden Science Behind LLM Token Limits (And How Million-Token Models Actually Work)

**URL:** https://www.ashisharora.ai/post/the-hidden-science-behind-llm-token-limits-and-how-million-token-models-actually-work
**Author:** Ashish Arora
**Date:** Jun 27, 2025
**Category:** Context Engineering

## Summary

> **Note:** This is a blog post — informational, not peer-reviewed research (as noted in the source article).

This post pulls back the curtain on what really happens when models are challenged with bulky prompts, and why token limits are "physics, not business."

## Key Points & Data

### The myth
- Token limits are not artificial business constraints ("OpenAI/Anthropic artificially restrict context length to charge more"). They are more like the speed of light than a speed limit.

### Token basics
- 1 token ≈ 4 characters in English; 1 token ≈ 0.75 words on average. "Hello, world!" = 4 tokens.
- GPT-4o's 128K token limit ≈ 96,000 words, 192 pages of text, a short novel.

### Quadratic complexity and attention
- **Attention Operations = n²** (where n = number of tokens).
- Context length scaling: 1 page (500 tokens) = 250,000 attention ops (1x); 10 pages (5,000) = 25,000,000 (100x); 100 pages (50,000) = 2,500,000,000 (10,000x); 1000 pages (500,000) = 250,000,000,000 (1,000,000x).
- Standard self-attention has O(n²) time and memory complexity, becoming prohibitive beyond 10K tokens ("Efficient Transformers: A Survey," Tay et al. 2020).
- Models failed to complete training on sequences beyond 20K tokens even with optimization on 32GB V100 GPUs ("Long Range Arena," Tay et al. 2021).

### Memory requirements
- Memory Required ≈ batch_size × n_tokens² × n_layers × precision.
- At 128K tokens, over 16 billion relationships to track per layer, per attention head.
- Storing a single 128K × 128K attention matrix in FP16 requires approximately **32GB**. Modern LLMs have dozens of layers and multiple attention heads, pushing memory into the hundreds of gigabytes range.

### Quality degradation — "Lost in the Middle"
- All models showed a distinctive U-shaped performance curve (Liu et al., 2023).
- **Training data bias:** Most training data consists of short texts — web pages (~3K tokens), news articles (~1K tokens), social media posts. When 99% of training examples are under 8K tokens, models become specialists in short-form content.
- **Positional encoding limitations:** Positional encodings degrade over distance. At position 75,000, the model can't reliably distinguish if a token is at position 75,000 or 74,500.
- **Attention dilution:** Attention weights must sum to 1.0. 1K context: each token gets ~0.1% average attention; 100K context: ~0.001%; 1M context: ~0.0001%.
- **The Reversal Curse:** Models trained on "A is B" facts often cannot infer "B is A." In a 100K token context, the model effectively creates one-way information highways.
- **Scaling laws:** Doubling context from 32K to 64K yields minimal gains while quadrupling costs. Beyond ~32K tokens, you're essentially paying exponentially more for logarithmically smaller improvements.

### How million-token models actually work
- **Meta's Llama 4:** Interleaved Rotary Positional Encoding (iRoPE) — alternates between layers with and without positional embeddings.
- **Google's Gemini:** Ring Attention (circular pipeline across multiple GPUs; no single GPU holds the entire matrix) and Mixture of Depths (a lightweight router decides which tokens get full computational treatment; can reduce computation by 40-60%).
- **OpenAI's GPT-4.1:** Focused on training the model to handle long contexts better — finding information buried in massive documents, multi-hop reasoning across distant text, maintaining coherence across millions of tokens. In the MRCR benchmark, GPT-4.1 can reliably find "the third poem about tapirs" even when surrounded by similar distractors across a million-token context.

### The iron law
- **"Long context, high quality, or low cost — pick two."**
- None of these innovations truly "solve" the quadratic attention problem.

### Hidden trade-offs
- The "Lost in the Middle" problem persists.
- Inconsistent performance across content types: technical documentation and code suffer more degradation than narrative text; structured data shows the steepest decline.
- Unpredictable latency and new failure modes: attention drift, context poisoning (early errors compound throughout processing), extreme variance (2-minute median, but 15+ minute tail).
