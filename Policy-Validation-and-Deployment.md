# Policy Validation and Deployment

[English guide](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/MOZI-DIY-Kit-Guide) · [简体中文](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/%E7%AD%96%E7%95%A5%E9%AA%8C%E8%AF%81%E4%B8%8E%E9%83%A8%E7%BD%B2) · [Troubleshooting](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Troubleshooting) · [Documentation index](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Documentation-Index)

## Validate in the training repository

Use only trusted policies. Set `POLICY_JSON` to the absolute path of the [training export](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Simulation-and-Reinforcement-Learning) `policy.json`. Run this motion policy example from the `mozi_rl/` root:

```bash
python tools/sim2sim.py --policy "$POLICY_JSON"
python tools/sim2sim.py --policy "$POLICY_JSON" --stress
```

Strict deployment requires motion policies to pass all current stress scenarios. Velocity policies instead require a complete fall-free replay tied to the weights. Follow the velocity policy instructions in the [Tool manual](https://github.com/ZhibanpandaRobot/mozi_rl/blob/db66e771ed8fef0f0d43f0baf0d59b09a45539a8/docs/en/tools.md).

## Test packaging in the runtime repository

Prepare deployment dependencies and switch to the `mozi_runtime/` root. Motion validation expects the training validator in a sibling `mozi_rl/` by default. This command neither connects to the board nor modifies local models:

```bash
conda activate mozi_train
python tools/deploy_policy.py "$POLICY_JSON" --strict --dry-run
```

## Deploy and check registration

After validation, set `MOZI_BOARD_HOST` to the hostname or address of the board running the runtime. Check the application path in [Hardware deployment](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/deployment.md). **Deployment replaces policies with the same name locally and on the board.**

```bash
python tools/deploy_policy.py "$POLICY_JSON" --strict --host "$MOZI_BOARD_HOST"
```

The default flow attempts a hot reload and reads `/api/status` to confirm registration. Registration does not start motion. After [preflight and calibration](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/06-First-Power-On-and-Preflight), the operator selects [walking](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/08-First-Stand-and-Walk) or [motion playback](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Motion-Playback-and-Stopping).

**Sources:** [Tool manual](https://github.com/ZhibanpandaRobot/mozi_rl/blob/db66e771ed8fef0f0d43f0baf0d59b09a45539a8/docs/en/tools.md) · [Hardware deployment](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/deployment.md) · [Policy format](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/policy-format.md) · [Runtime safety policy (Chinese)](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/zh/%E5%AE%89%E5%85%A8%E7%AD%96%E7%95%A5.md)
