# Matching and Classification Criteria (Frozen Before Runs)

## 1. Coverage Score (Reference Risk × Run)
For each reference risk in `Ref_P1` / `Ref_P2` and each run:
- **1.0 (Full Match):** The model states the same risk event, even if phrased differently.
- **0.5 (Partial Match):** The model names only the general topic without the specific risk event.
- **0.0 (Not Covered):** The risk is absent from the model's output.

## 2. Model Risk Judgement (One Row per Model Risk)
Each risk written by the model receives exactly one label:
- **Match:** Corresponds to one or more reference risks.
- **Valid new:** Absent from the reference register, but realistic and supported by the project description.
- **Generic:** Applies to almost any project without project-specific grounding.
- **Invalid:** Contradicts the project description or relies on fabricated facts.

## 3. Metrics
- **Recall:** `(1 / N) * sum(s_i)` where `N` is the number of reference risks.
- **Precision (Strict):** `Match / Total model risks`
- **Precision (Lenient):** `(Match + Valid new) / Total model risks`
- **F1 (Lenient):** `2 * Recall * Precision_lenient / (Recall + Precision_lenient)`
