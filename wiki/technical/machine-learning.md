---
title: Machine Learning
created: 2026-04-06
updated: 2026-05-07
type: concept
tags: [ml, technical]
confidence: high
---

# Machine Learning

Core principles and patterns from production ML systems.

---

## Principles

1. **Compression over accumulation**: Unify toward single models. Remove features, don't add them. See [[compression]], [[simplicity]].

2. **Transfer over from-scratch**: Pre-train on broad, fine-tune on specific. See [[transfer-learning]].

3. **Parity over performance**: A slightly less accurate model you can trust over a high-performing model that behaves differently in production. See [[parity]].

4. **Native over custom**: Standard implementations tested by thousands. Custom transforms create parity failure surface. See [[simplicity]].

5. **TDD for ML**: Object orientation, test-driven development, backwards problem solving. See [[podcast-0006-ml-for-grown-ups]].

---

## The McDonaldization of ML

Extractive mindsets, churning undifferentiated experiments without synthesis. The opposite of [[compression]].

Resistance: intimate craftsmanship. Knowing your data, your model, your deployment. Fewer experiments, deeper understanding.

---

## Connected Pages

[[data-science]] · [[software-engineering]] · [[compression]] · [[transfer-learning]] · [[parity]] · [[simplicity]] · [[podcast-0006-ml-for-grown-ups]]
