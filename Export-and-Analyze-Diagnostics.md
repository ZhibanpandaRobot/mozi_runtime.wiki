# Export and Analyze Diagnostics

[English guide](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/MOZI-DIY-Kit-Guide) · [简体中文](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/%E5%AF%BC%E5%87%BA%E4%B8%8E%E5%88%86%E6%9E%90%E8%AF%8A%E6%96%AD%E6%95%B0%E6%8D%AE) · [Troubleshooting](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Troubleshooting) · [Documentation index](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Documentation-Index)

## After an unexpected disarm

Support the body and open **Diagnostics**. The `fault_details` field in `/api/status` records the cause at disarm. `/api/diagnostics` provides recent events and MCU diagnostics. Use the workbench only on a trusted, isolated network.

## Export the state and analyze the fault

Export `mozi-diagnostics.json` from Diagnostics. From the `mozi_runtime/` root on your development computer, run the following command with the actual path to the export:

```bash
PYTHONPATH=python python -m mozi.capture_analysis.fault_report mozi-diagnostics.json --lang en
```

The report lists causes and checks, such as which servos went offline together and which wiring segment may be involved. Add `--json` for structured output.

## When to record a capture

A link capture is a `JSONL` recording, not the diagnostic state export. First-frame analysis needs a 63-dimensional walking policy capture and its matching model. Latency analysis uses a `latency` profile capture. See [Runtime architecture](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/architecture.md) for commands.

Keep login credentials and private network addresses out of public issues. Return to [troubleshooting](https://github.com/ZhibanpandaRobot/mozi_runtime/wiki/Troubleshooting).

**Sources:** [Runtime architecture](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/architecture.md) · [Hardware deployment](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/en/deployment.md) · [Runtime safety policy (Chinese)](https://github.com/ZhibanpandaRobot/mozi_runtime/blob/fa2c08a1933513c6a974bde4ceff549a25a788ea/docs/zh/%E5%AE%89%E5%85%A8%E7%AD%96%E7%95%A5.md)
