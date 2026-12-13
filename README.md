# INGenious 2.3 + GitHub Copilot — API starter kit

**Version 1.0 | API only | No MCP / no INGenie / no external services**

Use VS Code Copilot to design and edit native INGenious tests and datasets. The supplied sample uses an entirely fictional payment arrangement API and does not connect to a bank. The package does not include INGenious binaries or a Copilot license. It is a runnable proof of concept for the external tooling, not a certified INGenious plugin.

## 1. Start here (Windows)

Requirements: Python 3.10+ (standard library only), VS Code with GitHub Copilot custom-agent access, your existing INGenious 2.3 IDE. No Python packages to install. Extract the ZIP, open **the extracted root folder** in VS Code (the one containing `.github` and `tools`). Keep hidden files when copying. In PowerShell from that folder:

```powershell
python tools/validate_ingenious.py --strict
python tools/selftest.py
```

Expected baseline: four flows, eleven datasets, zero errors/warnings; five Python regression tests pass. If your Windows command is `py`, substitute `py -3` for `python`. The Python smoke runner reads the actual sample CSVs, substitutes the datasets and sends HTTP requests to a temporary localhost mock. It does NOT run the INGenious Java engine.

## 2. Try Copilot

Open Copilot Chat, choose **INGenious 2.3 API Test Engineer** in the agent selector. If missing, reload VS Code and check Copilot custom-agent availability and organization policy. The agent intentionally omits an explicit tool allow-list to use the available VS Code tools; review any terminal/tool approvals. It must not be granted access to confidential repositories or external endpoints without organizational approval.

Use this first prompt:

> Read docs/business-rules/arrangement.md and docs/api-specifications/openapi.json. Inspect Projects/CopilotApiDemo. Identify uncovered BR-03 cases and generate a new standalone native INGenious 2.3 API test for a non-number JSON array balance, with its dataset. Preserve all existing tests and data. Validate the project, run the demo smoke runner, and summarize the changes.

Then use this second prompt:

> Add a new deterministic iteration for balance 49.98 to TC002_MinimumBalance. Use the existing business rule and expected HTTP code; do not alter any existing rows. Run the validator and demo smoke runner.

Commands after changes:

```powershell
python tools/validate_ingenious.py --strict
python tools/smoke.py
```

`selftest.py` checks the **unchanged baseline fixture count**; use `smoke.py` for expanded tests. The smoke runner supports only the demonstrated REST actions and simple JSONPath; unsupported actions fail explicitly. The static validator is intentionally narrower than the full engine; warnings require review. The strict flag turns warnings into a failing exit code. The optional `.github/prompts` files provide repeatable tasks (availability depends on your VS Code version).

## 3. Run with the real INGenious 2.3 IDE

Start the mock API in a separate terminal and leave it running:

```powershell
python tools/mock_api.py
```

It listens only at `http://127.0.0.1:8765` on the same machine. If INGenious runs on a different machine or VM, localhost will not reach the mock; use a local IDE or run the mock on the IDE machine. Port 8765 must be free. Stop with Ctrl+C.

**Option A — sample project scaffold:** close the IDE, copy `Projects/CopilotApiDemo` into the Projects directory of your existing v2.3 installation (do not overwrite existing projects). Start INGenious, select/open CopilotApiDemo. The included `.project`, default API properties and environment are based on v2.3 examples, but the minimal scaffold has not been opened in the actual IDE. The IDE may require extra files normally created on project creation; if so use option B.

**Option B — safest path:** create a fresh dedicated project in the INGenious IDE named e.g. `CopilotApiDemoLocal`, create a Dev environment, save, close the IDE. From the extracted kit root:

```powershell
python tools/install_demo.py --target 'C:\INGenious\Projects\CopilotApiDemoLocal'
python tools/install_demo.py --target 'C:\INGenious\Projects\CopilotApiDemoLocal' --apply
```

Adjust the path to your actual installation. It will refuse conflicts and leave existing `.project`, registry and settings unchanged. Reopen the project. If files are not visible or metadata is required, create/register the ArrangementAPI scenario and four named test cases through the IDE, close it and copy the matching CSV files into those new placeholder files (only in this disposable project). Use IDE Test Data import or create the Arrangement sheet in Dev if it is not discovered. Do not copy the demo metadata into an existing project. Keep the approved default API configuration; for this loopback HTTP mock disable proxy in the dedicated test project if needed. No auth or TLS configuration required.

In the IDE choose Dev environment, add the four flows to a TestLab/test set through the IDE, select all appropriate iterations and run. Alternatively start with a single flow/iteration in the test-design pane. Verify actual HTTP and JSON assertion statuses, including DEBUG entries (they can indicate assertion evaluation failed). Expected results:

| Test | Datasets | Expected |
|---|---:|---|
| TC001_Health | 1 | 200 UP |
| TC002_MinimumBalance | 5 | 422 REJECTED below 50; 201 ACCEPTED at/above 50 |
| TC003_MissingBalance | 1 | 400 INVALID_BALANCE |
| TC004_InvalidBalanceType | 4 | 400 INVALID_BALANCE for null/string/boolean/empty string |

## 4. Use it with your own test repository

Copy `.github/agents`, `.github/prompts`, `docs/ingenious-v23`, `docs/test-design.md` and `tools/validate_ingenious.py` into your approved workspace. Merge rather than replace any existing `.github/copilot-instructions.md`. Supply actual known-good native test cases, reusable components, API specs, approved business requirements and sanitized example data. Do not copy demo OpenAPI rules or mock data into a real project unless explicitly desired. The validator expects its action catalog at `docs/ingenious-v23/action-catalog.json` relative to the repository root. Invoke explicitly:

```powershell
python tools/validate_ingenious.py --project 'Projects/MyProject' --env Dev
```

The validator is read-only and covers single-level scenario folders, normal environment sheets, basic API action constraints, references, JSON substitution, and status/connection sequencing. It is not a full framework parser: runtime variables, global sheets, reusable components, special payload modes, sub-iteration fallback behavior, custom actions and complex data flows require extensions/manual review. It does not validate project metadata or XML registry integrity. Do not automatically rewrite existing tests based solely on warnings. Extend the catalog and validator from the exact deployed v2.3 source/local examples. No automatic CLI execution, Git commits or real service provisioning is configured.

## 5. Acceptance checklist

- [ ] Agent is visible and can read the selected workspace.
- [ ] Agent generates native CSV tests/datasheets, not standalone Java or Python tests.
- [ ] Static validation passes for the demo.
- [ ] Smoke runner passes for generated demo datasets.
- [ ] New scenarios and data are visible in INGenious 2.3 after reopening.
- [ ] Actual IDE run passes the status and business assertions; no relevant DEBUG/skipped assertions.
- [ ] Deliberately change one expected value in the disposable demo and verify IDE failure; restore it afterwards.
- [ ] Review git diff and ensure no sensitive data or unrelated files changed.

## Verification status

The included Python validator, mock API and regression suite were executed during package creation. The native sample syntax was checked against public v2.3 source and tutorial files. GitHub Copilot itself, the INGenious IDE and the installer against a real project were not available in the creation environment; their integration requires your local acceptance test. The action catalog is a conservative subset, not a complete framework catalog. Reusable-component generation is supported by agent guidance, but no runnable reusable-component example is shipped. See `docs/ingenious-v23/reference.md` for sources.
