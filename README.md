# my-inference-runner

A GitHub Actions inference worker, not a separate end-user library. The client and maintained documentation are in [GH-INFERENCE](https://github.com/TanishC4444/GH-INFERENCE).

## How it runs

The client dispatches `.github/workflows/inference.yml`, which loads a configured GGUF model, runs `run_inference.py`, and exposes output artifacts to the caller. Worker inputs and model settings are defined by that workflow.

## Maintenance

Keep this worker until client configuration and recent callers confirm it is unused. Removing a worker can break applications that refer to its exact repository name. No worker was deleted or newly dispatched during cleanup.

Source and workflow configuration were inspected. A new live inference run was not performed in this repository. Keep credentials in Actions secrets and avoid publishing prompts or outputs that contain private data.

[Detailed project notes](docs/project-guide.md)
