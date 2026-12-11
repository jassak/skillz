# ADR 0001: Unsupervised runs keep flat coordination; nested coordination is abandoned

- Status: accepted, 2026-12-11
- Decided by: the user, after a measured comparison and their own review of both results
- Nested workflow, for reference: commit `269831c` ("Merge milestone run-modes: supervised/unsupervised runs, nested coordination"), kept reachable by the tag `archive/nested-coordination`
- Flat workflow as run in the experiment: commit `8e77307` (end of run-modes slice 1)

## Context
- `deliver` builds a roadmap slice by slice. In an unsupervised run, one coordinator (the main session) runs every slice: it briefs implementer and reviewer agents, merges their work and keeps statuses and logs.
- In a long unsupervised run, the coordinator's context reached 90% of its window. The worry: compaction loses run state (task statuses, decisions, open findings), and a full context follows instructions less sharply.
- The idea: nested coordination. The roadmap coordinator hands each slice to a fresh `spec-coordinator` agent, which runs the implementers and reviewers and hands back a short summary. The main context stays small however long the run.
- It was built as slice 2 of the run-modes roadmap, then compared with the flat workflow on a real roadmap.

## Decision
- Unsupervised runs keep flat coordination: one coordinator runs every slice.
- Nested coordination is removed from `main`: `agents/spec-coordinator.md`, `deliver`'s "Nested run (unsupervised)" and "Slice-only mode (spec-coordinator)", the glossary terms Roadmap coordinator, Spec-coordinator and Slice-only mode, and the README text about them.
- Kept from the same milestone: supervised/unsupervised modes, the four Autonomy rules, pre-flight, and `.gitignore` for `.claude/worktrees/` in this repo.

## Why
On a 5-slice roadmap, nested cost 39% more, took 24% longer, and its code was not better (a blind review rated flat slightly better; the user's own review agreed). Its advantage, a small main context, didn't buy anything here: the flat context peaked at 163k with no compaction, and re-reading it was cheap because cache reads cost 5% of the input price. On cost, flat wins or ties at almost any size (see the scaling estimate).

## What nested coordination was
- The roadmap coordinator started one `spec-coordinator` agent per slice (Opus), briefed with the roadmap, slice, spec and branch only.
- The spec-coordinator ran `deliver`'s per-slice steps for its slice: tasks, review, final checkpoint and the slice's statuses, then handed back a summary of about 10 lines.
- After each hand-back the roadmap coordinator checked the files: branch checked out, clean tree, the roadmap row, `LOG.md`'s final checkpoint, the task table. On a mismatch: resume the spec-coordinator once, then a fresh one picking up from the files, then block the slice.
- Remarks after the run went to the slice's spec-coordinator (resumed with `SendMessage`), which fixed them with fresh implementers.

### Lessons from building it
- Nested agents work: a subagent can start agents (with worktrees) and agents below it.
- A subagent can't wait across turns. Ending its turn is handing back; a background timer doesn't keep it alive. `SendMessage` and `run_in_background` return immediately, so a spec-coordinator that "waited" for them handed back early. Reports of its orphaned agents then went to the main session.
- What works: every agent a subagent starts runs in the foreground. Several foreground `Agent` calls in one message run in parallel and return when all are done. So fix rounds inside a subagent use fresh agents, not resumed ones.
- The file check after each hand-back caught every mismatch in testing, and resume-once recovery worked.
- A project inside `~/.claude` can't be written to (protected path); test projects go elsewhere.
- Worktrees of one repo share branch names, so two runs of the same roadmap need separate clones, not worktrees.

## The experiment

### Toy runs (building nested)
A 2-slice toy project, run headless with `claude -p`. API-equivalent costs (the runs used a claude.ai Pro sign-in, not billed per token):

| Run | Cost | Outcome |
|---|---|---|
| 1 | $0.62 | Stopped: the project was under `~/.claude`, every write refused |
| 2 | $2.42 | Built both slices; both spec-coordinators handed back early (the wait rule failed) |
| 3 | $1.89 | After the foreground-only fix: clean, one hand-back per slice |
| Remark on run 3 | $0.34 | Resumed session; fixed through the slice's spec-coordinator |

### Run 1: planner-cards on the `run` project
- Roadmap: 5 slices, one task each, `Mode: unsupervised`. Approved roadmap and specs at `run` commit `d0ec45b1`.
- Setup:
  - two local clones of `run` at `d0ec45b1`, no remote, each with its own copy of `data/`;
  - each linked to one skills worktree (`experiment/flat` at `8e77307`, `experiment/nested` at `269831c`);
  - all checks passing before the runs.
- Interactive sessions, Opus 5.5, auto mode, the same prompt, one after the other (flat first): `/deliver tickets/roadmaps/20261211-1405-planner-cards.md — Go: start the unsupervised run now; I'm away until it's done.`
- Both runs built all 5 slices to "needs you: approve final checkpoint", with no compaction. Both pass all checks: 724 backend tests; 228 (flat) and 246 (nested) frontend tests; typecheck and lint.

Costs were priced per API call from the session transcripts (each `requestId` counted once). Rates per million tokens:

| Model | Input | Output | Cache read | 5m write | 1h write |
|---|---|---|---|---|---|
| Opus 5.5 | $4 | $20 | $0.20 | $5 | $8 |
| Sonnet 5.5 | $2 | $10 | $0.10 | $2.50 | $4 |

| | Flat | Nested | Difference |
|---|---|---|---|
| Cost | $6.68 | $9.30 | nested +39% |
| Wall-clock time | 32 min | 40 min | nested +24% |
| Main session's final context | 163k | 65k | nested −60% |
| Main session calls | 68 | 19 | |
| Agents started | 10 | 22 | |
| Commits / lines changed | 51 / +1203 −110 | 60 / +1357 −85 | |

Cost by role:

| Role (model) | Flat | Nested |
|---|---|---|
| Main session (Opus) | $3.56 | $0.63 |
| Spec-coordinators (Opus, 5) | – | $4.93 |
| Coordination total | $3.56 | $5.56 |
| Implementers (Sonnet) | $1.46 (5) | $1.94 (10) |
| Reviewers (Opus) | $1.66 (5) | $1.80 (7) |

Cost by token type:

| | Flat | Nested |
|---|---|---|
| Cache writes | $2.85 | $4.22 |
| Cache reads | $1.91 (11.3M tokens) | $2.51 (14.5M tokens) |
| Output | $1.92 (121k tokens) | $2.56 (157k tokens) |
| Uncached input | ~0 | ~0 |

Raw tokens per role and model:

| Run | Role | Calls | 5m writes | 1h writes | Cache reads | Output (thinking) |
|---|---|---|---|---|---|---|
| flat | main (Opus) | 68 | 0 | 161,334 | 6,689,446 | 46,533 (5,761) |
| flat | implementer (Sonnet) | 77 | 244,509 | 0 | 3,532,806 | 49,781 (2,136) |
| flat | reviewer (Opus) | 40 | 190,290 | 0 | 1,105,338 | 24,437 (10,300) |
| nested | main (Opus) | 19 | 0 | 44,119 | 940,423 | 4,680 (340) |
| nested | spec-coordinator (Opus) | 146 | 351,647 | 0 | 8,801,822 | 70,278 (10,851) |
| nested | implementer (Sonnet) | 94 | 388,895 | 0 | 3,832,548 | 58,728 (3,455) |
| nested | reviewer (Opus) | 39 | 228,123 | 0 | 914,363 | 23,645 (8,085) |

### Where nested's extra cost came from
- Every spec-coordinator starts from zero: it loads the skill, roadmap, spec and code context and writes it to the cache. Five of them wrote 352k tokens to the cache, against the flat coordinator's 161k for the whole run, and produced more output (70k vs 47k), since each re-plans for itself.
- Fixes go to fresh agents by design: 10 implementers against 5, 7 reviewers against 5. Cheap (Sonnet; about +$0.50 here), and it depends on the number of findings.
- The small main context is cheap ($0.63), but the coordination it hands off costs more than one flat coordinator.

### Scaling estimate (from this run; rough)
- Flat coordinator: context starts at ~39k and grows ~25k per slice, ~14 calls per slice. Cost ≈ $0.56 per slice + $0.034 × N² for N slices (re-reading the growing context).
- Nested coordination: ≈ $1.11 per slice.
- Break-even ≈ 16 slices, with the flat context near 440k. With a ~200k window, flat compacts after 6–7 slices, which caps its re-reading cost, so flat stays cheaper at any size.
- With Sonnet spec-coordinators (≈ $0.75 per slice), break-even would drop to ≈ 6 slices; not tested.

### Quality
- Blind pairwise review by a Fable 5.2 agent: labels A and B assigned at random, code without `tickets/`, judged against the approved roadmap and specs. A was flat, B nested. Full report: [0001-flat-coordination-review.md](0001-flat-coordination-review.md).
- Verdict: flat slightly better.

| Criterion | Flat | Nested | Better |
|---|---|---|---|
| Agreement with roadmap and specs | 4 | 4 | even |
| Quality and correctness | 4 | 3 | flat |
| Maintainability | 4 | 4 | even |
| Modularity | 4 | 3 | flat, slightly |
| Testing | 3 | 4 | nested |

- Both agree with the roadmap's Decisions log on every main point.
- Flat: more correct (its Monotony guards against floating-point error; nested's `sd === 0` shows ~9 × 10¹⁵ for seven equal decimal loads) and reuses existing code (`trainingLoadValue`).
- Nested: clearly better tests (50 new vs 32, derived values, page-level wiring) and more literal on a few spec points.
- The user's own review also found flat better.

## Related findings from the same work
- **Reusing one implementer for several tasks** instead of a fresh one per task: not worth it. A fresh implementer reads Claude Code's ~13k shared prefix from the cache and writes only ~16k of its own (≈ $0.04 on Sonnet). Reusing one adds ≈ $0.08 per extra task from re-reading its 55–65k context, loses parallel waves, and mixes contexts.
- **Sonnet reviewers** instead of Opus: dropped. Blind Sonnet reviews of two flat-run slices matched 6 of Opus's 11 findings and missed the subtle numeric and semantic ones. Details in `tickets/ideas/20261211-1427-model-choice.md`.
- **Where flat's money goes:** coordinator 53%, reviewers (Opus) 25%, implementers (Sonnet) 22%. The coordinator's cache writes use Claude Code's 1-hour lifetime (2× write price), which the skills can't change.

## Consequences
- Very long unsupervised runs will reach compaction in the coordinator. Mitigations without nesting: split a long roadmap into milestones, or run it supervised (each slice starts a fresh `/deliver` after `/clear`). `deliver` already restarts each slice from the files (roadmap, spec, log), which limits what compaction can lose.
- Revisit only if long runs show compaction errors (wrong statuses, lost findings), and then measure again, with Sonnet spec-coordinators as the first variant.
- Limits of the evidence: one run per variant, 5 slices, no compaction in either.

## Appendix: cost analysis script
Usage: `python3 runcost.py flat=<session .jsonl> nested=<session .jsonl>`. Reads the main transcript and `<session>/subagents/*.jsonl` with their `.meta.json`, counts each `requestId` once, and prints JSON per run: rows by role and model (calls, token classes, cost), start and end, compactions, main context, number of agents. Prices in `P` are $ per million tokens: input, output, cache read, 5m write, 1h write.

```python
import json,sys,glob,os,collections
# $ per MTok: input, output, cache read, write 5m, write 1h
P={"claude-opus-5-5":(4,20,0.20,5,8),"claude-sonnet-5-5":(2,10,0.10,2.5,4),
   "claude-haiku-5-5":(0.10,0.50,0.01,0.125,0.20),"claude-fable-5-2":(8,40,0.20,10,16)}
def load(path):
    reqs={};first=last=None;compacts=0;maxctx=0;lastctx=0
    for l in open(path):
        d=json.loads(l)
        if d.get("type")=="system" and "compact" in json.dumps(d.get("subtype","")).lower(): compacts+=1
        if d.get("type")!="assistant": continue
        m=d.get("message",{}); u=m.get("usage")
        if not u: continue
        rid=d.get("requestId") or d.get("uuid")
        reqs[rid]=(m.get("model"),u,d.get("timestamp"))
    return reqs,compacts
def cost(model,u):
    p=P.get(model)
    if not p: return 0.0
    cc=u.get("cache_creation") or {}
    w5=cc.get("ephemeral_5m_input_tokens",0); w1=cc.get("ephemeral_1h_input_tokens",0)
    if not cc: w5=u.get("cache_creation_input_tokens",0)
    return (u.get("input_tokens",0)*p[0]+u.get("output_tokens",0)*p[1]+u.get("cache_read_input_tokens",0)*p[2]+w5*p[3]+w1*p[4])/1e6
def run(sessdir_jsonl):
    sid=os.path.basename(sessdir_jsonl)[:-6]; base=os.path.dirname(sessdir_jsonl)
    files=[("main","main",sessdir_jsonl)]
    for f in sorted(glob.glob(f"{base}/{sid}/subagents/*.jsonl")):
        meta=json.load(open(f[:-6]+".meta.json")) if os.path.exists(f[:-6]+".meta.json") else {}
        files.append((meta.get("agentType","?"),meta.get("description",""),f))
    rows=collections.defaultdict(lambda: collections.Counter()); tsall=[]; comp=0
    mainctx=[]
    for role,desc,f in files:
        reqs,c=load(f); comp+=c
        for rid,(model,u,ts) in reqs.items():
            k=(role,model); r=rows[k]
            cc=u.get("cache_creation") or {}
            r["calls"]+=1; r["in"]+=u.get("input_tokens",0); r["out"]+=u.get("output_tokens",0)
            r["think"]+=(u.get("output_tokens_details") or {}).get("thinking_tokens",0)
            r["read"]+=u.get("cache_read_input_tokens",0)
            r["w5"]+=cc.get("ephemeral_5m_input_tokens",0) if cc else u.get("cache_creation_input_tokens",0)
            r["w1"]+=cc.get("ephemeral_1h_input_tokens",0)
            r["usd_x1e6"]+=round(cost(model,u)*1e6)
            tsall.append(ts)
            if role=="main": mainctx.append((ts,u.get("input_tokens",0)+u.get("cache_read_input_tokens",0)+u.get("cache_creation_input_tokens",0)))
        if role!="main": rows[("agents:"+role,"count")]["n"]+=1
    return rows,min(tsall),max(tsall),comp,sorted(mainctx),len(files)-1
out={}
for name,path in [(a.split("=")[0],a.split("=")[1]) for a in sys.argv[1:]]:
    rows,t0,t1,comp,ctx,nag=run(path)
    out[name]=dict(rows={f"{k[0]}|{k[1]}":dict(v) for k,v in rows.items()},start=t0,end=t1,compactions=comp,
                   main_ctx_max=max(c for _,c in ctx),main_ctx_last=ctx[-1][1],main_calls=len(ctx),agents=nag)
print(json.dumps(out,indent=1))
```
