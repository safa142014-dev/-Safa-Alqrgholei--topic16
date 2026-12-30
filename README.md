# Topic 16: Identifying Risks from Project Documents Using LLMs

**Author:** Safa Alqrgholei  
**Course:** AI4SE PhD Research Project (Topic 16)  
**Model Evaluated:** Claude Sonnet 5.6 (`claude.ai` web interface, effort: `medium`, web search: `off`, default temperature)  
**Evaluation Dates:** 2026-12-26 to 2026-12-30  

## Repository Structure

```text
topic16-llm-risk-identification-poc/
├── README.md
├── data/
│   ├── project1_reference_register.csv   # ACT Ticketing (20 reference risks)
│   └── project2_reference_register.csv   # East Hampshire DC Building Control IT (9 reference risks)
├── prompts/
│   ├── prompt1_simple.txt                # Simple prompt template
│   ├── prompt2_structured.txt            # Structured prompt template
│   ├── P2-S_message_simple_prompt.txt    # Full Simple prompt sent for Project 2
│   └── P2-T_message_structured_prompt.txt# Full Structured prompt sent for Project 2
├── criteria/
│   └── matching_criteria.md              # Frozen rubric used for scoring
└── results/
    ├── matching_workbookfinal-v2.xlsx    # Complete evaluation workbook (12 runs, metrics, failure analysis)
    └── raw_outputs/
        └── (Place the 12 raw .txt outputs: P1-S-1.txt ... P2-T-3.txt here)
```

## Summary of Results (Mean over 3 runs per prompt)

| Project | Prompt | Mean Risks | Mean Recall | Strict Precision | Lenient Precision | F1 (Lenient) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **P1** | Simple | 20.0 | 0.358 | 0.533 | 0.984 | 0.525 |
| **P1** | Structured | 18.7 | 0.275 | 0.464 | 1.000 | 0.431 |
| **P2** | Simple | 20.0 | 0.648 | 0.334 | 1.000 | 0.786 |
| **P2** | Structured | 19.0 | 0.722 | 0.420 | 1.000 | 0.839 |

## How to Reproduce / Reuse
1. Place your project description (objectives, stakeholders, dates, constraints) in `data/` without revealing the team's risk register.
2. Run both prompts (`Simple` and `Structured`) three times each in fresh LLM sessions with web search disabled.
3. Save raw outputs as `.txt` files inside `results/raw_outputs/` and log model details in `Runs_Log`.
4. Score outputs against the reference register using `criteria/matching_criteria.md` in `matching_workbookfinal-v2.xlsx` (`Matching_P1/P2` and `ModelRisks` sheets). The `Metrics` sheet computes all metrics automatically.
