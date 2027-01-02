<div align="center">

<h1>PromptSentinel</h1>

**Scan untrusted GitHub text before an AI agent reads it.**

Catch hidden prompt injection in issues, pull requests and comments.

[Website](https://uniqueoss.com) · [Releases](https://github.com/uniqueopensource/PromptSentinel/releases) · [Issues](https://github.com/uniqueopensource/PromptSentinel/issues)

[![Tests](https://github.com/uniqueopensource/PromptSentinel/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/uniqueopensource/PromptSentinel/actions/workflows/test.yml)
[![GitHub stars](https://img.shields.io/github/stars/uniqueopensource/PromptSentinel?logo=github&label=stars&color=F5B301)](https://github.com/uniqueopensource/PromptSentinel/stargazers)
[![License](https://img.shields.io/badge/license-MIT-2EA44F)](LICENSE)

</div>

Run one of these in your repository. It saves the workflow, ready for you to edit.

**Windows (PowerShell)**

```powershell
New-Item -ItemType Directory -Force .github/workflows | Out-Null; irm https://raw.githubusercontent.com/uniqueopensource/PromptSentinel/main/docs/workflow.yml -OutFile .github/workflows/promptsentinel.yml
```

**macOS and Linux (Terminal)**

```sh
curl -fsSL --create-dirs -o .github/workflows/promptsentinel.yml https://raw.githubusercontent.com/uniqueopensource/PromptSentinel/main/docs/workflow.yml
```

Scan issue, pull request, and comment text before passing it to an AI agent. The action removes HTML comments, invisible Unicode controls, and encoded strings only when decoded text matches known prompt instruction patterns. If it detects active embedded HTML, it replaces that input with a redaction marker. It writes filtered text and JSON findings to step outputs. Choose warn, label, or fail behavior.

A second check scans workflow YAML for event text inserted into prompt-like commands in jobs that also use secrets and write permissions.

## Example

    name: Triage issue
    on:
      issues:
        types: [opened, edited]
    permissions:
      contents: read
      issues: read
    jobs:
      triage:
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v4
          - id: sentinel
            uses: uniqueopensource/PromptSentinel@main
            with:
              policy: fail
          - name: Pass sanitized issue text to the agent
            if: steps.sentinel.outputs.has-findings == 'false'
            env:
              ISSUE_TEXT: ${{ steps.sentinel.outputs.cleaned-text }}
            run: your-agent --input-env ISSUE_TEXT

The action reads issue and pull request titles and bodies plus comment bodies when present. For other events, pass text using the text input.

## Policies

- warn reports findings and continues. This is the default.
- fail returns a failing status if any finding is detected.
- label applies a label to the issue or pull request. Set label to an existing label and grant Issues: write to the workflow token.

Outputs are available as steps.<id>.outputs.cleaned-text, findings, and has-findings. The original event payload is not modified.

## Limits

Detection is heuristic and cannot establish that arbitrary text is safe. The workflow audit is heuristic, too. Review findings manually. It does not fully parse YAML aliases, reusable workflows, shell indirection, or custom agent wrappers. Feed sanitized output to agents as untrusted input.

## Tests

Run node --test.

## License

MIT

<!-- CONTRIBUTORS:START -->
<h2>Contributors <a href="https://github.com/uniqueopensource/PromptSentinel/graphs/contributors"><img src="https://raw.githubusercontent.com/uniqueopensource/PromptSentinel/main/.github/contributors/count.svg" alt="2" height="20" align="top"/></a></h2>
<p>
  <a href="https://github.com/KPhanindraReddy" title="KPhanindraReddy"><img src="https://raw.githubusercontent.com/uniqueopensource/PromptSentinel/main/.github/contributors/kphanindrareddy.svg" width="40" height="40" alt="KPhanindraReddy"/></a>
  <a href="https://github.com/claude" title="claude"><img src="https://raw.githubusercontent.com/uniqueopensource/PromptSentinel/main/.github/contributors/claude.svg" width="40" height="40" alt="claude"/></a>
</p>
<!-- CONTRIBUTORS:END -->
