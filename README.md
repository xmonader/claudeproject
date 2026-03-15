# claudeproject

Build entire applications autonomously with Claude Code. Describe what you want. Walk away. Come back to a working project.

## The Idea

Most AI coding tools help you write individual functions or files. **claudeproject** manages the entire lifecycle: plan the architecture, break it into tickets, then execute every ticket autonomously — writing code, tests, building, and committing. You kick it off and go do something else.

## Quick Start

```bash
# Install
git clone <this-repo> ~/claudeproject
export PATH="$HOME/claudeproject/bin:$PATH"

# Create + build a project in one shot (YOLO mode)
claudeproject init myapp && cd myapp
claudeproject yolo "a CLI tool for managing DNS records across Cloudflare, Route53, and DigitalOcean"

# That's it. Go get coffee. Check back later.
claudeproject status
```

## YOLO Mode

One command. Describe what you want. Walk away.

```bash
claudeproject yolo "a REST API for managing bookmarks with tags, full-text search,
  user auth with JWT, PostgreSQL backend, and Docker Compose for deployment"
```

What happens:
1. **Plan phase (non-interactive):** Claude reads your description and generates `docs/design.md`, technical specs, and 20-60 tickets — same output as `claudeproject plan`, but without asking for feedback.
2. **Build phase:** Immediately starts implementing every ticket in dependency order.
3. Each ticket: writes code → builds → tests → commits
4. Auto-retries on failure (2 attempts per ticket)
5. Saves state — if interrupted, `claudeproject build` resumes where it left off

**YOLO vs `plan` + `build`:**
- Use `yolo` when you trust Claude's judgment and want to move fast.
- Use `plan` when you want to review and adjust the design before building.

You can monitor progress in another terminal:

```bash
# Watch the build log live
claudeproject log

# Check progress summary
claudeproject status
```

## Commands

### `claudeproject init <name>`

Scaffolds a new project directory with:
- `claudeproject.yaml` — project config (language, build commands, retry settings)
- `CLAUDE.md` — project instructions template for Claude
- `docs/`, `specs/`, `tickets/`, `scripts/` — empty directories
- Git initialized with initial commit

```bash
claudeproject init myapp
cd myapp
# Edit claudeproject.yaml to set language, build commands, etc.
```

### `claudeproject plan`

Interactive planning session. Use this when you want control over the design before building.

**Flow:**
1. Claude asks clarifying questions about what you want to build
2. Generates `docs/design.md` — architecture, components, data models, API design
3. Generates `specs/*.md` — technical specs for complex components
4. Generates `tickets/P0-001-*.md` through `P3-*-*.md` — every unit of work as a ticket
5. Generates `tickets/INDEX.md` — master index of all tickets
6. Updates `CLAUDE.md` with architecture decisions

**You review the output**, make any adjustments, then run `claudeproject build` when ready.

```bash
claudeproject plan
# Review generated docs/ specs/ tickets/
claudeproject build   # Start implementation
```

### `claudeproject yolo "<description>"`

Plan + build in one shot. No interaction needed after you hit enter.

Generates the same planning artifacts as `claudeproject plan`, but skips the review step and immediately starts building.

```bash
# Simple project
claudeproject yolo "a URL shortener with analytics"

# Complex project
claudeproject yolo "a decentralized compute platform where farmers contribute
  hardware and users deploy VMs. Use Go, Mycelium for networking, SQLite for
  state, JSON-RPC for APIs. Support content-addressed image dedup."
```

If it stops (failure or interruption), just resume:
```bash
claudeproject build     # auto-resumes from last checkpoint
```

### `claudeproject build [options]`

Execute tickets autonomously. Reads tickets from `tickets/INDEX.md` in order.

```bash
claudeproject build                  # Run everything (auto-resumes)
claudeproject build --phase 0        # Only Phase 0
claudeproject build --start P1-005   # Start from specific ticket
claudeproject build --retry          # Retry last failed ticket
claudeproject build --reset          # Start over from scratch
claudeproject build --dry-run        # Show what would run
claudeproject build --max-retries 3  # 3 attempts per ticket
```

**How auto-resume works:**
- State is saved to `scripts/.build-state` after every ticket
- Tracks: all completed tickets, last failure, retry count
- Running `claudeproject build` again skips completed tickets, resumes at the next one
- If it failed on a ticket, it retries with a prompt that tells Claude to check what broke

**What happens per ticket:**
1. Claude reads the ticket file (acceptance criteria, technical notes)
2. Claude reads CLAUDE.md (architecture decisions, settled context)
3. Claude writes code + tests
4. Claude runs `make build` — fixes errors if any
5. Claude runs `make test` — fixes failures if any
6. Claude does a self-review
7. Claude commits with conventional commit format
8. Runner verifies build passes post-commit
9. State saved → next ticket

### `claudeproject status`

Shows build progress with per-phase breakdown and progress bar.

```
claudeproject status

  Total:   12 / 45 tickets (33 remaining)

  Phase 0: 12 / 15  (Foundation)
  Phase 1: 0 / 15   (Usable Product)
  Phase 2: 0 / 10   (Production Ready)
  Phase 3: 0 / 5    (Scale)

  Last completed: P0-012-cli-vm-commands

  [████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░] 26%
```

### `claudeproject add "<description>"`

Add a feature to an existing project. Claude reads the codebase, generates new tickets, then implements them.

```bash
claudeproject add "add WebSocket support for real-time workload status updates"
claudeproject add "add rate limiting to the API with configurable per-user limits"
```

### `claudeproject fix "<description>"`

Fix a bug. Claude investigates, finds root cause, fixes it, adds a regression test, builds, tests, commits.

```bash
claudeproject fix "the /api/vms endpoint returns 500 when the node is offline"
claudeproject fix "memory leak in the heartbeat loop after 24 hours"
```

### `claudeproject refactor "<description>"`

Refactor code. Claude makes the change, ensures existing tests pass, commits.

```bash
claudeproject refactor "extract the billing logic from the API handler into its own package"
claudeproject refactor "replace the hand-rolled JSON-RPC client with a generated one"
```

### `claudeproject log`

Tail the build log in real-time. Useful for monitoring YOLO mode in another terminal.

```bash
claudeproject log
```

## Configuration

`claudeproject.yaml` in your project root:

```yaml
project:
  name: myapp
  language: go          # go | rust | python | typescript
  description: "A short description of your project"

build:
  max_retries: 2        # Attempts per ticket before stopping (default: 2)
  verify_build: true    # Run build command after each ticket
  verify_tests: true    # Run test command after each ticket
  build_cmd: "make build"    # Build command
  test_cmd: "make test"      # Test command
  lint_cmd: "make lint"      # Lint command (optional)

claude:
  allowed_tools: "Edit,Write,Read,Bash,Glob,Grep"  # Tools Claude can use
```

### Language Examples

**Go:**
```yaml
project:
  language: go
build:
  build_cmd: "go build ./..."
  test_cmd: "go test ./..."
  lint_cmd: "golangci-lint run"
```

**Rust:**
```yaml
project:
  language: rust
build:
  build_cmd: "cargo build"
  test_cmd: "cargo test"
  lint_cmd: "cargo clippy"
```

**Python:**
```yaml
project:
  language: python
build:
  build_cmd: "python -m py_compile *.py"
  test_cmd: "python -m pytest"
  lint_cmd: "ruff check ."
```

**TypeScript:**
```yaml
project:
  language: typescript
build:
  build_cmd: "npm run build"
  test_cmd: "npm test"
  lint_cmd: "npm run lint"
```

## Ticket Format

Every ticket is a markdown file in `tickets/`:

```markdown
# P0-005: Command Executor with Idempotency

**Phase:** 0
**Component:** agent
**Priority:** critical
**Depends on:** P0-001, P0-021
**Estimated effort:** L (1-2 weeks)

## Description
What needs to be built and why.

## Acceptance Criteria
- [ ] Concrete, testable criterion 1
- [ ] Concrete, testable criterion 2
- [ ] Unit tests for X
- [ ] Integration test for Y

## Technical Notes
Implementation hints, key decisions, links to specs.
```

**Phase numbering:**
- Phase 0: Foundation / MVP — the minimum to prove the concept works
- Phase 1: Usable product — what you'd show to early users
- Phase 2: Production ready — reliability, security, monitoring
- Phase 3: Scale — federation, marketplace, advanced features

**Effort sizing:**
- **S** (1-2 days): Config file, simple endpoint, small utility
- **M** (3-5 days): A module, a complete feature, a test suite
- **L** (1-2 weeks): A subsystem, a complex integration
- **XL** (2-4 weeks): A major component, a protocol implementation

## How It Stays Efficient (Token Usage)

claudeproject is designed to minimize Claude Code token usage:

1. **CLAUDE.md is your memory.** Architecture decisions persist across sessions. Claude reads it at the start of every ticket — no re-explaining.

2. **One ticket = one focused session.** Each `claude -p` invocation starts fresh with minimal context. No accumulated bloat.

3. **Tickets are the spec.** Claude reads the ticket file — acceptance criteria, technical notes, dependencies. The prompt is tiny.

4. **Auto-resume avoids waste.** If interrupted, it picks up at the next ticket. No re-doing completed work.

5. **Retries are targeted.** The retry prompt tells Claude to check what broke, not start over.

## Project Structure (after plan)

```
myapp/
├── claudeproject.yaml         # Project config
├── CLAUDE.md                  # Architecture decisions (auto-updated)
├── Makefile                   # Build targets
├── docs/
│   └── design.md              # Design document
├── specs/                     # Technical specs
│   ├── api.md
│   └── storage.md
├── tickets/                   # All tickets
│   ├── INDEX.md               # Master index
│   ├── P0-001-project-setup.md
│   ├── P0-002-core-module.md
│   └── ...
├── scripts/
│   ├── build.log              # Build output log
│   └── .build-state           # Resume state (auto-managed)
├── internal/                  # Your code (generated by Claude)
│   ├── server/
│   ├── storage/
│   └── ...
├── cmd/
│   └── myapp/
│       └── main.go
└── go.mod
```

## Tips

- **Start small.** Your first yolo project should be something simple (URL shortener, CLI tool, REST API). Get a feel for the flow.
- **Be specific in descriptions.** "A REST API" is vague. "A REST API for bookmarks with PostgreSQL, JWT auth, and tag-based search" gives Claude much better direction.
- **Review the plan before building.** After `claudeproject plan`, read `docs/design.md` and skim the tickets. Adjust anything that's wrong before `claudeproject build`.
- **CLAUDE.md is powerful.** Add constraints, preferences, and decisions to CLAUDE.md. It's read at every ticket. "Never use an ORM — write raw SQL" in CLAUDE.md means every ticket follows that rule.
- **Monitor with `claudeproject log`.** In another terminal, `claudeproject log` shows live output.
- **Resumption is free.** Kill it anytime (`Ctrl+C`). Run `claudeproject build` to resume. No work is lost.

## Limitations

- Requires [Claude Code CLI](https://claude.com/claude-code) installed and authenticated.
- Works best with Go, Rust, Python, TypeScript. Other languages work but may need manual CLAUDE.md guidance.
- Complex integrations (databases, external APIs, hardware) may need manual intervention for the first ticket that sets up the dev environment.
- YOLO mode generates the plan non-interactively — it makes reasonable choices but may not match your exact preferences. Use `plan` + `build` if you want to review the design first, or edit the generated `docs/design.md` and tickets before running `build`.
