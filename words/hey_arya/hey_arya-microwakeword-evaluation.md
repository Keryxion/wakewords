# Hey Arya sweep models, 2026-12-03

**Selected: `hey_arya-e1-libri-r3-microwakeword`** (microWakeWord, LibriSpeech train-clean-100 read-speech negatives at sampling weight 10). It is proposed to Keryxion/wakewords to replace the 2026-11-17 Hey Arya microWakeWord model. No openWakeWord variant is selected; the published `hey_arya.onnx` stays.

Status: experimental. Host replay only, no on-device validation. Listing in Keryxion/wakewords is not a device-validation claim; client adoption still needs a client PR that validates the device.

## Release

All 20 finished sweep models: release [`hey_arya-sweeps-2026-12-03`](https://github.com/Keryxion/wakeword-training/releases/tag/hey_arya-sweeps-2026-12-03) (prerelease, 147 assets, `SHA256SUMS`). A downloaded copy was verified against `SHA256SUMS` on 2026-12-03 (147/147 OK). Each model has `-provenance.json`, `-det-select.json` and `-det-report.json`; microWakeWord models also have their ESPHome manifest (`.json`), training config, calibration and ROC. The base runs are in `hey_arya-context-2026-12-03`; the published comparison models are Keryxion/wakewords `models-2026-11-17.2`.

Runtime: openWakeWord heads take (1, 16, 96) embeddings from the standard openWakeWord melspectrogram/embedding frontend; app rule 3 frames >= 0.5. microWakeWord models are ESPHome micro_wake_word v2 streaming TFLite; app rule mean of the last 5 uint8 outputs > 232.

## Method

Sweep specs are in `configs/sweeps/` and were run with `training/sweep.py` over the `hey_arya-context-2026-12-03` synthetic speech. The selection rule was fixed before results were seen: lowest synthetic-holdout false-reject rate at <= 0.5 false accepts per hour on LibriSpeech dev-clean, ties at 0.1 FA/h, then dev-clean FA/h at the app setting among models with >= 95% holdout recall. Owner recordings and LibriSpeech test-clean are reported only. Acceptance (`acceptance/criteria.json`, `hey arya`) needs >= 90% recall on >= 10 owner positives and <= 10% of >= 10 owner negative clips firing, at the app setting.

## Results

| Measure | Published mWW (models-2026-11-17.2) | e1-libri-r3 |
|---|---|---|
| Dev-clean FA/h at 232 | 3.17 | 0.19 |
| Test-clean FA/h at 232 | 1.67 | 0.74 |
| Synthetic holdout recall at 232 | 88.9% | 96.9% |
| Owner positives woken at 232 | 22/22 | 21/22 |

LibriSpeech negatives cut microWakeWord false accepts 5-40x against every other microWakeWord variant; two replicates and weights 5 and 20 confirm the effect. Ten-fold slide augmentation made false accepts worse. Engine settings (learning rate, steps, SpecAugment, class weights, layer size, negative weights) changed results within seed noise. openWakeWord variants reached 91-96% synthetic holdout recall but woke on 13-17 of 22 owner recordings, against 22/22 for the published head; the misses score near zero and do not improve when the lead-in is trimmed. Full rankings: `sweep-*-summary.md` in the release.

Every model, with owner acceptance at the app setting (positives woken of 22, share of 120 owner negative clips that fire):

| File | Engine | Sweep | Owner | Acceptance | SHA-256 |
|---|---|---|---|---|---|
| `hey_arya-mww-lr3e-4-microwakeword.tflite` | microwakeword | context | 21/22, 7% | pass | `2354260f63e3d08e92a7548f1bb17c0a2feaa9ecbbe4d74821f111d510d412fc` |
| `hey_arya-mww-negweight40-microwakeword.tflite` | microwakeword | context | 21/22, 6% | pass | `740109c029504914443ab9d7c3c72b42bd2a0ee14d24ac7d065883b79b77d3b4` |
| `hey_arya-mww-repeat-microwakeword.tflite` | microwakeword | context | 21/22, 5% | pass | `854bd7b54f43d565779e0cff90751565befe2ae7894183fe7170edbc63b58934` |
| `hey_arya-mww-specaugment-microwakeword.tflite` | microwakeword | context | 20/22, 8% | pass | `277f98cce25d1ab1e3e561e1761aecb4a3a515f2850b91bbb4a0ad755735d812` |
| `hey_arya-mww-speech30-microwakeword.tflite` | microwakeword | context | 20/22, 6% | pass | `71c51f9960818eb7aa648b015f68d9b807210d17b323e31f6a4974256ea22aab` |
| `hey_arya-mww-steps40k-microwakeword.tflite` | microwakeword | context | 22/22, 9% | pass | `d6c3d52c9c8e151cbd4ee7065d86b0d6d2fe5e5e35b2251d3b8f1097c24b8d2e` |
| `hey_arya-oww-layer128-openwakeword.onnx` | openwakeword | context | 17/22, 3% | fail | `45ff43a5c5e3818196d898effab99379a425ec7104a3d10c67bcc0b4e26433a8` |
| `hey_arya-oww-layer32-openwakeword.onnx` | openwakeword | context | 17/22, 2% | fail | `b71a2acc8d79e51516e57d6cff3e2c24d642a38c3d58fce6e5747c96ac14a8c6` |
| `hey_arya-oww-maxneg3000-openwakeword.onnx` | openwakeword | context | 13/22, 2% | fail | `ba28a573a8edbf6b0708cd32645bca18f28be3e801f019c777d4ca764f5634e5` |
| `hey_arya-oww-maxneg750-openwakeword.onnx` | openwakeword | context | 17/22, 3% | fail | `bfae87f9f153598383bfe21a4efd26828ac8012446ba7cf45a5342c55d33e0a0` |
| `hey_arya-oww-positives150-openwakeword.onnx` | openwakeword | context | 17/22, 6% | fail | `e856a3044be542f93392c104981694b97a0a03e6279cef39896c399dde77c071` |
| `hey_arya-oww-repeat-openwakeword.onnx` | openwakeword | context | 15/22, 4% | fail | `ddb3399843303d7e08034625b2888e4b38c209c9ea91cc9c3a54aba494798dc7` |
| `hey_arya-oww-steps100k-openwakeword.onnx` | openwakeword | context | 16/22, 6% | fail | `ebd928d0d8062bf25ae77243f58b33a1808100b85b0bc82e8b1bbb440cf190b5` |
| `hey_arya-e1-libri-microwakeword.tflite` | microwakeword | e1 | 21/22, 5% | pass | `a5165126405b3fd10ce92224c6ce90193c9ad90debbdeba242712016e14384ab` |
| `hey_arya-e1-slide10-microwakeword.tflite` | microwakeword | e1 | 20/22, 6% | pass | `40ea00bd5182606b66c156ab394b29f74e3ba219b8174846dd6d8a190e18b1e8` |
| `hey_arya-e1-slide10-libri-microwakeword.tflite` | microwakeword | e1 | 21/22, 6% | pass | `e04fa3d54bee19fac1204cc5ee45b78cdba280949a476e8212aac3c715656e0a` |
| `hey_arya-e1-libri-r2-microwakeword.tflite` | microwakeword | e1-replicates | 20/22, 6% | pass | `42063e631bb961ec5495447b8bcbe829742b2726cf2615d5ab04b766d3982c01` |
| `hey_arya-e1-libri-r3-microwakeword.tflite` | microwakeword | e1-replicates | 21/22, 5% | pass | `b7a83d88451810cfbebb11483e4a627a5caa35dda66535da465081565d1f5adf` |
| `hey_arya-e1-libri20-microwakeword.tflite` | microwakeword | e1-replicates | 22/22, 10% | pass | `76bf9a3a767f997171251b51de2ff2bcac22b76fee5f715b02044545b3608c68` |
| `hey_arya-e1-libri5-microwakeword.tflite` | microwakeword | e1-replicates | 21/22, 6% | pass | `10b1914dfcdf2ae880fc1bcdc492e3d6808cba10437a2791426802d0096f9d5b` |

## Limits

- The training speech was generated before the owner's speech review. It includes "hey ar-ya" voices that collapse the name to "hey are", which likely causes some "they ARE"-type false accepts and the openWakeWord owner misses.
- The 22 owner positives include one take (saved-owner-bank clip 0) deleted from voice-recordings afterwards at the owner's request; 21 of the 22 come from test-split sessions, and owner recordings informed earlier threshold choices, so they are a regression set rather than an untouched test.
- No real device, microphone path or live false-wake rate was measured.
