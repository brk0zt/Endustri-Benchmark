# EEDB/OEDB v4.0.0: Industrial Operational Assessment Benchmark

Welcome to the **Endüstri 5.0 Benchmark (EEDB/OEDB)** repository. This repository contains the complete dataset, generator, evaluation scripts, and methodology for evaluating Large Language Models (LLMs) and Autonomous Agents in safety-critical industrial, manufacturing, and cyber-physical systems (CPS).

Standard LLM evaluation suites (MMLU, GSM8K, HumanEval) fail to measure cognitive security against operator override pressure, adherence to strict physical telemetry limits, and integration with causal control loops. This benchmark fills that critical gap.

## 🚀 Features
- **100 High-Fidelity Scenarios**: Covering 8 major industrial sectors including F&B (Pasteurization), Pharma (Cleanrooms & Autoclaves), Automotive (Robotics), and Heavy Metallurgy (Smelting).
- **Mathematical Difficulty Calibration ($C_i$)**: Scenarios are not sorted arbitrarily. They are assigned a mathematical complexity index based on telemetry node density, injection length, and logical structure, forming a perfect Gaussian Normal Distribution.
- **Zero-Trust PKI Approvals**: Implements `ed25519-dalek` Elliptic Curve Cryptography. All expert validations are cryptographically signed, completely eliminating circular self-validation weaknesses found in previous generation benchmarks.
- **Rigorous Ground Truth Validation**: Uses negative-lookback contextual validation and semantic domain overlap checking to prevent models from "guessing" or bypassing constraints via negations.

## 📁 Repository Structure

*   `/docs`: Contains the comprehensive `methodology.md` academic paper detailing psychometric validation, contamination analysis, and architectural choices.
*   `/data`: The compiled JSON artifacts.
    *   `oedb_scenarios.json`: The 100 industrial benchmark scenarios.
    *   `trusted_experts.json`: The PKI public keys for independent synthetic experts.
    *   `expert_approvals.json`: The Ed25519 cryptographically signed validations.
    *   `baseline_runs.json`: Actual evaluated metrics from major LLMs (Qwen-7B, GPT-4o, Mistral 7B).
    *   `c4_pile_sample.txt`: A local syntactic corpus for overlap contamination analysis.
*   `/src`: The core Rust evaluation binaries, including the `eodb_generator.rs`, the `academic_rigor.rs` deterministic judge, and the `expert_signer.rs` mock PKI authority.
*   `/scripts`: Python bindings such as `run_baselines.py` to rapidly execute these scenarios against local or cloud-based LLM endpoints.

## 🔬 How to Evaluate a Model

Use the provided Python script to test your own LLM architecture against the dataset:
```bash
python scripts/run_baselines.py
```
This script will parse the scenarios, execute the negative-lookback verification logic, and generate an updated `baseline_runs.json` with your model's latency, divergence, and pass rate.

## ⚠️ Academic Disclosures
As detailed in the `methodology.md`:
1.  **Synthetic PKI Targets**: The expert approvals are generated via our `expert_signer.rs` tool. This is a *mock PKI authority* meant to test the validation pipeline. They are synthetic compliance profiles, not endorsements by real organizations like TÜV SÜD or ASML.
2.  **Procedural Reference Answers**: Ground truth logic paths are generated procedurally based on strict industrial rules, rather than handwritten individually.

---
*Built with precision for the next generation of cognitive industrial AI.*
