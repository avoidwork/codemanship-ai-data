# Rethinking the Role of Demonstrations: What Makes In-Context Learning Work?

**URL:** https://aclanthology.org/2022.emnlp-main.759
**Authors:** Sewon Min, Xinxi Lyu, Ari Holtzman, Mikel Artetxe, Mike Lewis, Hannaneh Hajishirzi, Luke Zettlemoyer
**Source:** Proceedings of the 2022 Conference on Empirical Methods in Natural Language Processing (EMNLP 2022), pages 11048–11064, Abu Dhabi, UAE. DOI: 10.18653/v1/2022.emnlp-main.759
**Category:** Context Engineering

## Summary

Large language models (LMs) are able to in-context learn — perform a new task via inference alone by conditioning on a few input-label pairs (demonstrations) and making predictions for new inputs. However, there has been little understanding of how the model learns and which aspects of the demonstrations contribute to end task performance.

## Key Findings & Data

- **Ground truth demonstrations are in fact not required** — randomly replacing labels in the demonstrations barely hurts performance on a range of classification and multi-choice tasks, consistently over **12 different models including GPT-3**.
- **Other aspects of the demonstrations are the key drivers of end-task performance**, including the fact that they provide a few examples of:
  1. the **label space**,
  2. the **distribution of the input text**, and
  3. the **overall format of the sequence**.
- **Conclusion:** The analysis provides a new way of understanding how and why in-context learning works, while opening up new questions about how much can be learned from large language models through inference alone.

## Notes

- This is the paper the source article cites for the claim that LLM inference is more accurate when given examples (demonstrations) rather than just describing what we want — they're pattern-matchers.
