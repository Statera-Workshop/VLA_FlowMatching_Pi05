# VLA_FlowMatching_Pi05

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `control.action_policy` |
| Learning paradigm (method) | imitation (original training; inference only here) |
| weights_origin | public |
| evidence_level | not_applicable (inference only, not a TrainingRun) |
| S verdict | **pass** (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | public pretrained weights, inference only |
| Data | 8 recorded LIBERO demonstrations (200 frames), open loop |
| Verdict | **pass** - stable, below the mean-action error |
| Metric | normalised action error (lower is better) = **0.0639** (reference: chance / trivial baseline = 0.6674) |
| Compute | 0.062 GPU-h on one RTX 4090, seed 777 |


## Notes

pi0.5 (Physical Intelligence 2025), LIBERO fine-tune, LeRobot port; weights lerobot/pi05_libero_finetuned; 200 frames of 8 LIBERO episodes, open loop; error per dimension [0.07, 0.06, 0.05, 0.08, 0.1, 0.07, 0.02]; camera names match; peak VRAM 9.5 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/vla_replay.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/vla_replay.py --model pi05
python - <<'EOF'
import json; print(json.load(open("runs/vla4_pi05/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
