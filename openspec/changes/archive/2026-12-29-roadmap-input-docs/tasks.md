# Tasks

## 1. Deliberations directory

- [x] 1.1 Create `deliberations/README.md` from design.md. It must say the directory is spec deliberation, not a library module and not `ova-docs/`; define the four record kinds; state that `uses` is not a build order; state that library ids are composition names, not Blood package names; cite the sources named in design.md; and state that this cut's libraries are flat. Check: `test -f deliberations/README.md && grep -q 'not a build order' deliberations/README.md && grep -q 'ova-docs' deliberations/README.md && ! grep -q deliberations/README.md -e 'Phase ' -e 'estimate' -e 'milestone'`

## 2. Libraries

- [x] 2.1 Write `deliberations/libraries.md` by copying every library and capability record from design.md. Do not add, drop, move, or re-parent a record. Do not assign an unresolved id to a library. Check: `python3 - << 'PY'
from pathlib import Path
import re, sys
design = Path("openspec/changes/roadmap-input-docs/design.md").read_text()
doc = Path("deliberations/libraries.md").read_text()
libs = re.findall(r"^### `(ova-[a-z0-9-]+)`$", design, re.M)
# capabilities are #### only inside the Libraries section
lib_body = design.split("## Libraries", 1)[1].split("## Unresolved", 1)[0]
caps = re.findall(r"^#### `([a-z0-9-]+)`$", lib_body, re.M)
unres = re.findall(r"^### `([a-z0-9-]+)`$", design.split("## Unresolved", 1)[1].split("## Exclusions", 1)[0], re.M)
missing = [i for i in libs + caps if f"`{i}`" not in doc]
leaked = [i for i in unres if f"#### `{i}`" in doc or f"### `{i}`" in doc]
bad = re.findall(r"Phase |estimate|milestone", doc)
if missing or leaked or bad or len(libs) != 11 or len(caps) != 90:
    print("missing", missing)
    print("leaked", leaked)
    print("bad", bad)
    print("counts", len(libs), len(caps))
    sys.exit(1)
print("ok", len(libs), "libraries", len(caps), "capabilities")
PY`

## 3. Unresolved owners

- [x] 3.1 Write `deliberations/unresolved.md` by copying the unresolved records from design.md. Do not assign an owner. Check: `python3 - << 'PY'
from pathlib import Path
import re, sys
design = Path("openspec/changes/roadmap-input-docs/design.md").read_text()
doc = Path("deliberations/unresolved.md").read_text()
unres = re.findall(r"^### `([a-z0-9-]+)`$", design.split("## Unresolved", 1)[1].split("## Exclusions", 1)[0], re.M)
missing = [i for i in unres if f"`{i}`" not in doc]
if missing or unres != ["dispatcher", "mailbox", "bounded-mailbox", "pipe-to"]:
    print(missing, unres)
    sys.exit(1)
print("ok", len(unres))
PY`

## 4. Exclusions

- [x] 4.1 Write `deliberations/excluded.md` by copying the exclusion records from design.md. Do not turn an exclusion into a library. Check: `python3 - << 'PY'
from pathlib import Path
import re, sys
design = Path("openspec/changes/roadmap-input-docs/design.md").read_text()
doc = Path("deliberations/excluded.md").read_text()
excl = re.findall(r"^### `([a-z0-9-]+)`$", design.split("## Exclusions", 1)[1].split("## Risks", 1)[0], re.M)
missing = [i for i in excl if f"`{i}`" not in doc]
if missing or len(excl) != 10:
    print(missing, excl)
    sys.exit(1)
print("ok", len(excl))
PY`

## 5. Placement check

- [x] 5.1 Confirm the four files exist only under `deliberations/`, and that this change did not add files under `ova-docs/`, `ova-core/`, `ova-clustering/`, or `ova-persistence/` besides the existing `.gitkeep`. Check: `test -f deliberations/README.md && test -f deliberations/libraries.md && test -f deliberations/unresolved.md && test -f deliberations/excluded.md && ! find ova-docs ova-core ova-clustering ova-persistence -type f ! -name .gitkeep | grep -q .`

## 6. GitHub project mirror

- [x] 6.1 Create one issue per library, capability, unresolved record, and exclusion on `khatam-ai/ova`, in the order in design.md. Titles are the ids. Grouping issues are titled `unresolved` and `excluded`. Set each capability's parent to its library issue, each unresolved record's parent to `unresolved`, and each exclusion's parent to `excluded`. Put statement, akka, uses, candidates, and why in the body as design.md specifies. Add every issue to organization project 1. Set Status to Todo. Put the existing `wontfix` label on exclusion issues only. Do not set Priority, Effort, Assignees, Milestone, or Reviewers. Do not add project fields, status values, or labels. Check: `python3 - << 'PY'
import json, os, subprocess, sys
repo = "khatam-ai/ova"
issues = json.loads(subprocess.check_output(["gh", "issue", "list", "--repo", repo, "--state", "open", "--limit", "200", "--json", "number,title,labels"], text=True))
titles = [i["title"] for i in issues]
need = 11 + 90 + 1 + 4 + 1 + 10
if len(issues) < need:
    print("count", len(issues), "need", need)
    sys.exit(1)
for t in ("unresolved", "excluded", "ova-core", "dispatcher", "classic-untyped-api"):
    if t not in titles:
        print("missing title", t)
        sys.exit(1)
ex = [i for i in issues if i["title"] == "classic-untyped-api"][0]
if "wontfix" not in [l["name"] for l in ex["labels"]]:
    print("exclusion missing wontfix")
    sys.exit(1)
lib = [i for i in issues if i["title"] == "ova-core"][0]
if lib["labels"]:
    print("library has labels", lib["labels"])
    sys.exit(1)
items = json.loads(subprocess.check_output(["gh", "project", "item-list", "1", "--owner", "khatam-ai", "--limit", "200", "--format", "json"], text=True))
rows = items.get("items", items)
if len(rows) < need:
    print("project items", len(rows))
    sys.exit(1)
print("ok", len(issues), "issues", len(rows), "items")
PY`

## Workflow follow-up

- Archive the change only after Review reports pass.
