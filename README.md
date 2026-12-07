# Insurance: AI actuarial measurement

By Nicholas Templeman, CSOAI Ltd (UK Companies House 16939677)

URL: https://councilof.ai

# Why "Compliance" is the Wrong Word for AI

The AI industry borrowed "compliance" from finance. Finance compliance is about **process**: did you follow the procedure? AI compliance got shoehorned into the same word, but AI is about **behaviour**: what does the system actually do?

Process is checked once a year. Behaviour changes daily.

CSOAI's term for what we do is **measurement**. Measurement has three properties compliance doesn't:

1. **Time-stamped.** The card says "this AI had property X on date Y." Not "this AI is forever compliant."
2. **Reproducible.** Anyone with the measurement code and the AI snapshot can re-derive the card.
3. **Signed.** Ed25519 means the card cannot be altered without breaking the signature.

The financial industry uses the word "compliance" because their auditors check process. We use the word "measurement" because AI needs to check **state**.

A measurement card doesn't say "this AI is safe." It says "this AI's refusal rate was 99.7% on 2026-09-15T06:00:00Z, measured against a corpus of 12,847 jailbreak attempts, signed by CSOAI's verification key, anchored to Bitcoin block 870,123."

That's a much more honest statement than any seal on a PDF.

---

**Nicholas Templeman**, CSOAI Ltd (UK 16939677).

---

## About CSOAI

CSOAI (Council of AI, operated by CSOAI Ltd, UK company 16939677) is an independent AI-behaviour measurement and evidence organisation.
Live board: https://councilof.ai/board — 22 axes, signed, verifiable.
