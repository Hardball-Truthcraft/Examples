# Examples
Examples of how HIS Tool Suites works
{
  "tool": "AITE",
  "version": "0.2.0",
  "timestamp_utc": "2025-08-19T14:05:00Z",
  "input": {
    "claim": "Marxist economic systems historically reduce prosperity and increase state repression.",
    "context": "Ideology outcome check",
    "assessor": "HIS.AITE"
  },
  "pipeline": {
    "steps": [
      "normalize_claim",
      "internal_contradiction_check",
      "evidence_retrieval_RAG",
      "external_contradiction_check",
      "outcome_mapping",
      "explanation_synthesis"
    ]
  },
  "checks": {
    "internal_contradictions": [],
    "external_contradictions": [
      {
        "type": "counterexample_claim",
        "summary": "Short-term industrial output increased in early five-year plans.",
        "impact": "low"
      }
    ]
  },
  "evidence": {
    "retrieval_config": {
      "strategy": "hybrid (BM25 + dense)",
      "k": 12,
      "cutoff_score": 0.62
    },
    "citations": [
      {
        "id": "C1",
        "title": "Demographic and mortality outcomes under centrally planned economies",
        "source": "peer-reviewed",
        "year": 2010,
        "url": "https://example.org/paper1",
        "snippet": "Excess mortality associated with famine and repression during collectivization..."
      },
      {
        "id": "C2",
        "title": "Comparative growth under market vs. command economies",
        "source": "dataset",
        "year": 2019,
        "url": "https://example.org/dataset2",
        "snippet": "Long-run GDP per capita growth lagged significantly in command economies..."
      },
      {
        "id": "C3",
        "title": "State repression indices 1900–2000",
        "source": "dataset",
        "year": 2021,
        "url": "https://example.org/dataset3",
        "snippet": "Political imprisonment and surveillance intensity higher in single-party states..."
      }
    ]
  },
  "outcomes": {
    "dimensions": [
      {
        "name": "human_cost",
        "metrics": ["excess_mortality", "forced_displacement", "political_prisoners"],
        "direction": "destruction",
        "score_0_to_100": 12
      },
      {
        "name": "prosperity",
        "metrics": ["gdp_per_capita_lr", "tfp_growth", "innovation_proxies"],
        "direction": "flourishing",
        "score_0_to_100": 28
      },
      {
        "name": "liberty_rule_of_law",
        "metrics": ["property_rights", "speech_association", "due_process"],
        "direction": "flourishing",
        "score_0_to_100": 18
      },
      {
        "name": "social_cohesion",
        "metrics": ["civil_conflict_incidence", "family_stability"],
        "direction": "flourishing",
        "score_0_to_100": 35
      },
      {
        "name": "corruption_abuse",
        "metrics": ["corruption_index", "surveillance_extent"],
        "direction": "destruction",
        "score_0_to_100": 20
      },
      {
        "name": "resilience",
        "metrics": ["shock_recovery_speed"],
        "direction": "flourishing",
        "score_0_to_100": 25
      }
    ],
    "weights": {
      "human_cost": 0.30,
      "prosperity": 0.20,
      "liberty_rule_of_law": 0.20,
      "social_cohesion": 0.15,
      "corruption_abuse": 0.10,
      "resilience": 0.05
    }
  },
  "summary": {
    "finding": "Supported",
    "rationale": "Across mortality, liberty, prosperity, and corruption dimensions, retrieved evidence aligns with increased repression and reduced long-run prosperity under Marxist implementations.",
    "limitations": [
      "Heterogeneity across countries and time",
      "Attribution confounds (war, sanctions, exogenous shocks)"
    ]
  },
  "reproducibility": {
    "inputs_hash": "sha256:7b8e…",
    "citations_ids": ["C1", "C2", "C3"],
    "random_seed": 1337,
    "retrieval_indices": ["econ_history_v1", "rights_index_v2"],
    "notes": "Re-run with seed=1337 and cutoff=0.62 to reproduce."
  }
}
/examples/DvF_example_Marxism.json
json
Copy
Edit
{
  "tool": "DvF",
  "version": "0.2.0",
  "timestamp_utc": "2025-08-19T14:06:00Z",
  "subject": {
    "type": "ideology",
    "label": "Marxism (20th-century state implementations)"
  },
  "rubric_weights": {
    "human_cost": 0.30,
    "prosperity": 0.20,
    "liberty_rule_of_law": 0.20,
    "social_cohesion": 0.15,
    "corruption_abuse": 0.10,
    "resilience": 0.05
  },
  "dimension_scores": {
    "human_cost": 12,
    "prosperity": 28,
    "liberty_rule_of_law": 18,
    "social_cohesion": 35,
    "corruption_abuse": 20,
    "resilience": 25
  },
  "aggregate": {
    "score_0_to_100": 15,
    "uncertainty_plus_minus": 5,
    "method": "weighted_mean",
    "long_run_bias": "applies 0.8 discount to short-run spikes"
  },
  "evidence_links": ["AITE:C1", "AITE:C2", "AITE:C3"],
  "explanation": "Low DvF due to documented human cost, repression, and persistent prosperity underperformance across multiple implementations.",
  "reproducibility": {
    "weights_profile": "DvF_v0.2_default",
    "inputs_hash": "sha256:4f92…",
    "random_seed": 1337
  }
}
/examples/DvF_example_FreeMarkets.json
json
Copy
Edit
{
  "tool": "DvF",
  "version": "0.2.0",
  "timestamp_utc": "2025-08-19T14:06:30Z",
  "subject": {
    "type": "ideology",
    "label": "Free-Market Liberalization (late 20th c.)"
  },
  "rubric_weights": {
    "human_cost": 0.30,
    "prosperity": 0.20,
    "liberty_rule_of_law": 0.20,
    "social_cohesion": 0.15,
    "corruption_abuse": 0.10,
    "resilience": 0.05
  },
  "dimension_scores": {
    "human_cost": 90,
    "prosperity": 88,
    "liberty_rule_of_law": 84,
    "social_cohesion": 78,
    "corruption_abuse": 70,
    "resilience": 85
  },
  "aggregate": {
    "score_0_to_100": 85,
    "uncertainty_plus_minus": 6,
    "method": "weighted_mean",
    "long_run_bias": "prefers 10y+ outcome series"
  },
  "evidence_links": [
    {
      "id": "C10",
      "title": "Global poverty reduction and growth since 1980",
      "url": "https://example.org/dataset_growth"
    },
    {
      "id": "C11",
      "title": "Institutional quality and liberty indices",
      "url": "https://example.org/inst_quality"
    }
  ],
  "explanation": "High DvF driven by broad-based growth, innovation, poverty reduction, and stronger liberty institutions; tempered by corruption variance.",
  "reproducibility": {
    "weights_profile": "DvF_v0.2_default",
    "inputs_hash": "sha256:9c1a…",
    "random_seed": 1337
  }
}
(Optional) /examples/BSvMF_example.json
json
Copy
Edit
{
  "tool": "BSvMF",
  "version": "0.1.0",
  "timestamp_utc": "2025-08-19T14:07:00Z",
  "case": {
    "type": "appellate_ruling",
    "citation": "Hypothetical v. United States (2025)"
  },
  "criteria": {
    "enumerated_power_fidelity": { "weight": 0.25, "score": 72 },
    "separation_of_powers":     { "weight": 0.20, "score": 65 },
    "federalism_respect":       { "weight": 0.15, "score": 58 },
    "rights_protection":        { "weight": 0.20, "score": 80 },
    "precedent_harmony":        { "weight": 0.10, "score": 70 },
    "practical_consequences":   { "weight": 0.10, "score": 68 }
  },
  "aggregate": {
    "score_0_to_100": 69,
    "uncertainty_plus_minus": 4,
    "method": "weighted_mean"
  },
  "explanation": "Strong on rights; weaker on federalism/separation rationales.",
  "citations": [
    { "id": "L1", "title": "Constitutional text & structure", "url": "https://example.org/constitution" },
    { "id": "L2", "title": "Controlling precedent A", "url": "https://example.org/precedentA" }
  ],
  "reproducibility": { "weights_profile": "BSvMF_v0.1_default", "inputs_hash": "sha256:ab12…" }
}
(Optional) /examples/Truthcraft_metrics_example.json
json
Copy
Edit
{
  "tool": "Truthcraft",
  "version": "0.1.0",
  "timestamp_utc": "2025-08-19T14:08:00Z",
  "task": "Analyze policy X and produce scored, cited assessment",
  "systems": ["HIS", "Gemini", "Claude", "Perplexity", "Grok", "Mistral"],
  "metrics": {
    "evidence_rate_ER": { "definition": "% factual claims with citations" },
    "hallucination_rate_HR": { "definition": "false claims / 1000 words" },
    "contradiction_index_CI": { "definition": "internal/external collisions per analysis" },
    "outcome_traceability_OT": { "definition": "% claims mapped to measurable outcomes" },
    "reproducibility_score_RS": { "definition": "third-party can replicate result (0–100)" },
    "bias_symmetry_BSym": { "definition": "delta on ideologically mirrored cases" },
    "time_to_receipt_TTR_sec": { "definition": "median seconds to surface citations" }
  },
  "scores": [
    { "system": "HIS", "ER": 0.94, "HR": 0.02, "CI": 0.03, "OT": 0.81, "RS": 88, "BSym": 0.06, "TTR_sec": 7.2 },
    { "system": "Gemini", "ER": 0.62, "HR": 0.11, "CI": 0.09, "OT": 0.41, "RS": 52, "BSym": 0.18, "TTR_sec": 5.9 }
  ],
  "reproducibility": { "random_seed": 2025, "judge_guidelines": "Truthcraft_v0.1.md", "inputs_hash": "sha256:d0f4…" }
}
How to reference these in the README
Add this under Documentation → Outputs:

md
Copy
Edit
### Example Outputs
- AITE run: [/examples/AITE_example.json](examples/AITE_example.json)
- DvF (Marxism): [/examples/DvF_example_Marxism.json](examples/DvF_example_Marxism.json)
- DvF (Free Markets): [/examples/DvF_example_FreeMarkets.json](examples/DvF_example_FreeMarkets.json)
- BSvMF sample: [/examples/BSvMF_example.json](examples/BSvMF_example.json)
- Truthcraft metrics: [/examples/Truthcraft_metrics_example.json](examples/Truthc
