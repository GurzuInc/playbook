# Chapter 4: Context Engineering

> **Part 2 — The Workflow**

AI assistants have no persistent memory of your project between sessions. Every time you start a new conversation, the AI knows nothing about your codebase, your conventions, your architecture decisions, or the mistakes your team has already made and learned from. **Context engineering** — curating what the AI knows about your project — has become as important as prompt engineering. As ThoughtWorks puts it: prompt engineering optimizes human-LLM interaction, while context engineering optimizes agent-LLM interaction.

This chapter covers the complete ecosystem of files that give AI tools the context they need to work effectively in your codebase. Getting this right is the single highest-leverage investment a team can make in AI-augmented development.

## 4.1 CLAUDE.md: The Project Constitution

Every project must maintain a `CLAUDE.md` (or equivalent rules file for other AI tools like Cursor rules, Copilot instructions) at the repository root. This file is the single source of truth for how the AI should operate within your codebase. It is loaded automatically at the start of every AI session and defines the permanent rules, conventions, and boundaries of your project.

### What CLAUDE.md Should Contain

- **Project overview:** What the project does, its architecture, key technologies.
- **Code conventions:** Naming patterns, file structure, import ordering, error handling patterns.
- **Do's and Don'ts:** Specific patterns to use and avoid. Example: "Use React Query for data fetching, never use useEffect for API calls. Use uv for Python 3.12 dependencies, never use pip. Don't construct logic from scratch if there is already a standard library available — research on the web first."
- **Testing conventions:** Test framework, naming patterns, what to test, minimum coverage expectations.
- **Git conventions:** Commit message format, branch naming, PR size limits.
- **Architecture boundaries:** What modules exist, their responsibilities, and what should NOT cross boundaries.

> ### Rule of Thumb
>
> Keep `CLAUDE.md` ruthlessly pruned. If the AI already does something correctly without the instruction, delete it. Every line must earn its place by solving a real problem you have actually encountered. A senior engineer at a major enterprise describes their production `CLAUDE.md` as 13KB and strictly maintained.

## 4.2 The Five-Layer File Ecosystem

Beyond `CLAUDE.md`, leading engineering teams maintain an entire ecosystem of markdown files that serve different purposes in the AI-augmented workflow. Understanding this ecosystem is critical because not all context is created equal — some files are permanent project rules, others are per-feature specifications, and others are executable automation.

### Layer 1: Project Constitution (Always-On Context)

These files are loaded automatically at the start of every AI session. They define the permanent rules, conventions, and boundaries of your project.

| File | Purpose | What Goes In It | Tool Support |
|---|---|---|---|
| `CLAUDE.md` | Project constitution for Claude Code | Tech stack, conventions, commands, architecture boundaries, do's and don'ts | Claude Code (primary), VS Code Copilot (opt-in), Cursor (via import) |
| `AGENTS.md` | Universal agent instructions (emerging standard) | Same as `CLAUDE.md` but tool-agnostic. Backed by Linux Foundation's AGENTS.md standard | Codex CLI, Copilot, Cursor, Claude Code, Windsurf, and others |
| `.cursorrules` | Cursor project rules (legacy, still works) | Coding conventions for Cursor IDE | Cursor only. Migrating to `.cursor/rules/*.mdc` |
| `copilot-instructions.md` | GitHub Copilot project instructions | Project conventions for Copilot Chat and code review | GitHub Copilot in VS Code, JetBrains, GitHub.com |
| `constitution.md` | Non-negotiable project principles (GitHub Spec Kit) | Testing requirements, stack mandates, organizational standards | GitHub Spec Kit, any SDD workflow |

> ### Gurzu Principle: One Source of Truth
>
> Maintain `AGENTS.md` as the canonical rules file and distribute to tool-specific locations via sync scripts. This prevents rules from drifting across tools. Section 4.5 covers the synchronization pattern.

### Layer 2: Steering Documents (Project Memory Bank)

Steering documents provide high-level context that persists across all AI sessions and features. They are distinct from specs (which are feature-specific). Kiro IDE introduced the term "steering" and defaults to three files. Other SDD tools follow similar patterns.

| File | Purpose | Contents |
|---|---|---|
| `product.md` | Product context: what are we building and why | Product mission, target users, key features, business constraints, success metrics |
| `tech.md` | Technical standards and decisions | Tech stack with versions, architectural patterns, API conventions, testing strategy, deployment approach |
| `structure.md` | Codebase map | Directory structure, module boundaries, key files and their purposes, import/dependency rules |
| `architecture.md` | System architecture and design decisions | Architecture diagrams (Mermaid), API contracts, data flow, integration points, ADRs |

### Layer 3: Spec Documents (Feature-Specific, Created Per Feature)

Spec documents are the core of Spec-Driven Development (Chapter 3). They are created fresh for each feature or bugfix, live alongside the feature branch, and follow a structured progression:

| File | Phase | Created By | Contents |
|---|---|---|---|
| `requirements.md` | Specify | Human writes high-level brief; AI expands into formal requirements | User stories, acceptance criteria (EARS pattern), constraints, non-functional requirements, scope boundaries |
| `design.md` | Design | AI proposes architecture from requirements; Human reviews | Technical architecture, API endpoints, data models, sequence diagrams, technology choices |
| `tasks.md` | Plan | AI decomposes design into atomic tasks; Human validates | Numbered task list with dependencies, inputs/outputs per task, acceptance criteria per task |
| `bugfix.md` | Bug workflow | Human reports bug; AI analyzes current vs expected behavior | Bug description, reproduction steps, current behavior, expected behavior, root cause analysis, fix plan |

> ### Expert Insight
>
> **Birgitta Böckeler (Martin Fowler's ThoughtWorks):** Specs are not bureaucracy. They are the mechanism that keeps AI agents aligned with intent. Without them, you are debugging the AI's assumptions rather than reviewing its implementation.

### Layer 4: Skills, Agents, Commands, and Hooks

Beyond documentation files, modern AI-augmented repos contain **executable configuration** that automates and enforces workflows:

| Component | What It Does | Example Use Case |
|---|---|---|
| **Skills** (`.claude/skills/`) | Markdown-based guides that teach the AI how to handle specific types of work. Loaded on demand when relevant. | `testing-patterns/SKILL.md`: "When writing tests, always use msw for API mocking. Never mock at the network level with jest.mock." |
| **Slash Commands** (`.claude/commands/`) | Saved prompts invoked by typing `/command-name`. Like aliases for complex, multi-step prompts. | `/pr-review`: Reads the current diff, checks against CLAUDE.md conventions, outputs structured feedback. |
| **Subagents** (`.claude/agents/`) | Specialized AI agents with restricted tool access and focused instructions. Sandboxed by design. | `code-reviewer.md`: Agent that only has Read/Grep access, focused on security review. Cannot edit files. |
| **Hooks** (`settings.json`) | Deterministic code that runs at specific moments: before/after tool use, before/after commands. | `PostToolUse` hook: Auto-format Python files with Black after every edit. `PreCommit` hook: Block commit unless all tests pass. |
| **Prompt Files** (`.github/prompts/`) | Reusable, task-specific prompts that can be executed directly from VS Code or GitHub. | `/specify`: "Interview me about this feature. Ask about users, workflows, edge cases, constraints. Produce requirements.md." |

### Layer 5: The Complete Repository Structure

Here is the recommended file structure for an AI-ready Gurzu project, synthesized from Vercel, Anthropic, GitHub Spec Kit, and Kiro best practices:

```
your-project/
├── AGENTS.md                        # Universal agent rules (canonical source)
├── CLAUDE.md                        # Claude Code project constitution
├── .cursor/rules/*.mdc              # Cursor-specific rules
├── .github/
│   ├── copilot-instructions.md      # GitHub Copilot instructions
│   └── prompts/                     # Reusable prompt files
├── .claude/
│   ├── settings.json                # Hooks configuration
│   ├── commands/                    # Slash commands
│   ├── agents/                      # Subagent definitions
│   └── skills/                      # Skill files
├── docs/
│   ├── steering/
│   │   ├── product.md               # Product context
│   │   ├── tech.md                  # Technical standards
│   │   ├── structure.md             # Codebase map
│   │   └── architecture.md          # System architecture
│   └── specs/
│       └── [feature-name]/
│           ├── requirements.md      # Feature requirements
│           ├── design.md            # Technical design
│           └── tasks.md             # Implementation tasks
├── src/                             # Application source code
└── tests/                           # Test files
```

## 4.3 Writing Effective Context Files

A GitHub study of 2,500+ agent configuration files found a stark divide: most agent files fail because they are too vague. Writing effective context files is a learnable skill. The following principles come from Addy Osmani (Google), Anthropic engineers, Birgitta Böckeler (ThoughtWorks/Martin Fowler), and practitioners shipping production AI workflows.

### Include the "Why" Behind Rules

When instructions explain **why** a convention exists, the AI makes better decisions in edge cases. Compare:

| Bad (Vague) | Good (Explains Why) |
|---|---|
| Use date-fns for dates. | Use date-fns instead of moment.js because moment.js is deprecated and adds 300KB to the bundle. |
| Don't use useEffect for API calls. | Don't use useEffect for API calls. Use React Query because it handles caching, deduplication, and error states that useEffect requires manual implementation for. |
| Follow our coding standards. | For Rails: snake_case for Ruby, follow `rubocop-rails-omakase`, run `brakeman` and `bundler-audit` before any auth or payment-related PR. For TypeScript: camelCase, named exports only (improves tree-shaking and IDE autocomplete), absolute imports from `@/` prefix. |

### Use Boundary Markers for Clarity

Addy Osmani and Anthropic engineers recommend structuring `CLAUDE.md` with explicit boundary markers that signal risk levels:

```markdown
## Boundaries

✅ Always: Run tests before commits, use existing patterns,
   follow error handling conventions

⚠ Ask first: Database schema changes, new dependencies,
   changes to auth logic, API contract modifications

❌ Never: Direct database manipulation in production,
   skipping tests, modifying CI/CD config without review
```

This three-tier system gives the AI a clear decision framework. The AI knows what it can do autonomously, what requires confirmation, and what is absolutely off-limits.

### Show Patterns, Not Just Rules

The AI responds more effectively to concrete code examples than abstract rules. Skip conventions that standard linters already enforce. Focus on non-obvious, project-specific patterns:

```python
## API Error Handling Pattern

# CORRECT:
try:
    result = await service.process(data)
except ServiceUnavailableError:
    return fallback_response()
except ValidationError as e:
    log.warning("Validation failed", error=e, input=data)
    raise HTTPException(422, detail=str(e))

# WRONG:
try:
    result = await service.process(data)
except Exception:
    return None  # Never swallow errors silently
```

### Keep Files Ruthlessly Pruned

An over-specified `CLAUDE.md` gets half-ignored because important rules get lost in the noise. The rule: if the AI already does something correctly without the instruction, delete it. Every line must earn its place by solving a real problem you have actually encountered.

**Practical test:** After writing a rule, ask yourself: "Did this fix a specific problem we actually had?" If the answer is no, it does not belong in the file.

### Modular Context Over Monolithic Files

Instead of one massive rules file, use multiple focused files with clear scoping:

| Approach | When to Use | Benefit |
|---|---|---|
| Single `AGENTS.md` | Small projects, simple stacks | Simplicity, easy to maintain |
| `AGENTS.md` + steering docs | Medium projects, Gurzu's typical client work | Separation of concerns: rules vs. context |
| Full ecosystem (steering + specs + skills + hooks) | Large projects, long-running codebases, teams of 5+ | Maximum AI effectiveness, automated enforcement, reproducible workflows |

### Scoped Rules for Scoped Code

VS Code Copilot, Cursor, and Claude Code all support path-scoped rules. A React frontend and a Python backend in the same repo should not get the same instructions. Use `.github/instructions/react.instructions.md` with `applyTo: "**/*.tsx"` for frontend rules, and a separate file for backend rules. Cursor's `.mdc` format supports similar scoping with glob patterns in YAML frontmatter.

## 4.4 Multi-Tool Synchronization

Different team members may prefer different AI tools. This is fine and even desirable — different tools have different strengths. The problem is keeping rules synchronized. Here is the recommended approach:

### The Single Source of Truth Pattern

Maintain one canonical file (`AGENTS.md` or `docs/ai-rules-base.md`) and distribute it to all tool-specific locations via a pre-commit hook or sync script:

```sh
#!/bin/sh
# .git/hooks/pre-commit - sync AI rules across tools
BASE="AGENTS.md"
cp "$BASE" CLAUDE.md
cp "$BASE" .github/copilot-instructions.md
# Cursor needs .mdc frontmatter - prepend it
echo "---\ndescription: Project rules\nglobs: **/*\n---" \
    | cat - "$BASE" > .cursor/rules/project.mdc
git add CLAUDE.md .github/copilot-instructions.md .cursor/rules/project.mdc
```

**Accept controlled divergence:** In practice, 90%+ of content is identical across tools. Tool-specific additions (Cursor's MDC frontmatter, `CLAUDE.md`'s `@path` imports) can live only in the relevant file. The core rules stay in one place.

---

> ### Chapter Summary
>
> Context engineering is the highest-leverage investment in AI-augmented development. A well-maintained `CLAUDE.md` and file ecosystem means the AI starts every session already knowing your conventions, boundaries, and patterns. Without it, you spend the first 20% of every session re-teaching the AI things it should already know.

---

**Next:** [Chapter 5: Code, Review, and Commit →](./05-code-review-and-commit.md)
