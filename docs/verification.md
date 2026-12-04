# Verification

Checked on 2026-12-04 on macOS arm64 with Python 3.12.13 and Node 24.14.0.

## Source versions

- ZCode release/source tag `v4.0.0`, commit `a4b44451`. The standalone agent CLI
  reports `0.18.0`, independently of the product source version.
- Published Omnigent `0.24.0`.
- Omnigent `0.25.0.dev0` from upstream main, commit `adf02a33b`.

## Results

- Omnigent 0.24.0: 63 checks passed, including 14 real-CLI cases.
- Omnigent 0.25.0.dev0 main: the same 63 checks passed, including persistent and ephemeral CLI runs.
- ZCode v4's stream-json and headless-workflow contract suites: 76 checks passed.
- Ruff lint and formatting checks passed. Wheel and source archive builds passed.

The HTTP app tests report a Starlette TestClient deprecation warning. Verification
here is local on macOS, not a fresh Linux or Python 3.13 run. The current plugin
repository has no CI workflow.

The main-branch environment uses the main checkout and its client/UI SDKs with
current resolved dependencies. Its frozen development dependency sync hit a PyPI
download timeout, so this is not a verification of upstream's frozen lockfile.

## What the tests exercise

The real-CLI suite uses an isolated vendor home and a local OpenAI-compatible
streaming provider. It launches the built ZCode executable through this plugin.
The model replies are deterministic; file reads and writes execute ZCode's real
tools. No Z.ai account is used, and no credential-store contents are read.

Coverage includes text, reasoning, usage, vendor session resume, successful and
failed tools, file and image attachment delivery, cache cleanup, cancellation,
timeout, workflow mode selection, two turns through the harness HTTP app, and both
the ephemeral `omnigent run --no-session` and persistent server/host CLI paths.
Persistent checks use an isolated database and explicitly forward custom ZCode
configuration variables through Omnigent's host filter. Harness sockets and
terminal temporary files also use private directories so startup maintenance
does not scan shared runtime state. A fake-CLI regression verifies multiple streamed
background turns retain the final result and resumable session ID.

The workflow checks verify mode acceptance and tool exposure. They do not execute
a multi-agent workflow to completion. Z.ai OAuth, subscription quotas, billed
requests, model quality, and the browser UI require a vendor-account smoke test.

## Limitation audit

| Previous limitation | ZCode v4.0.0 evidence | Plugin result |
| --- | --- | --- |
| No model override | The strict CLI argument parser has no model option. | Still rejected; model belongs to vendor configuration. |
| No approval channel | Headless broker denies interactive approvals except its explicit CreateWorkflow allowance. | Still yolo-only; no Omnigent approval cards. |
| No dynamic workflows | CLI accepts `--workflow-mode disabled`, `onDemand`, and `alwaysOn`. | Added optional workflow mode forwarding. |
| No MCP | ZCode has MCP configuration and `/mcp` commands. | ZCode-managed MCP is available; no Omnigent MCP bridge. |
| No resume after restart | CLI resumes persisted vendor sessions with `--resume`. | Plugin mapping remains process-local. |
| No compaction | ZCode has `/compact` and persisted compaction metadata. | No dedicated Omnigent compaction event forwarding. |
| No cost reporting | Stream summary reports usage, while context cost is null in the mapper. | Token usage only; no dollar cost. |

V4 print mode waits for background Agent/Bash/workflow tasks before its result
line. The plugin retains that behavior and its existing cancellation and timeout.
No new version-specific flag is needed. The executor marks a missing model as
non-retryable and includes a hint to configure a default in ZCode. Omnigent's
adapter surfaces the hint, but does not preserve the executor's retryable flag.

Some ZCode slash commands bypass stream-json result framing. The plugin now
reports those missing result summaries as protocol errors rather than an empty
successful turn. A partial stream without a closing summary also fails explicitly.

ZCode's app-server still uses its private protocol. Its
[CLI command routing](https://github.com/zai-org/zcode/blob/v4.0.0/apps/zcode-cli/packages/cli/src/run.ts)
does not expose an ACP command, so this plugin continues to use the headless
stream-json CLI instead of changing transports.

Authoritative source files at the tested tag:

- [CLI arguments](https://github.com/zai-org/zcode/blob/v4.0.0/apps/zcode-cli/packages/cli/src/arguments.ts)
- [Print-mode execution](https://github.com/zai-org/zcode/blob/v4.0.0/apps/zcode-cli/packages/cli/src/prompt-command.ts)
- [Headless permission broker and workflow events](https://github.com/zai-org/zcode/blob/v4.0.0/apps/zcode-cli/packages/cli/src/headless-workflow.ts)
- [Workflow modes](https://github.com/zai-org/zcode/blob/v4.0.0/apps/zcode-cli/packages/cli/src/workflow-mode.ts)
- [Event mapper](https://github.com/zai-org/zcode/blob/v4.0.0/apps/zcode-cli/packages/bootstrap/src/zcode-protocol/session-mapper.ts)

## Repeat the checks

Build the ZCode tag using the README instructions. From the plugin checkout:

```bash
ZCODE_TEST_CLI=/absolute/path/to/zcode/apps/zcode-cli/packages/cli/dist/zcode.cjs \
ZCODE_TEST_SOURCE=/absolute/path/to/zcode \
uv run pytest
```

The real-CLI cases skip when `ZCODE_TEST_CLI` is absent. The normal suite always
checks the executor and registered harness using a fake executable.
