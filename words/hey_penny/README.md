# Hey Penny

The openWakeWord entry uses the December 2026 mixed-voice ONNX head and the shared openWakeWord frontend. At threshold 0.5 with three consecutive 80 ms frames, it detected 12/12 wakes and fired on 0/12 negatives in one owner's microphone session. The previous head scored 9/12 and 1/12 on the same recordings. The packaged model was tested by host replay. Target-device validation is pending. [Evaluation, source attribution and checksums](https://github.com/Keryxion/wakeword-training/releases/tag/hey-penny-mixed-2026-12-03)

The microWakeWord entry uses the November 2026 release at cutoff 232 with a five-frame window. It detected 12/12 wakes and fired on 5/12 negatives in the December owner session. [Published microWakeWord assets](https://github.com/Keryxion/wakewords/releases/tag/models-2026-11-17.1)

Training datasets include noncommercial/share-alike terms. Retain the original attributions and review the dataset license notes before redistribution.
