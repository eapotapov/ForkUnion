# Internal Documentation & Development Workflow

This directory contains internal analysis, investigation notes, and documentation for ForkUnion development work. These files are maintained in the `internal-docs` branch and are not intended for upstream PRs.

## Branch Strategy

### `internal-docs` (Your Main Working Branch)
- **Purpose**: Your daily development branch with all docs and fixes
- **Contains**: Analysis, investigation notes, code fixes, experiments
- **Where**: `origin/internal-docs` (your fork only)
- **Never PR'd upstream**: This branch stays in your fork

### `main` (Sync Branch)
- **Purpose**: Stays in sync with upstream original repo
- **Updated via**: `git pull upstream main`
- **Used for**: Creating clean feature branches for PRs

### `fix-issue-XXX` (Feature Branches)
- **Purpose**: Clean branches with ONLY the fix for PRing
- **Created from**: `main` (synced with upstream)
- **Contains**: Cherry-picked commits from `internal-docs`
- **Lifecycle**: Delete after PR is merged

## Daily Workflow

### 1. Working on Research & Fixes (Daily)

```bash
# Always work on internal-docs branch
git checkout internal-docs

# Do your research, write docs, code fixes
# Commit everything with clear messages
git commit -m "docs: Analysis of NUMA allocation in issue #45"
git commit -m "fix: Prevent overflow in thread index calculation"
git commit -m "docs: Benchmark results for ARM64 WFET"

# Push to your fork regularly
git push origin internal-docs
```

### 2. Creating a PR for a Fix

```bash
# Step 1: Update main from upstream
git checkout main
git pull upstream main
git push origin main

# Step 2: Create feature branch from clean main
git checkout -b fix-issue-45 main

# Step 3: Cherry-pick ONLY the fix commit (not docs)
git log internal-docs --oneline  # Find the commit hash
git cherry-pick <commit-hash-of-fix>

# Or if you need to make the fix now:
# Make changes, test, commit

# Step 4: Push and create PR
git push -u origin fix-issue-45
gh pr create --base ashvardanian:main --head eapotapov:fix-issue-45 \
  --title "Fix: Brief description" \
  --body "Fixes #45\n\nDescription of the fix..."

# Step 5: Return to your working branch
git checkout internal-docs
```

### 3. After PR is Merged

```bash
# Sync your main with upstream
git checkout main
git pull upstream main
git push origin main

# Merge back into internal-docs
git checkout internal-docs
git merge main

# Your internal-docs now has the merged fix from upstream
# Continue working...
```

## Directory Structure

```
docs/
├── README.md              # This file (workflow guide)
├── analysis/              # Root cause analysis, technical deep-dives
├── investigation/         # Research notes, exploration findings
├── fixes/                 # Proposed solutions, fix documentation
└── benchmarks/            # Performance testing results, profiling data
```

### Suggested File Naming

```
analysis/
  issue-45-numa-allocation-root-cause.md
  threading-model-deep-dive.md
  false-sharing-investigation.md

investigation/
  arm64-wfet-instruction-timing.md
  openmp-comparison-notes.md
  memory-ordering-experiments.md

fixes/
  issue-45-proposed-solution.md
  thread-index-overflow-fix.md
  numa-allocator-improvements.md

benchmarks/
  nbody-performance-comparison.md
  dispatch-latency-measurements.md
  results-2025-11-25/
```

## Git Remote Setup

Your local repo has two remotes:

```bash
origin    git@github.com:eapotapov/ForkUnion.git        # Your fork (push here)
upstream  https://github.com/ashvardanian/fork_union.git # Original (pull from here)
```

**Commands:**
```bash
git remote -v                    # View remotes
git fetch upstream               # Get updates from original repo
git pull upstream main           # Pull latest changes from original
git push origin internal-docs    # Push your work to your fork
```

## Quick Reference

### Start working
```bash
git checkout internal-docs
```

### Commit work
```bash
git add docs/analysis/my-investigation.md
git commit -m "docs: Analysis of issue #45"
git push origin internal-docs
```

### Create PR for fix
```bash
git checkout main && git pull upstream main
git checkout -b fix-issue-45 main
git cherry-pick <commit-hash>
git push -u origin fix-issue-45
gh pr create --base ashvardanian:main --head eapotapov:fix-issue-45
git checkout internal-docs
```

### Sync after merged PR
```bash
git checkout main && git pull upstream main
git checkout internal-docs && git merge main
```

## Tips

- **Commit often** on `internal-docs` - it's your workspace
- **Clear commit messages** help when cherry-picking (e.g., "docs: ...", "fix: ...", "test: ...")
- **Test fixes** before cherry-picking to PR branches
- **Keep main clean** - never commit directly to main, always work on branches
- **Sync regularly** - Pull from upstream weekly to avoid large merge conflicts

## Questions?

This workflow ensures:
- ✅ Your docs are always available while coding
- ✅ PRs contain only clean fixes (no internal notes)
- ✅ You stay synced with upstream changes
- ✅ Your work is backed up to your fork
