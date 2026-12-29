# InsightDock Patch Pack v0.1 — AR01–02 / FIX-001–005

Base: Zenobia000/ai-product-design feat/mvp-merge
SHA: c6713eed74fd43430b8ed73c32383340a62be93e
Alpha source for AR01/02: royee0503/AIPE05-Group4-InsightDock main 47b61d9db8ca625ecdec8da15fda009ed0f0b5a9

GitHub was read-only. This pack contains independent unified Git diffs and tests, not a replacement backend or a deployment package. No group approval, merge or production remediation is claimed. Keep this pack outside the source tree; use a local feature branch/worktree. Each FIX is independent of AR01/AR02 and the other FIXes at the pinned baseline. If a patch is already applied, do not apply it again.

## Patch manifest / scope

| Patch | Review | Scope | Test file (relative to _import/idea2poc/) | Status |
|---|---|---|---|---|
| AR01_pytest.patch | AR01 | four concurrent same decisions; add test only | backend/tests/test_flow.py (-k concurrent_same_decision) | Full API pytest pending |
| AR02_pii.patch | AR02 | isolated PII rule module / 11 tests | backend/agents/common/tests/test_pii.py | 11 unittest cases passed; full pytest pending |
| FIX-001_raw_mask_before_clip.patch | M09 | existing DB secret rules before truncation | backend/tests/test_fix001_raw_mask.py | 1 unittest red→green |
| FIX-002_checkpoint_project_scope.patch | M07 | atomic DB decision claim project_id scope | backend/tests/test_fix002_checkpoint_scope.py | 1 unittest red→green; not an API exploit claim |
| FIX-003_timeout_late_progress.patch | M04 | drop newly attempted progress callbacks after timeout or completion | backend/tests/test_fix003_late_progress.py | 2 unittest cases pass; late callback regressed on original |
| FIX-004_accounting_startup_fail_closed.patch | M10 | require usage sink, journal and budget provider registration on application startup | backend/tests/test_fix004_accounting_startup.py | 2 isolated unittest cases pass; three injected hook failures regressed on original |
| FIX-005_graph_failure_diagnostics.patch | M09 | reuse common.llm.mask before storing graph error, contract problems, traceback/rejected output; selected orchestrator logs | backend/tests/test_fix005_failure_mask.py | compile/apply check only; FastAPI integration pending |

FIX-001/002 use actual SQLite schema and temporary DB; FIX-003 uses events and mocked timeout configuration; FIX-004 uses mock LLM hook objects and no transport. FIX-005 requires actual MVP dependencies. The six FIX-001–004 tests and eleven AR02 tests passed together using unittest. All seven patches applied in sequence against copied original source; Python syntax verified. The full branch/pytest conftest and real API were not executed. Never enable real LLM calls for these tests. Use synthetic inputs/test DB only.

## Local PowerShell

If you already have a local MVP worktree, use that. Otherwise, after owner approval:

```powershell
cd C:\Users\royee\InsightDock
git fetch group
git rev-parse group/feat/mvp-merge
# Check expected SHA above; stop on mismatch.
git worktree add -b royee/ar01-ar02 ..\InsightDock-AR01-AR02 group/feat/mvp-merge
cd ..\InsightDock-AR01-AR02
git status --short
```

Extract zip outside worktree. Example pack directory:
```powershell
$pack = "$HOME\Downloads\InsightDock-Patch-Pack-v0.1"
$p = Join-Path $pack "bugfix\FIX-001_raw_mask_before_clip.patch"
git apply --check $p
# Only if the check succeeds and changes are approved:
git apply $p
git status --short
git diff
cd _import\idea2poc
$env:LLM_MOCK = "1"
$env:LLM_RPM = "0"
$env:LLM_ALLOW_REAL_IN_TESTS = "0"
uv sync --project backend --locked
uv run --project backend --locked python -m pytest backend/tests/test_fix001_raw_mask.py -vv
```
If using an already provisioned MVP virtualenv, substitute python -m pytest for uv run ... python -m pytest. From the worktree root repeat check/apply/test for each FIX; avoid applying FIX-004 until the LLM/PM owner approves startup behavior. Apply FIX-005 after reviewing error diagnostics with the owner.

Combined targeted tests after applying FIX-001–005:
```powershell
cd C:\Users\royee\InsightDock-AR01-AR02\_import\idea2poc
$env:LLM_MOCK = "1"
$env:LLM_RPM = "0"
$env:LLM_ALLOW_REAL_IN_TESTS = "0"
uv run --project backend --locked python -m pytest backend/tests/test_fix001_raw_mask.py backend/tests/test_fix002_checkpoint_scope.py backend/tests/test_fix003_late_progress.py backend/tests/test_fix004_accounting_startup.py backend/tests/test_fix005_failure_mask.py -vv
```
Then run existing test_flow.py, test_no_real_models.py, agents/common/tests/test_llm_guards.py and test_cost_accounting.py, plus full agreed unit suite (not browser and not slow and not real_llm).

## Scope limits

- FIX-001 does not make the DB's existing regex comprehensive, purge legacy rows, or implement personal-data masking.
- FIX-002 hardens the data-layer API; the HTTP route already checks project ownership. Does not enforce current actor or gate generation, fix applied/advanced atomicity, or replace CORE-6.
- FIX-003 does not stop running threads, block a callback already in progress, fence provider/DB operations, or provide distributed cancellation.
- FIX-004 deliberately aborts startup if a required hook cannot register, even in replay/mock operation. Does not guarantee journal writes, attempt idempotency, or that all external transport entry points are guarded. Quota initialization remains as existing.
- FIX-005 is a credential/image diagnostic mitigation using existing masking, not an AR02 runtime integration, complete PII protection, snapshot encryption, raw-data minimization, or retroactive data cleanup. Other logging surfaces remain to be audited.
- M01, M02, M03, M05, M06, M08, M11 and M12 are architecture/policy/doc work, not standalone production fixes in this pack. M04/M07/M09/M10 remain open for unaddressed scopes. See plan.md v0.6 and owner approvals.
