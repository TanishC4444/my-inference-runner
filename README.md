# my-inference-runner

A GitHub Actions inference worker, not a separate end-user library. The client and maintained documentation are in [GH-INFERENCE](https://github.com/TanishC4444/GH-INFERENCE).

## Get the source

```sh
git clone --filter=blob:none https://github.com/TanishC4444/my-inference-runner.git
cd my-inference-runner
```

Use a supported Python version for the component. For virtual environments, Windows activation is `.venv\Scripts\activate`; macOS/Linux activation is `source .venv/bin/activate`.

## Use this worker

Install the client with `python -m pip install gh-inference` and follow its linked quick start. Keep this repository's Actions enabled. Store the GitHub token in the calling application's private environment; do not paste it into this worker's source. There is no website or local demo server here.

## How it runs

The client dispatches `.github/workflows/inference.yml`, which loads a configured GGUF model, runs `run_inference.py`, and exposes output artifacts to the caller. Worker inputs and model settings are defined by that workflow.

## Maintenance

Keep this worker until client configuration and recent callers confirm it is unused. Removing a worker can break applications that refer to its exact repository name. Configure the client to use this exact owner/repository when it is an intended worker.

Source and workflow configuration were inspected; that does not establish that this particular worker is configured for a current caller. Keep credentials in Actions secrets and avoid publishing prompts or outputs that contain private data.

[Detailed project notes](docs/project-guide.md)
