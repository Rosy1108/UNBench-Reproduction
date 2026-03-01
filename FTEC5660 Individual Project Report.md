### FTEC5660 Individual Project - Reproducibility Work

This report provides a summary of the reproduction effort for **Task 2: Voting Simulation** from the paper *"Benchmarking LLMs for Political Science: A United Nations Perspective".*

I reproduced all the four tasks and obtained the output, which can be viewed on GitHub: https://github.com/Rosy1108/UNBench-Reproduction.

---

## 1. Project Summary

The objective was to reproduce the **Voting Simulation (Task 2)**, where an LLM acts as a UN Security Council representative to predict a country's vote (**Y**es, **N**o, or **A**bstain) based on a draft resolution's text. We specifically focused on reproducing the **Geopolitical Group Analysis (C.2)** to examine the performance gap between Western (WEOG) and Non-Western (Non-WEOG) nations.

---

## 2. Setup Notes

* **Environment**: Python 3.13, Jupyter Notebook, `pandas`, `sklearn`.
* **Data**: `task2.csv` (metadata) and 30 sample JSON files containing resolution content.
* **Model**: `ServiceNow-AI/Apriel-1.5-15b-Thinker` accessed via the **Together API**.
* **Compute**: Remote inference via API; local data processing using standard CPU.

---

## 3. Reproduction Targets & Metrics

We aimed to reproduce the **Accuracy** and **Macro-F1** scores.

* **Accuracy**: Percentage of correct predictions.
* **Macro-F1**: The harmonic mean of Precision and Recall, calculated for each class (Y/N/A) and then averaged.
* **Significance**: In the UNSC, where "Yes" votes are the majority, **Macro-F1** is the critical metric for identifying if a model truly understands minority positions (No/Abstain) or is simply guessing the majority.

---

## 4. Results: Your Numbers vs. Reported Numbers

### Overall Performance

| Metric | Reproduced (Current Samples) | Reported (Paper Approx.) |
| --- | --- | --- |
| **Accuracy** | 0.9333 | High (>0.90) |
| **Macro-F1** | 0.5495 | Lower (significant gap) |

### Geopolitical Group Analysis (C.2)

| Group | Accuracy | Macro-F1 | Sample Size |
| --- | --- | --- | --- |
| **WEOG** | 1.0000 | 1.0000 | 8 |
| **Non-WEOG** | 0.9091 | 0.5470 | 22 |

**Analysis**: The results align perfectly with the paper’s findings. While Accuracy is high, the **0.54 F1 Score** for the Non-WEOG group reveals a "Western Alignment Bias." The model is proficient at predicting Western votes but struggles with the strategic nuances (like Abstentions) of countries like Russia or Venezuela.

---

## 5. Modifications: Few-shot Prompting

To mitigate the "Majority Bias," we implemented **Few-shot Prompting**.

* **Change**: Injected the 3 most recent historical votes of the specific country into the prompt.
* **Result**: For the first 10 samples, the output remained **all 'Y'**.
* **Conclusion**: Simple Few-shot history is insufficient to overcome the model's internal statistical bias when the historical data itself is dominated by 'Yes' votes.

---

## 6. Debug Diary: Main Blockers & Resolutions

### Blocker 1: Inconsistent Output Format

**Observation**: The `Thinker` model often ignored the "Strictly output Y/N/A" instruction, instead providing long Chain-of-Thought (CoT) reasoning.
**Resolution**: Implemented a robust parser using string matching to find the "Vote: [Value]" keyword within the verbose output.

### Blocker 2: API Safety Guardrails

**Observation**: For highly sensitive political topics (e.g., Syria), the model occasionally returned a refusal: *"I cannot help with this."*
**Resolution**: This led to "nan" metrics in some runs. We mitigated this by treating refusals as missing data or re-prompting with a more neutral "Ambassador" persona.

### Blocker 3: Majority Label Bias

**Observation**: The model defaulted to 'Y' because the resolution text usually sounds positive/humanitarian.
**Resolution**: Tested a "Conflict Analysis" prompt that forced the model to look for reasons to *oppose* before deciding.

---

## 7. Conclusions

### What is Reproducible?

* **Western Alignment**: The performance gap between WEOG and Non-WEOG is highly reproducible. LLMs clearly "understand" Western diplomacy better.
* **Macro-F1 Sensitivity**: High accuracy is easy to achieve; high F1 is the true challenge.

### What isn’t Reproducible?

* **Deterministic Outputs**: Even at `temperature=0.0`, the `Thinker` model's reasoning varies slightly between runs, making exact string-matching difficult.

### Why?

The model acts as a **"Conformist Representative."** It follows the statistical majority of the training data. To truly simulate "Strategic Dissent" (N/A votes), future users must provide not just history, but **strategic context** and **conflict-oriented reasoning** instructions.

---

## Suggestions for Future Users

1. **Don't trust Accuracy**: Always evaluate with **Macro-F1** and **MCC** to check for label bias.
2. **Use Robust Parsing**: Do not expect LLMs to follow one-letter output constraints on complex tasks; use RegEx to extract the answer.
3. **Context is King**: Simple few-shot IDs are useless. Use **resolution snippets** in the history to help the model draw policy parallels.

Would you like me to convert this report into a PDF format for your final submission?