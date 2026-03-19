# Recipe: PII Detector & Anonymizer

> **Difficulty:** 🟡 Intermediate · **Time:** ~10 min · **Tags:** `pii`, `presidio`, `privacy`, `anonymization`
> **Colab Advantage:** 🔒 Sandboxed — process sensitive data without risk to local machine

## 🎯 Goal
Detect and **anonymize personally identifiable information** — names, emails, SSNs, credit cards, addresses — in any text or dataset.

## 📝 Prompt Template
```
Using Colab MCP, create a PII detection notebook.
1. Install presidio-analyzer, presidio-anonymizer
2. Detect: Scan text for PII entities (16+ types)
3. Anonymize: Replace, mask, hash, or encrypt PII
4. Batch: Process entire CSV/DataFrame columns
5. Custom: Add domain-specific PII patterns (employee IDs, etc.)
6. Report: PII exposure report (types found, severity, locations)
7. Export: Anonymized dataset + PII audit report
```

## 💻 Key Output
```python
from presidio_analyzer import AnalyzerEngine
analyzer = AnalyzerEngine()
results = analyzer.analyze(text="Call John at john@email.com or 555-0123")
# Found: PERSON ("John"), EMAIL ("john@email.com"), PHONE ("555-0123")
# Anonymized: "Call <PERSON> at <EMAIL> or <PHONE>"
# Batch: 10,000 records scanned, 847 PII instances found, all anonymized ✅
```

## 🔗 Related: [Synthetic Data Generator](synthetic-data-generator.md) · [Data Quality Check](../automation/data-quality-check.md)
---
← [Back to Catalog](../../README.md#-recipe-catalog)
