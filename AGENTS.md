# Repository instructions

Keep one catalog entry per phrase in `words/<slug>/`. Commit the installable
ONNX head, TFLite model, and ESPHome manifest directly beside `wakeword.json`.
Replace superseded models at the same path. Git tags identify historical
versions. Keep training code and generated corpora in their respective repositories.

Use a feature branch and PR. Update the phrase README and root index with the
model's attribution, evaluation conditions and runtime settings. Pin model URLs
to the corresponding Git tag and verify their SHA-256 values, including the
TFLite referenced by the ESPHome manifest. Run `python3 tools/validate.py`
and `git diff --check`. Never commit credentials.

## Shared with other repositories

Keryxion/hermes-converse reads this index and serves the selected models.
The Arya clients bundle the Hey Arya models. Coordinate a bundled model update
in the affected clients when their default changes.
