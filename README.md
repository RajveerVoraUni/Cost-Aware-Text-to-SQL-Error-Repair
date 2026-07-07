# CostMaple: Cost-Aware Extension of MapleRepair for Text-to-SQL Error Repair

**DBMS Course Project 17**  
Rajveer Vora | Indian Statistical Institute, Kolkata | April–June 2026

## Foundation Paper

This project builds upon the foundation paper:

> **"A Study of In-Context-Learning-Based Text-to-SQL Errors"**  
> Jiawei Shen, Chengcheng Wan et al. (2025)  
> [arXiv:2501.09310](https://arxiv.org/abs/2501.09310)  

The paper provides the first comprehensive study of errors in ICL-based Text-to-SQL systems, a 29-type error taxonomy, and the **MapleRepair** hybrid repair framework.

## Project Overview

While MapleRepair significantly improves correctness by combining fast rule-based repairs with targeted LLM calls, it still incurs high latency and token costs because the LLM is invoked for many queries (especially semantic errors).

**CostMaple** adds three lightweight extensions to make the repair process more practical and cost-efficient:

1. **Cost-Aware Repair Selector** — Decides whether to use cheap rule-based repair or escalate to LLM based on expected cost and risk.
2. **Semantic Suspicion Detector** — Uses cheap SQL2Text back-translation to flag queries whose meaning may have drifted from the original question.
3. **Adaptive History-Aware Thresholding** — Adjusts decision thresholds per database using observed repair success rates.

## Key Features

- Reduces unnecessary LLM calls while preserving MapleRepair’s strong correctness guarantees.
- Lightweight implementation (<150 lines of Python) — easy to integrate into the original codebase.
- Self-learning behavior: starts with global statistics from the foundation paper and adapts to each database.
- Theoretical analysis and small-scale validation (120 queries) suggest ~40% reduction in latency and token usage under reasonable assumptions.


## Setup & Usage

(Instructions will be added once code is uploaded)

1. Clone the original MapleRepair repository.
2. Add the CostMaple modules.
3. Run with your existing configuration.

## Results

- **Theoretical modeling** (based on published error distributions and latency numbers from Shen et al.):
  - ~40% estimated reduction in average per-query latency and token usage.
- **Small-scale validation** on 120 stratified queries:
  - Selector avoided LLM calls on a significant fraction of cases.
  - Suspicion detector flagged meaningful semantic mismatches.
  - Mis-repair rate remained low.

**Note**: Full-scale experiments on complete BIRD/Spider dev sets were not feasible due to hardware and API cost constraints.

## Limitations

- Projections are theoretical and based on modeling assumptions.
- Semantic suspicion detector depends on the quality of the back-translation verbalizer.
- Adaptive component benefits increase with more usage of the same database.

## Future Work

- Larger-scale evaluation when more resources are available.
- Integration of small learned models for cost estimation.
- Combining with ambiguity detection techniques.

## References

- Shen et al. (2025). A Study of In-Context-Learning-Based Text-to-SQL Errors. arXiv:2501.09310.
- MapleRepair Artifact: https://github.com/NL2SQL-Empirical/NL2SQL_Error_Empirical
