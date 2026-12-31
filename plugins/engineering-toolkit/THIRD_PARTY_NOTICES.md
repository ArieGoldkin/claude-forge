# Third-party notices — etk (engineering-toolkit)

Some files in this plugin contain text or code from the projects below. Each license is printed in full, unless its section says otherwise. "Adapted" means
shortened, reworded or extended here. Paths are relative to this plugin.

## Matt Pocock's skills

[mattpocock/skills](https://github.com/mattpocock/skills), MIT.

| Our file | Upstream | What was taken |
|---|---|---|
| `skills/caveman/SKILL.md` | `skills/productivity/caveman/SKILL.md`, 2026-05-19 | adapted: the rules and examples |
| `skills/audit-skill/SKILL.md` | `writing-great-skills` | the terms "no-op" and "sediment" and the idea of pruning; the wording is ours |
| `skills/zoom-out/SKILL.md` | `skills/engineering/zoom-out/SKILL.md`, 2026-05-19 | adapted: the instruction to explain one level up |

### License (MIT)

```text
MIT License

Copyright (c) 2026 Matt Pocock

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## OrchestKit (formerly SkillForge)

[yonatangross/orchestkit](https://github.com/yonatangross/orchestkit), MIT. It was named SkillForge until January 2026, so both copyright lines are kept. "Commit" is the upstream
version whose text matches best.

| Our file | Upstream file | Commit | What it is |
|---|---|---|---|
| `commands/agent-loops.md` | `.claude/skills/agent-loops/SKILL.md` | `279c9e528` | one sentence (the description) |
| `skills/agent-loops/SKILL.md` | `.claude/skills/agent-loops/SKILL.md` | `279c9e528` | adapted |
| `skills/agent-loops/capabilities.json` | `.claude/skills/agent-loops/capabilities.json` | `279c9e528` | copied, with small changes |
| `skills/brainstorming/references/agent-prompts.md` | `.claude/commands/brainstorm.md` | `910e7632b` | adapted |
| `skills/brainstorming/references/deep-mode-phases.md` | `.claude/commands/brainstorm.md` | `910e7632b` | adapted |
| `skills/brainstorming/references/synthesis-agents.md` | `.claude/commands/brainstorm.md` | `910e7632b` | adapted |

### License (MIT)

```text
MIT License

Copyright (c) 2025 SkillForge Contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

From 2026-01-23 the same license carries this line instead: `Copyright (c) 2026 OrchestKit Contributors`.

## loop-engineering

[cobusgreyling/loop-engineering](https://github.com/cobusgreyling/loop-engineering), MIT. Read at 2026-07-10.

| Our file | Upstream | What was taken |
|---|---|---|
| `skills/agent-loops/references/loop-failure-modes.md` | `docs/failure-modes.md` | names and symptoms of the failure modes; the mitigations are ours |
| `skills/auto-research/references/autonomy-ladder.md` | the L1 to L3 ladder | the idea of the ladder; the definitions are ours |
| `skills/auto-research/references/recipes.md` | the loop cost table | the idea of listing cadence and cost |

### License (MIT)

```text
MIT License

Copyright (c) 2026 Cobus Greyling and contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## debug-skill

[AlmogBaku/debug-skill](https://github.com/AlmogBaku/debug-skill), MIT. The approach was adopted from it; no wording is shared.

| Our file | Upstream | What was taken |
|---|---|---|
| `skills/fix-bug/` (observation-driven debugging), `skills/tool-wrapper-patterns/SKILL.md` | `skills/` | the approach: observe before changing, test one hypothesis at a time, keep tool output short |

### License (MIT)

```text
MIT License

Copyright (c) 2025 Almog Baku

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## superpowers

[obra/superpowers](https://github.com/obra/superpowers), MIT. The approach was adopted from it; no wording is shared.

| Our file | Upstream | What was taken |
|---|---|---|
| the `Compliance` sections of `skills/cover/`, `skills/development-pipeline/`, `skills/verify/`, `skills/fix-bug/` and `skills/experiment/`; the status codes of the agents | `skills/` | the approach: firm rules, red flags and answers to common excuses; four status codes |

### License (MIT)

```text
MIT License

Copyright (c) 2025 Jesse Vincent

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## Arie Goldkin's earlier public work

These files began in [ArieGoldkin/ai-agent-hub](https://github.com/ArieGoldkin/ai-agent-hub) (2025, MIT, `Copyright (c) 2024 Arie Goldkin`), Arie Goldkin's own earlier public project:

- `agents/sprint-prioritizer.md`
- `commands/allocate-tasks-parallel.md`, `commands/architecture-decision-record.md`, `commands/code-review-playbook.md`, `commands/start-parallel.md`, `commands/sync-parallel.md`
- `skills/agent-loops/templates/agent-workflow-template.ts`
- `skills/architecture-decision-record/SKILL.md`, `skills/architecture-decision-record/checklists/adr-review-checklist.md`, `skills/architecture-decision-record/examples/adr-0001-adopt-microservices.md`, `skills/architecture-decision-record/examples/adr-0002-choose-postgresql.md`, `skills/architecture-decision-record/examples/adr-0003-api-versioning-strategy.md`, `skills/architecture-decision-record/references/adr-writing-guide.md`, `skills/architecture-decision-record/templates/adr-frontmatter.yaml`, `skills/architecture-decision-record/templates/adr-template.md`
- `skills/brainstorming/SKILL.md`, `skills/brainstorming/assets/decision-matrix-template.md`, `skills/brainstorming/assets/design-doc-template.md`, `skills/brainstorming/references/example-session-auth.md`, `skills/brainstorming/references/example-session-dashboard.md`
- `skills/code-review-playbook/checklists/code-review-checklist.md`, `skills/code-review-playbook/templates/pr-template.md`, `skills/code-review-playbook/templates/review-feedback-template.md`
- `skills/evidence-verification/SKILL.md`, `skills/evidence-verification/examples/evidence-example.json`, `skills/evidence-verification/references/evidence-templates.md`, `skills/evidence-verification/references/integration.md`, `skills/evidence-verification/references/quality-standards.md`, `skills/evidence-verification/references/workflows.md`, `skills/evidence-verification/templates/build-evidence.md`, `skills/evidence-verification/templates/evidence-checklist.md`, `skills/evidence-verification/templates/test-evidence.md`
- `skills/quality-gates/SKILL.md`, `skills/quality-gates/references/best-practices.md`, `skills/quality-gates/references/templates.md`, `skills/quality-gates/references/workflows.md`, `skills/quality-gates/templates/complexity-assessment.md`, `skills/quality-gates/templates/gate-check-template.md`, `skills/quality-gates/templates/requirements-checklist.md`
- `skills/security-checklist/SKILL.md`, `skills/security-checklist/checklists/owasp-top-10-checklist.md`
- `skills/testing-strategy-builder/SKILL.md`, `skills/testing-strategy-builder/checklists/test-coverage-checklist.md`, `skills/testing-strategy-builder/references/code-examples.md`, `skills/testing-strategy-builder/templates/test-case-template.md`, `skills/testing-strategy-builder/templates/test-plan-template.md`

OrchestKit has carried most of these skills too since December 2025. The hub had them first.

### License (MIT)

```text
MIT License

Copyright (c) 2024 Arie Goldkin

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
