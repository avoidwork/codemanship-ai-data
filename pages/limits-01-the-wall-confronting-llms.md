# The wall confronting large language models

**Authors:** Peter V. Coveney (University College London, University of Amsterdam), Sauro Succi (Italian Institute of Technology, Harvard University, UCL)
**Venue:** arXiv:2507.19703 [cs.AI], 25 Jul 2025 (v2, 30 Jul 2025)
**Category:** Limits of LLMs & Deep Learning

## Summary

This paper shows that the scaling laws which determine LLM performance severely limit their ability to improve the uncertainty of their predictions. Raising their reliability to meet the standards of scientific inquiry is intractable by any reasonable measure. The authors argue that the very mechanism fueling much of LLM learning power — the ability to generate non-Gaussian output distributions from Gaussian input ones — may be at the root of their propensity for error pileup, information catastrophes, and "degenerative AI" behavior.

## Key Findings

- **Scaling exponents are far too small to be sustainable.** The LLM scaling exponents (α ≈ 0.1) are far below those of conventional scientific computing. To reduce error by a factor of 10 requires 10^(1/0.1) = **10 billion** more compute resources. For power consumption (exponent 0.05), it requires an astronomical **10^20** more computing power for just one order better in accuracy.
- **Comparison to Monte Carlo:** A Monte Carlo exponent of 1/2 means reducing error by 10× requires 100× more compute. For LLMs, the same 10× error reduction requires 10^10 more compute. The gap is enormous.
- **The mechanism:** LLMs generate non-Gaussian output distributions from Gaussian inputs. This non-Gaussianity fuels learning but also exposes them to fat-tailed distributions, which require far more data to sample accurately at a given accuracy level — a phenomenon the authors call "Resilience of Uncertainty" (RoU).
- **The Degenerative AI (DAI) causal chain:** Small scaling exponents → non-Gaussian fluctuations → resilience of uncertainty → error pileup → information catastrophe. This is particularly likely for LLMs trained on synthetic/recursive data.
- **Calude-Longo deluge of spurious correlations:** Spurious correlations increase purely as a function of dataset size, regardless of its nature. For a 1024-bit string, the ratio of true to spurious correlations is approximately 10^-39. This is intrinsic and cannot be eradicated by brute force.
- **Loss function is a "pseudo-metric."** LLM loss is a self-supervised learning signal, not an approximation error. Driving loss too low can lead to overfitting or mode collapse. It is not a valid measure of prediction quality.
- **"Potemkin" / holographic accuracy:** LLMs exhibit "the illusion of understanding driven by answers irreconcilable with how any human would interpret a concept" — convergence that appears satisfactory only until one scratches beneath the surface.
- **LLMs lack novelty:** They are all based on the original transformer architecture (8 years old), share similar limitations, and have a limited repertoire. When asked for a random number between 1 and 50, Anthropic's, Google's, and OpenAI's LLMs all produce 27.

## Implications for AI-assisted Development

- **Reliability is fundamentally limited.** The scaling laws make it intractable to raise LLM reliability to scientific standards. The low scaling exponents mean strongly diminishing returns from scaling up.
- **The wall is not a distant concern.** Even if scaling is "wall-free" (positive exponents) for now, the exponents are too small to be sustainable beyond the present. The debate about whether scaling will hit a wall is "comparatively marginal."
- **Agentic AI and reasoning models inherit the same limitations.** Since agentic AI depends on components displaying the same LLM characteristics, sustainable, scalable strategies are "highly unlikely."
- **A more productive path:** Let LLMs do what generative models are meant to do — hallucinate. Channel generative looseness into exploratory value (as AlphaEvolve does, using an LLM to dream up code variants with an evolutionary algorithm guiding selection).
- **The scientific method provides the means to sieve true correlations** from the vast sea of spurious ones through "world models." Sacrificing understanding and insight on the altar of brute force is "doomed to failure."

## Notes

- The authors note LLMs consume ~100 million times more power than the human brain (GWatts vs. ~20 Watts), yet are still three decades short of the brain's 10^15 neural connections.
- GPT-4.5 parameter count speculated at 5-10 trillion (mixture-of-experts, ~600B active parameters); API cost 15-30× higher than GPT-4o.
- References the "information collapse" of self-trained AI models (Shumailov et al., Nature 2024).
