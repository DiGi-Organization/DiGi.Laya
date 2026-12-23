# Scripts of DiGi.Laya — Index

Scripts that concern only the Laya runtime package and its models. The scripts that serve every repository, and the conventions for both, are in
`DiGi.Maintenance/Scripts` (paths are relative to the workspace root; `Maintenance - Scripts.md` in
`DiGi.Maintenance/documentation/AI Guidelines`). Run them from this folder unless a section says otherwise.

| Script | Run when |
|--------|----------|
| [DeployLaya.ps1](DeployLaya.ps1) | Deploying released checkpoints and the runtime package to a software directory, or removing a deployed model. `DiGi.Maintenance/Scripts/Deploy.ps1` calls it when `INCLUDE_LAYA_MODELS` is set. |
| [InstallPythonEnvironment.ps1](InstallPythonEnvironment.ps1) | Creating or updating the Python environment **on a host** that runs Laya, from the deployed `DiGi.Laya` folder - never as part of a deploy. |

Keys and machine settings stay in `DiGi.Maintenance/user files`: never put one here or in this file, both are public.

## Deploy Laya models
Deploys the Laya runtime package (`requirements.txt`, `InstallPythonEnvironment.ps1`) and released checkpoints to `<SoftwareDirectory>\DiGi.Laya\`. `Deploy.ps1` calls it when `INCLUDE_LAYA_MODELS` is set; consumer deploy scripts (bodyplan) call it directly. Each checkpoint is copied from an allowlist of the checkpoint layout (everything else is printed on the `Not deployed:` line), its `<name>.calibration.json` is copied beside it, and `models\<name>.manifest.json` is written beside the folder - never inside it, because DiGi.Laya identifies a checkpoint by the SHA-256 of its whole folder. An unchanged model is skipped; a deployed model is removed only by `-Remove`. Exits with code 1 when a model failed. See `Coding - Laya.md`.
```powershell
# Deploy every model in the released checkpoints directory
PowerShell -ExecutionPolicy Bypass -File ".\DeployLaya.ps1" -SoftwareDirectory "<SoftwareDirectory>" -ModelsDirectory "<LayaModelsDirectory>"

# Deploy one model and remove another from the software directory
PowerShell -ExecutionPolicy Bypass -File ".\DeployLaya.ps1" -SoftwareDirectory "<SoftwareDirectory>" -ModelsDirectory "<LayaModelsDirectory>" -ModelNames "recipe_classification" -Remove "recipe_classification_old"
```

## Install the Laya Python environment (on a host)
Run on each host that runs Laya - never by `Deploy.ps1`. Creates the virtual environment, installs torch from the PyTorch CPU or CUDA (`cu128` by default) wheel index, then `requirements.txt`, and writes `environment.json`. A re-run with the same requirements and torch variant is a no-op. Put the environment **outside** the synced software directory: it is several GB and specific to the host.

Host procedure:
1. Install CPython 3.10 or newer, readable and executable by the account of the service that runs the consumer (`DiGi.WebAPI.WindowsService` on the database server).
2. Run the script below from the deployed `DiGi.Laya` folder.
3. Set the consumer's conf: `PythonPath` = the printed venv `python.exe`, `ModelPath` = `<SoftwareDirectory>\DiGi.Laya\models\<name>`, `CalibrationPath` = `<SoftwareDirectory>\DiGi.Laya\models\<name>.calibration.json`.
4. Run the consumer's preflight (`Query.LayaEnvironmentResult`, e.g. bodyplan's `--check`).
```powershell
PowerShell -ExecutionPolicy Bypass -File ".\InstallPythonEnvironment.ps1" -PythonPath "<python.exe>" -RequirementsPath ".\requirements.txt" -Destination "<VenvDirectoryOutsideSoftwareDirectory>" -Torch cpu
```
