# Installation

Everything Meerkat uses, what each piece is for, and where to get it. Commands were run on Windows 11 with Git Bash;
winget package IDs and download URLs were checked on 2026-10-25. macOS and Linux commands come from each vendor's own
docs and were not run here. This page does not cover the AI assistant that hosts Meerkat: the toolkit is meant to work with
any of them.

- **Required**: the scripts and agents do not run without it.
- **Recommended**: unlocks a main feature (local AI, semantic analysis through the agents).
- **Optional**: only for a specific agent, test tier or experiment.

## Overview

| Component | Level | Needed for | Get it from |
|-----------|-------|------------|-------------|
| Python 3.12+ | Required | Every script, agent and test | python.org/downloads, `winget install Python.Python.3.12` |
| Git | Required | Branch-vs-main analysis, hooks, the whole workflow | git-scm.com, `winget install Git.Git` |
| Python packages | Required | Scripts, agents, tests, lint gates | `pip install -r ...` (below) |
| Ollama | Recommended | The local model behind every semantic checker | ollama.com/download, `winget install Ollama.Ollama` |
| A local model (`devstral-small-2`) | Recommended | CCA, SSA and BBA semantic passes | `ollama pull devstral-small-2` |
| Analyzer tools | Optional | Deterministic checks next to the model (see below) | Per tool, below |
| Node.js LTS | Optional | jscpd only | nodejs.org, `winget install OpenJS.NodeJS.LTS` |
| Go toolchain | Optional | gosec, OSV-Scanner and Gitleaks builds; Go test coverage | go.dev/dl, `winget install GoLang.Go` |
| .NET SDK 10 | Optional | coverlet (C# coverage) | dotnet.microsoft.com/download, `winget install Microsoft.DotNet.SDK.10` |
| A JDK 17+ | Optional | detekt (Kotlin) | adoptium.net, `winget install EclipseAdoptium.Temurin.21.JDK`, or the JDK bundled with Android Studio |
| Docker Desktop | Optional, unused | Nothing in Meerkat needs it | docker.com, `winget install Docker.DockerDesktop` |

## Core tools

```bash
winget install Python.Python.3.12
winget install Git.Git
python --version
git --version
```

## Python packages

```bash
cd <meerkat checkout>
python -m pip install -r scripts/requirements.txt
python -m pip install -r agents/black-box-analyzer/scripts/requirements.txt
python -m pip install -r skills/search-tech/scripts/requirements.txt
python -m pip install -r agents/clean-code-analyzer/tests/requirements.txt
```

| File | Adds | For |
|------|------|-----|
| `scripts/requirements.txt` | pyyaml, pytest, pytest-cov, pytest-mock, mypy, ruff | CLI scripts, tests, type checks |
| `agents/black-box-analyzer/scripts/requirements.txt` | tree-sitter, astroid, pyyaml, jsonschema, tqdm, rich | BBA parsing and reports |
| `skills/search-tech/scripts/requirements.txt` | requests, defusedxml | the search-tech skill |
| `agents/clean-code-analyzer/tests/requirements.txt` | pytest-repeat | CCA repeat tests |

The lint gates use the versions Condor pins, so a local run agrees with CI: flake8 7.4.1, black 26.10.0, isort 9.0.2,
pylint 4.1.2, mypy 2.4.0, bandit 1.9.4, pip-audit 2.10.1, vulture 2.16. The exact commands are in `contexts/commands.md`.
The test run was last checked with pytest 9.1.1 and ruff 0.17.2.

## Local AI (Ollama)

Meerkat never names a model in code. `configs/template_models_config.json` maps roles to models; the first run copies it
to `configs/local_models_config.json` (gitignored), which you may edit. The server address is `local.base_url`
(default `http://localhost:11434`), and availability is probed with `GET /api/tags`, not by calling the `ollama` CLI.

| Role | Default model | Used when |
|------|---------------|-----------|
| `analyzer` | `devstral-small-2` | Every semantic checker (about 14 GB; the only model you need) |
| `fast` | `qwen2.5-coder:7b` | `--fast` |
| `deep` | `qwen2.5-coder:14b` | `--role deep` |
| `reasoning` | `qwen2.5:32b` | `--role reasoning` |
| `guard` | `llama-guard3:8b` | safety checks |

```bash
winget install Ollama.Ollama
ollama pull devstral-small-2
curl http://localhost:11434/api/tags
```

Installed version checked on 2026-10-25: 0.40.11, the latest release that day. The full live run on that version
(`pytest -m live_ai`, 124 tests): 116 passed, 7 xfailed (known false positives, pinned on purpose) and 1 failed, the
`prompt_injection` clean-twin case, which is known to be flaky. If `winget` leaves an old version in place, see
Troubleshooting.

Hardware: on a 31.5 GB laptop with 4 GB of VRAM the analyzer model runs mostly on the CPU. The 76 live prompt cases took
about 41 minutes on an earlier Ollama; the full `live_ai` run of 124 tests took 2 h 7 min on 0.40.11 with 13 GB of RAM
free. Keep other heavy processes (SQL Server, Android Studio, an emulator) closed during it.
The agents work without Ollama: mechanical checks still run and the semantic pass is skipped.

## Analyzer tools (optional)

Added by the spike in #67 (results: `docs/analyzer-spike.md`). Meerkat does not call them yet; the adapters issue (#68)
will, and will find each one by configured path, then `PATH`. Install them only to try them or to prepare for #68.
Versions below are the latest releases on 2026-10-25 and the ones the spike tested. Pick a folder for the downloads and
keep it outside the repository:

```bash
TOOLS=~/meerkat-tools        # the spike used ~/spike-tools
mkdir -p $TOOLS/opengrep $TOOLS/trivy $TOOLS/detekt $TOOLS/jscpd
export PATH="$HOME/go/bin:$PATH"
```

| Tool | Agent | Version | Licence | Needed for | Install | Size |
|------|-------|---------|---------|------------|---------|------|
| Opengrep | SSA | 1.32.0 | LGPL-2.1 | Own rules over Python, Go, Kotlin | `curl -L -o $TOOLS/opengrep/opengrep.exe https://github.com/opengrep/opengrep/releases/download/v1.32.0/opengrep_windows_x86.exe` | 51 MB |
| Bandit | SSA | 1.9.4 | Apache-2.0 | Python security | `python -m pip install bandit==1.9.4` | small |
| gosec | SSA | 2.30.0 | Apache-2.0 | Go security | `go install github.com/securego/gosec/v2/cmd/gosec@latest` | 103 MB |
| detekt | SSA | 1.23.8 | Apache-2.0 | Kotlin | `curl -L -o $TOOLS/detekt/detekt-cli-all.jar https://github.com/detekt/detekt/releases/download/v1.23.8/detekt-cli-1.23.8-all.jar` | 66 MB |
| Trivy | SSA | 0.76.1 | Apache-2.0 | Kubernetes and Docker misconfiguration, secrets | `curl -L -o $TOOLS/trivy/trivy.zip https://github.com/aquasecurity/trivy/releases/download/v0.76.1/trivy_0.76.1_windows-64bit.zip`, then unzip | 171 MB + 1.6 GB database |
| Gitleaks | SSA | 8.30.1 | MIT | Secrets in files | `go install github.com/zricethezav/gitleaks/v8@v8.30.1` | 22 MB |
| OSV-Scanner | SSA | 2.7.0 | Apache-2.0 | Vulnerable dependencies | `go install github.com/google/osv-scanner/v2/cmd/osv-scanner@latest` | 83 MB |
| ast-grep | SSA, CCA | 0.51.0 | MIT | Fast syntax-aware matching | `python -m pip install ast-grep-cli` | small |
| jscpd | CCA | 5.4.2 | MIT | Duplicated code | `npm install jscpd` inside `$TOOLS/jscpd` | 43 MB |
| lizard | CCA | 1.24.3 | MIT | Cyclomatic complexity | `python -m pip install lizard` | under 1 MB |
| vulture | CCA | 2.16 | MIT | Unused Python code | `python -m pip install vulture==2.16` | small |
| coverage.py | BBA | 7.17.0 | Apache-2.0 | Python coverage | `python -m pip install coverage` | small |
| `go test -cover` | BBA | with Go | BSD-3-Clause | Go coverage | built into Go | none |
| coverlet | BBA | 10.1.0 | MIT | C# coverage | `<PackageReference Include="coverlet.collector" Version="10.1.0" />` in the test project | about 64 MB of NuGet packages |

Dropped by the spike: pip-audit (OSV-Scanner replaces it) and ruff (nothing beyond Bandit and vulture). Both are
harmless to keep installed; ruff is still in Meerkat's own dev requirements, and pip-audit is one of the CI lint gates.

Run commands for each tool, with the exit codes to expect, are in `docs/analyzer-spike.md` and `contexts/commands.md`.

## Docker

Optional and unused. No agent, script or test calls it. It was set aside for the spike for three reasons: Docker Desktop is
not open source (the Docker engine itself is), its WSL2 virtual machine takes RAM the local model needs, and most analyzer
tools are single binaries. It earns its place in one case: proving that a fresh Linux checkout passes the CI-safe tests
(the `python:3.12` container run recorded in #2). Install it only for that.

## Check the installation

```bash
cd <meerkat checkout>
python -m pytest -q -m "not live_ai"     # about 3 minutes, needs no model and no analyzer tool
python -m pytest -q -m live_ai           # needs Ollama and the model; 2 h 7 min on the reference laptop
```

If the second command ends in `N skipped`, the model server was unreachable: that is not a pass.

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| `go install` ends with `dial tcp ...: i/o timeout` | `GOPROXY` lists an internal proxy first and Go falls back only on 404/410, not on a timeout | `GOPROXY=https://proxy.golang.org,direct go install ...` for that command only |
| `go install` downloads Go 1.26 or 1.27 | gosec and OSV-Scanner require a newer Go and Go fetches the toolchain itself | Expected; the toolchains take about 1.1 GB under `~/go/pkg/mod/golang.org` |
| Gitleaks: `version constraints conflict ... declares its path as` | The repository moved but its `go.mod` keeps the old path | Install `github.com/zricethezav/gitleaks/v8@v8.30.1` |
| `gosec`, `osv-scanner` or `gitleaks`: command not found | `~/go/bin` is not on the Git Bash `PATH` | `export PATH="$HOME/go/bin:$PATH"` |
| `winget install` or `winget upgrade Ollama.Ollama` downloads the installer and prints `Successfully installed`, but `ollama --version` is unchanged and the files keep their old dates | The winget run does not replace the installed files; the cause was not found. Seen twice on Windows 11 (0.17.1 to 0.40.11), with the app stopped and with `--force` | Uninstall Ollama, download `OllamaSetup.exe` from ollama.com/download, run it by hand, then check `ollama --version`. This fixed it |
| Running `OllamaSetup.exe` over an existing install shows an error with Skip, Try again and Cancel | Reported on Windows 11 while upgrading from 0.17.1. Probably a file the installer cannot overwrite (a locked or in-use file); not verified | Cancel, uninstall Ollama from Windows Settings, run `OllamaSetup.exe` again. Quitting Ollama from the tray first may be enough: not tried |
| Trivy takes minutes and the disk fills | First run downloads a 1.6 GB vulnerability database to `%LOCALAPPDATA%\trivy` | Expected once; delete the folder to reclaim it |
| Opengrep: `unknown option --metrics` | Not in this build | Use `--disable-version-check` instead |
| Opengrep finds nothing in a new folder | It scans only git-tracked files by default | `git add` the files, or pass the flag for untracked files |
| Opengrep rule ids look like `claude.sessions.tmp...<id>` | The rules file's path is prefixed to the id | Strip everything up to the last dot |
| coverage.py: `No data to report` | No source directory given | `coverage run --source=<dir> ...` |
| `go test`: `undefined: Order` | The Go fixture is not a compiling package | Test a copy with a `go.mod` and a stub |
| coverlet report is valid but has 0 lines | The test assembly is excluded by default | `--settings` file with `IncludeTestAssembly` set to `true` |
| `dotnet test` restore takes 1.5 to 2 minutes | Three NuGet sources are enabled, one private | Wait, or disable the private source for this project |
| jscpd or lizard report nothing | Their default thresholds are above the fixture | jscpd `--min-lines 3 --min-tokens 20`; lizard `-C 4` |
| `osv-scanner` exits 128 | Nothing it can scan (no manifest or lockfile) | Point it at a lockfile with `-L` |
| detekt exits 2, Bandit and ruff exit 1 | They signal "findings found", not a crash | Treat these codes as results |
| `RequestsDependencyWarning: urllib3 ... doesn't match` | Mismatched `requests` dependencies | Harmless; `python -m pip install -U requests` removes it |
| `pip install` is very slow | Slow resolver or index | Run it in the background and wait; one install passed 2 minutes |
| A command's JSON output is replaced by a summary | A shell output filter rewrote the command | Call the tool from a script (`subprocess`) or bypass the filter |
| Backslashes in tool output paths | Windows | Normalise to `/` before comparing with golden files |
| `pytest -k security` runs far more than expected | `-k` also matches directory names | Select by test id |

## Uninstall the analyzer tools

```bash
rm -rf $TOOLS                                          # Opengrep, Trivy, detekt, jscpd
rm -rf "$LOCALAPPDATA/trivy"                           # Trivy database, 1.6 GB
rm ~/go/bin/{gosec,osv-scanner,gitleaks}.exe
rm -rf ~/go/pkg/mod/golang.org/toolchain*              # downloaded Go toolchains, about 1.1 GB
python -m pip uninstall lizard vulture coverage ast-grep-cli bandit
```

The NuGet packages in `~/.nuget/packages` are shared with other projects: leave them.
