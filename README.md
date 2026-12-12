# VBVR-Natural Omni

Photoreal re-filming of a video-reasoning benchmark. **VBVR-Natural** re-stages each of the 500
VBVR-Bench items as a Blender scene (billiard balls instead of a bouncing dot, a hedge maze instead
of a grid) with the answer rebuilt from the item's stored task state. Those clips are the
visual-shift split of *Video Reasoning Generalizes to Perception, Embodiment, and Real-World
Simulation* ([project page](https://xvreason.github.io/video-reasoning-generalization/),
[data](https://huggingface.co/datasets/xvreason/VisualShift),
[Blender renderer](https://github.com/XVReason/video-reasoning-generalization/tree/main/code/visual_shift/blender)).

They are structurally right but plainly CG. **Natural Omni** turns them into footage that looks
filmed with a real camera, using Google's `gemini-omni-1.1-flash` video model, while keeping what
the task depends on: the same objects in role and number, the same motion and events, and the same
outcome.

## How it works

- **The Blender clip is the design and motion reference.** Omni re-films it as 16:9, 720p, 24 fps
  footage and may replace primitive-looking objects with real ones; the task must survive.
- **Deterministic source preparation** (`prepare.py`): pad the square render to 16:9 with an
  outpainted static side band, retime to 24 fps with an exact time map, and add holds to short
  clips. Outputs are sampled back to the native frame count and frame rate for scoring.
- **Render-referenced gates** (`gates.py`): output and source share camera and clock, so each output
  frame is compared with its render frame for framing, continuity, object count, motion and
  ending. Gates are calibrated on a control battery before they may reject anything.
- **Best-of-N with an escalation ladder** (`run.py`, `campaign.py`): draw 2, then up to 4; a
  failing item climbs a ladder (resample, correction turn, failure-specific prompt clause,
  photographic reference, re-staged guide) instead of falling back to the Blender clip.
- **Composed keyframes and per-step clips** (`composed.py`, `stepwise.py`): for multi-step tasks,
  each step boundary is pinned with a composed photograph and Omni makes one short clip per step;
  the clips are joined back to the item's original length.
- **Review tooling** (`review.py`, `scripts/omni_photoreal/`): VLM-assisted review requests and
  static review pages for the human pass.

Status: research in progress. In the 100-item pilot, 85 items passed manual review after the
latest repair round (October 2026). Design notes and measurements are in [`docs/`](docs/).

## Layout

| Path | Contents |
|---|---|
| `src/think_gen/omni_photoreal/` | The pipeline: sources, preparation, Gemini client, prompts, design plates, gates, runs, composed keyframes, step-wise joins, review |
| `src/think_gen/natural_evalkit/` | Two helpers from the Natural EvalKit (video I/O, change detection) |
| `scripts/omni_photoreal/` | Review-page builders and a key/project isolation check |
| `tests/` | Unit tests for preparation, gates, prompts and the physics pilot |
| `docs/` | The plan, review rubric and per-round method notes |

The `think_gen` package path is kept from the parent research repository so module paths match
the recorded runs.

## Setup

```bash
pip install -e ".[dev]"
pytest
```

Gemini keys are read at run time from `~/.config/vbvr/google-keys.json`
(`{"keys": [{"name": "k1", "api_key": "..."}]}`) and travel only in the `x-goog-api-key` header.
Never put keys in the repository.

Inputs are expected under `outputs/`: the published Blender clips
(`outputs/natural-eval/hf-44dc965/`, from `xvreason/VisualShift`) and the abstract VBVR-Bench
twins (`outputs/bench500/vbvr-bench/`). A smoke run on one item:

```bash
python -m think_gen.omni_photoreal.run --run smoke --items O-24/00000 --draws 1
```

## Author

Kuntal Kokate, UC San Diego.
