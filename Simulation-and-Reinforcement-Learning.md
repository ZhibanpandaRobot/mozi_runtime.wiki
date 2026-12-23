# Simulation and Reinforcement Learning

[English guide](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/MOZI-DIY-Kit-Guide) · [简体中文](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/%E4%BB%BF%E7%9C%9F%E4%B8%8E%E5%BC%BA%E5%8C%96%E5%AD%A6%E4%B9%A0) · [Troubleshooting](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Troubleshooting) · [Documentation index](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Documentation-Index)

Use this page to develop your own policy. For a first walk, use the [built-in gait](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/08-First-Stand-and-Walk). Read the [Training safety guide](https://github.com/ZhibanpandaRobot/mozi_rl/blob/db66e771ed8fef0f0d43f0baf0d59b09a45539a8/docs/en/safety.md) before loading external weights or serialized data.

## Check the model on a development computer

From the `mozi_rl/` root, use a prepared `mozi_train` environment or Python 3.12 with NumPy, MuJoCo and pytest. These checks do not need a GPU:

```bash
python -m rl.scripts.doctor
python -m pytest -q rl/tasks/walk/tests/test_contract.py
```

Check that `model_id` is `moziv1.1-1128`, `dof` and `action_dof` are both `19`, `policy_dt` is `0.02` and the tests pass.

## Choose a task

- [Walking](https://github.com/ZhibanpandaRobot/mozi_rl/blob/db66e771ed8fef0f0d43f0baf0d59b09a45539a8/docs/en/tasks/walk.md): train a walking policy and replay velocity commands.
- [Getting up](https://github.com/ZhibanpandaRobot/mozi_rl/blob/db66e771ed8fef0f0d43f0baf0d59b09a45539a8/docs/en/tasks/standup.md): prepare inputs, train recovery and test the handoff to walking.
- [Running](https://github.com/ZhibanpandaRobot/mozi_rl/blob/db66e771ed8fef0f0d43f0baf0d59b09a45539a8/docs/en/tasks/run.md): check current scope and limitations.
- [Dance and motion imitation](https://github.com/ZhibanpandaRobot/mozi_rl/blob/db66e771ed8fef0f0d43f0baf0d59b09a45539a8/docs/en/tasks/dance.md): retarget reference motions and train a tracking policy.

## Example: train an imitation policy

Prepare the environment using the [Tool manual](https://github.com/ZhibanpandaRobot/mozi_rl/blob/db66e771ed8fef0f0d43f0baf0d59b09a45539a8/docs/en/tools.md). The quick start uses Ubuntu 22.04 or 24.04, Python 3.12, an NVIDIA CUDA GPU with at least 6 GB free VRAM and BAM pinned to `62bd8ce1`.

```bash
conda activate mozi_train
python -m rl.scripts.doctor --require-bam
python tools/motion_retarget.py tools/sample_motion/hiphop_dance.pkl --motion_name hiphop_demo
python tools/train_supermimic.py --motion_name hiphop_demo
```

Locate `policy.json` and `policy.onnx` from the same export in `rl/runs/hiphop_demo/<timestamp>/`. Continue to [validation and deployment](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Policy-Validation-and-Deployment).

**Sources:** [Reinforcement learning documentation](https://github.com/ZhibanpandaRobot/mozi_rl/blob/db66e771ed8fef0f0d43f0baf0d59b09a45539a8/docs/en/index.md) · [Tool manual](https://github.com/ZhibanpandaRobot/mozi_rl/blob/db66e771ed8fef0f0d43f0baf0d59b09a45539a8/docs/en/tools.md) · [Training safety guide](https://github.com/ZhibanpandaRobot/mozi_rl/blob/db66e771ed8fef0f0d43f0baf0d59b09a45539a8/docs/en/safety.md)
