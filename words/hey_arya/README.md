# Hey Arya

Available as an openWakeWord ONNX head and a microWakeWord manifest plus TFLite
model. The shared openWakeWord frontend stays bundled with the client.

The dictionary lists installable artifacts; inclusion is not a device-validation
claim. Both are the models the training repository selects for Hey Arya. The microWakeWord model was replaced on 2026-12-03; arya-esp32 still bundles the previous file until its own PR follows.

- openWakeWord evaluation (`hey_arya`): Selected Arya openWakeWord model: 24/31 owner Arya utterances (22/22 Hey Arya, 2/5 bare Arya), 2/111 negatives. Pair with arya-openwakeword for bare Arya (together 27/31, 2/111).
  Noisy-bar session `bar-all-20261110-quick`: 10/10 intended wakes detected, 3/39 negatives fired.
- microWakeWord evaluation (`hey_arya-e1-libri-r3-microwakeword`, 2026-12-03): trained with LibriSpeech read-speech negatives. At cutoff 0.91 (raw 232): 21/22 owner Hey Arya recordings, 5% of 120 owner negative clips fire, 0.19 false accepts/h on LibriSpeech dev-clean and 0.74/h on test-clean (previous model: 3.17/h and 1.67/h), 96.9% synthetic holdout recall (previous 88.9%). Host replay; on-device validation pending. [Evaluation](https://github.com/Keryxion/wakewords/releases/download/models-2026-12-03/hey_arya-microwakeword-evaluation.md).

The published microWakeWord manifest keeps the previous Hey Arya identity fields
and cutoff 0.91, names the published file `hey_arya-microwakeword.tflite`, adds its
`sha256` and a host-replay calibration block; the `.tflite` is byte-identical to the
training release asset.

Source: openWakeWord from [models-2026-11-17.2](https://github.com/Keryxion/wakewords/releases/tag/models-2026-11-17.2), first published in the training repository as [voice-regression-2026-11-10](https://github.com/Keryxion/wakeword-training/releases/tag/voice-regression-2026-11-10); microWakeWord from [models-2026-12-03](https://github.com/Keryxion/wakewords/releases/tag/models-2026-12-03), first published as [hey_arya-sweeps-2026-12-03](https://github.com/Keryxion/wakeword-training/releases/tag/hey_arya-sweeps-2026-12-03). The previous microWakeWord model stays in models-2026-11-17.2 and [arya-2026-11-13](https://github.com/Keryxion/wakeword-training/releases/tag/arya-2026-11-13).
Evaluation and detector settings: [Hey Arya sweep evaluation](https://github.com/Keryxion/wakewords/releases/download/models-2026-12-03/hey_arya-microwakeword-evaluation.md) (microWakeWord) and [noisy-bar summary](https://github.com/Keryxion/wakeword-training/blob/cd2e0182d421b7563f5b428091046a38ab54c947/evaluations/noisy-bar-2026-11-10-summary.json) (openWakeWord).
License notes: See source attribution; Arya custom heads use noncommercial/share-alike negative features. Trained with kahrendt/microWakeWord on Piper LibriTTS synthetic clips, MIT RIRs, AudioSet and microWakeWord negative sets; datasets include noncommercial/share-alike terms.
