# Runtime Development

[English guide](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/MOZI-DIY-Kit-Guide) · [简体中文](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/%E8%BF%90%E8%A1%8C%E6%97%B6%E5%BC%80%E5%8F%91) · [Troubleshooting](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Troubleshooting) · [Documentation index](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Documentation-Index)

## Follow the data flow

The web process forwards requests to the control process through local RPC. The control process validates parameters and safety conditions, then rechecks mode and feedback after inference before submitting joint targets.

| Function | Path in the runtime repository |
| --- | --- |
| Web process and local RPC | `python/webui.py`, `python/mozi/rpc.py` |
| Control process and 50 Hz loop | `python/main.py`, `python/mozi/runtime.py` |
| Policy loading and inference | `python/mozi/policy/`; check joints, observations and timing against [Policy format](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/policy-format.md) |
| Host and MCU communication | `python/mozi/wire.py`, `sketch/` |

## Install from source and verify

Disconnect servo power. Import the project into Arduino App Lab with `app.yaml`, `assets/`, `python/` and `sketch/` intact. Follow the first-install steps in [Hardware deployment](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/deployment.md) to check dependencies, prepare communication library patches, rebuild and upload firmware.

With dependencies installed, run these checks from the `mozi_runtime/` root. Native protocol checks require a C++17 compiler.

```bash
conda activate mozi_train
python -m pytest -q
node --check assets/app.js
```

See [diagnostics](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Export-and-Analyze-Diagnostics) for data analysis or [policy validation and deployment](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Policy-Validation-and-Deployment) for custom policies.

**Sources:** [Runtime architecture](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/architecture.md) · [Hardware deployment](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/deployment.md) · [Policy format](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/policy-format.md) · [Versioning](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/versioning.md)
