# Tasks

## 1. Contract doc

- [x] 1.1 Read `agent/standards/docs.md` at the start. It states that a capability doc is one new file under `ova-docs/` and that the allowlist names that file. It states no other rule. Do not invent one. Write `ova-docs/actor-ref.md` from `design.md`, using the names `ActorRef` and `tell`, and include these phrases exactly: "typed by the message type", "yields no reply", "another type is not a message", "does not touch the mailbox", "not a path", "valid only during", "after termination is not specified", "do not implement it", "not operations of the reference". Do not state a package name or a file layout. Do not use the words enqueue or dequeue. Do not edit `allow.txt` or `agent/standards/docs.md`. Check: `test -f ova-docs/actor-ref.md && grep -F -q 'typed by the message type' ova-docs/actor-ref.md && grep -F -q 'yields no reply' ova-docs/actor-ref.md && grep -F -q 'another type is not a message' ova-docs/actor-ref.md && grep -F -q 'does not touch the mailbox' ova-docs/actor-ref.md && grep -F -q 'not a path' ova-docs/actor-ref.md && grep -F -q 'valid only during' ova-docs/actor-ref.md && grep -F -q 'after termination is not specified' ova-docs/actor-ref.md && grep -F -q 'do not implement it' ova-docs/actor-ref.md && grep -F -q 'not operations of the reference' ova-docs/actor-ref.md && grep -F -q 'ActorRef' ova-docs/actor-ref.md && grep -F -q 'tell' ova-docs/actor-ref.md && ! grep -E -q 'enqueue|dequeue' ova-docs/actor-ref.md && ! find ova-docs -type f ! -name .gitkeep ! -name actor-ref.md | grep -q . && git diff --exit-code -- agent/standards/docs.md`

## 2. Example program

- [x] 2.1 Read `agent/standards/examples.md` at the start. It states that an example program lives in the sibling `<library>-examples/` directory and that it builds alone. It states no package name and no file name. Do not invent those. Add one child directory named `actor-ref` under `ova-core-examples/` so `agent/build/verify --print-plan` lists `program: actor-ref` as its own program, and keep that directory with a `.gitkeep`, the marker the empty library directories already use. Do not add `package.blood`, a namespace, or a library dependency. Do not edit `allow.txt` or `agent/standards/examples.md`. Check: `test -f ova-core-examples/actor-ref/.gitkeep && ! find ova-core-examples/actor-ref -name package.blood | grep -q . && agent/build/verify --print-plan | grep -qx 'program: actor-ref' && agent/build/verify --print-plan | grep -qx 'depends: none' && git diff --exit-code -- agent/standards/examples.md`

## 3. Library source

- [x] 3.1 Read `agent/standards/code.md` at the start. That file states no rule. Do not invent a package name, a namespace, a file name, or a directory layout. Do not add a source file or a package manifest under `ova-core/`. Do not add a mailbox, a queue, spawn, a path, or a delivery policy. Do not edit `allow.txt` or `agent/standards/code.md`. Check: `! find ova-core -type f ! -name .gitkeep | grep -q . && ! find ova-core -name package.blood | grep -q . && git diff --exit-code -- agent/standards/code.md`

## Workflow follow-up

- Archive this change only after Review passes.
- Do not start another capability from that archive.
