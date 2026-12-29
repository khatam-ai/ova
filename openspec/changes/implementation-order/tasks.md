# Tasks

## 1. Parent order

- [x] 1.1 Move the thirteen parent issues on organization project 1 into the parent order in design.md, using `updateProjectV2ItemPosition`. Do not create, close, retitle, or relabel any issue. Do not set Status, Priority, Effort, Assignees, or Milestone. Check: `python3 - << 'PY'
import json, subprocess, sys
q = """
query {
  organization(login: \\"khatam-ai\\") {
    projectV2(number: 1) {
      items(first: 200) {
        nodes {
          content {
            ... on Issue { title parent { title } }
          }
        }
      }
    }
  }
}
"""
raw = subprocess.check_output(["gh", "api", "graphql", "--input", "-"], input=json.dumps({"query": q}), text=True)
data = json.loads(raw)["data"]["organization"]["projectV2"]["items"]["nodes"]
parents = []
for n in data:
    issue = n.get("content") or {}
    if issue.get("parent") is None and issue.get("title"):
        parents.append(issue["title"])
want = ["ova-core", "ova-persistence", "ova-stream", "ova-clustering", "ova-projection", "ova-http", "ova-connectors", "ova-management", "ova-telemetry", "ova-workflow", "unresolved", "excluded", "ova-docs"]
if parents != want:
    print("got", parents)
    sys.exit(1)
print("ok", len(parents))
PY`

## 2. Child order

- [x] 2.1 Move each child issue to the sibling order in design.md, parent by parent, using `updateProjectV2ItemPosition`. Same non-edits as task 1.1. The `ova-projection` order is `offset-store` then `projections`. Check: `python3 - << 'PY'
import json, subprocess, sys
q = """
query {
  organization(login: \\"khatam-ai\\") {
    projectV2(number: 1) {
      items(first: 200) {
        nodes {
          content {
            ... on Issue { title parent { title } }
          }
        }
      }
    }
  }
}
"""
raw = subprocess.check_output(["gh", "api", "graphql", "--input", "-"], input=json.dumps({"query": q}), text=True)
nodes = json.loads(raw)["data"]["organization"]["projectV2"]["items"]["nodes"]
groups = {}
for n in nodes:
    issue = n.get("content") or {}
    parent = (issue.get("parent") or {}).get("title")
    if parent:
        groups.setdefault(parent, []).append(issue["title"])
want = {
    "ova-core": "actor-ref actor-path actor-address location-transparency receptionist actor-selection spawn stop watch lifecycle-signals actor-system coordinated-shutdown tell ask typed-protocol message-adapter stash dead-letters delivery-contract supervision backoff-restart isolation timers test-time-control behavior-switch routers local-event-stream circuit-breaker priority-mailbox serialization schema-evolution config logging actor-testkit".split(),
    "ova-persistence": "journal-spi event-sourcing snapshots durable-state persistence-query event-tags event-retention replicated-event-sourcing reference-journal durable-reminders reliable-delivery persistence-testkit".split(),
    "ova-stream": "streams stream-graphs actor-stream-interop stream-io stream-refs stream-testkit".split(),
    "ova-clustering": "remote-transport remote-deploy node-security membership failure-detector split-brain-resolution cluster-roles discovery graceful-leave cluster-client rolling-upgrade multi-dc sharding shard-allocation remember-entities sharded-daemon resource-aware-placement cluster-pubsub distributed-data leases singleton passivation multi-node-testkit".split(),
    "ova-projection": ["offset-store", "projections"],
    "ova-http": "http-server http-client marshalling websockets".split(),
    "ova-management": "cluster-bootstrap health diagnostics".split(),
    "ova-telemetry": "metrics tracing dashboard".split(),
    "ova-connectors": "connector-spi first-connector".split(),
    "ova-workflow": ["workflows"],
    "unresolved": "dispatcher mailbox bounded-mailbox pipe-to".split(),
    "excluded": "classic-untyped-api virtual-actors language-bindings java-serialization osgi connector-catalog grpc-adapter distributed-transactions selective-receive paid-telemetry".split(),
}
for parent, seq in want.items():
    if groups.get(parent) != seq:
        print(parent)
        print(" got", groups.get(parent))
        print(" want", seq)
        sys.exit(1)
print("ok", sum(len(v) for v in want.values()))
PY`

## 3. View

- [x] 3.1 If **OvaProject Default View** sorts by a field, clear that sort so item position is the visible order. Leave group-by as Parent issue. Do not add a field. Check: `gh api graphql -f query='query { organization(login: \"khatam-ai\") { projectV2(number: 1) { views(first: 5) { nodes { name groupByFields(first: 3) { nodes { ... on ProjectV2Field { name } } } sortByFields(first: 3) { nodes { direction } } } } } } }' | python3 -c 'import json,sys; d=json.load(sys.stdin); v=[n for n in d["data"]["organization"]["projectV2"]["views"]["nodes"] if n["name"]=="OvaProject Default View"][0]; g=[x.get("name") for x in v["groupByFields"]["nodes"]]; assert g==["Parent issue"], g; assert v["sortByFields"]["nodes"]==[], v["sortByFields"]; print("ok")'`

## Workflow follow-up

- Archive the change only after Review reports pass.
