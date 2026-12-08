# RLT-YOLOFS-001C — Kernel Specification–Implementation Assessment

| Field | Value |
|---|---|
| Repository | `thinkthoughts/YoloFS` |
| Branch | `rlt-yolofs-001` |
| PIN | `8848c243ba28ff91432c1da868671d6ed8910ed6` (main and `rlt-yolofs-001` identical at assessment start) |
| Prior evidence (user-reported) | Independent VPS kernel build PASS — Linux 6.8.0-138-generic, GCC 12.3.0; source preservation PASS |
| Scope | C01–C05 over `docs/staging.md`, `docs/architecture.md`, `kmod/{staging,journal,ioctl,file,inode}.c`, `kmod/yolofs.h` |
| Production code | Unchanged. This directory is the only addition. |
| Kernel module | Never built or loaded in this assessment environment. |
| AI assistance | Assessment prepared with Claude (Anthropic); disclosed per rlt-fro.now/attribution/. |

## 0. Evidence classes

Each claim carries one class:

- **SOURCE** — established by reading the pinned source; line references given.
- **EXECUTED** — a command was run here and its output is recorded in §8.
- **PREDICTED** — the runtime outcome the source implies; awaiting VPS execution.
- **PLAUSIBLE** — a reachable interleaving or environment condition; reproduction is probabilistic or needs fault injection.

## 1. Summary

| ID | Area | Finding | Class | Reproducibility | Upstream PR candidate |
|---|---|---|---|---|---|
| **F1** | C03 | `open(path, O_ACCMODE)` (access mode 3) increments `staging.fd_count` and is never decremented; snapshot/travel/restore then return `-EBUSY` for the rest of the mount | SOURCE + **EXECUTED on VPS (§12)** | Deterministic, 3 syscalls | **Primary** |
| F2 | C02/C03 | A `MAP_SHARED`+`PROT_WRITE` mapping outlives `close(fd)`; after a snapshot, stores through it mutate the snapshot-retained store inode | SOURCE + **EXECUTED on VPS (§12)** | Deterministic | Yes (needs design discussion) |
| F3 | C04/C05 | Failed TRAVEL leaves kernel gen = journal gen + 1 with no T record, contradicting "position and runtime gen never drift". The clean-base fallback itself is **specified upstream behaviour** (§13) | Gen drift PREDICTED; fallback EXECUTED and upstream-tested | Deterministic via base drift | Narrowed: gen drift + live-content question |
| F4 | C04 | SNAPSHOT discards the P-append result, reports success, and clears `dirty` | SOURCE | Needs journal write failure | Yes (one-line) |
| F5 | C04 | A short journal append leaves torn bytes; the next record merges with them | SOURCE + EXECUTED (parser consequence) | Parser: deterministic; kernel: needs ENOSPC | Yes |
| F6 | C02 | create/mkdir/symlink journal S and stamp `staging_gen` outside `staging.sem`; a concurrent snapshot can fall between them | SOURCE + PLAUSIBLE | Race | Yes (small) |

C01 (generation cardinality): the generation domain is `{0 … 65535}` with guards on every increment and on restore; no counterexample. One low-severity observation on `next_ino` (§3.4).

## 2. Specification sources

- **S-INV1** `docs/staging.md:10-20`: "No open file handles during view replacement … **enforced** in the kernel … `sbi->gen` cannot change while any staging fd is open, so the COW decision can be made once at `open()` time — the write and mmap paths are pure pass-throughs."
- **S-COW** `docs/staging.md:264-279`: COW publications "are serialized under `staging_sem` and must succeed as a unit. If any step fails (e.g., journal append), the operation fails and the previous mapping remains authoritative. Create/mkdir/symlink/unlink/rmdir/rename are already serialized by the VFS `inode_lock(dir)` and do not need `staging_sem`."
- **S-REL** `docs/staging.md:307-309`: `yolo_release`: "if file was opened for write: atomic_dec(staging_fd_count)".
- **S-GENPOS** `docs/staging.md:643-658`: "Gen = position … the kernel never skips a gen, position and runtime gen never drift."
- **S-SNAP** `docs/staging.md:780-789`: snapshot steps 1–7 (increment gen, append `P`, return gen).
- **S-TRAVEL** `docs/staging.md:914-924`, `docs/architecture.md:202-206`: travel releases pins, injects, appends `T`, returns `new_gen`.
- **S-STATE** `docs/staging.md:134-146`: field table (`gen`, `fd_count`, `dirty`, `staging_gen: u16`).

## 3. C01 — Generation cardinality

### 3.1 Inventory

| Quantity | Declaration | Width | Writers | Readers / comparisons |
|---|---|---|---|---|
| runtime gen | `yolofs.h:215` `atomic_t gen` | int (used as u16) | `ioctl.c:263` `atomic_inc_return` (snapshot); `ioctl.c:566` `atomic_set` (travel/restore); `super.c:147` init 0 | `yolofs.h:308` `is_current`; `staging.c:337`, `inode.c:70` stamp |
| inode stamp | `yolofs.h:253` `u16 staging_gen` | u16 | `yolofs.h:314-318` `yolo_stamp_staged`; `super.c:46` init 0 | `yolofs.h:308` `staging_gen >= (u16)gen` |
| snapshot ABI | `yolofs.h:83-89` `__u64 gen` (out) | u64 | `ioctl.c:271` | `user/cmd/snapshot.rs:24`, `user/cmd/run.rs:231` |
| travel ABI | `yolofs.h:92-97` `__u64 target_gen, new_gen` | u64 | `ioctl.c:661` | `user/cmd/travel.rs:30` (discarded) |
| restore ABI | `yolofs.h:107-115` `__u64 gen` | u64 | userspace `latest_gen` (`user/cmd/mount.rs:214`) | `ioctl.c:588` |
| T record | `journal.c:240-248` `char target_str[6]`, `%u` of u16 | ≤ 5 digits + NUL | `ioctl.c:646` | `user/journal/parse.rs:111-115` (`u64`) |
| P record | `journal.c:224-230` (no gen on wire) | — | `ioctl.c:264` | gen = position, `docs/staging.md:643-650` |

### 3.2 Overflow guards

| Site | Guard | Effect |
|---|---|---|
| Snapshot increment | `ioctl.c:259` `atomic_read(gen) >= U16_MAX → -EOVERFLOW` before `ioctl.c:263` | max gen after snapshot = 65535 |
| Travel increment | `ioctl.c:635` same guard before `ioctl.c:639` `new_gen = gen + 1` | max 65535 |
| Travel target | `ioctl.c:626` `target_gen > U16_MAX → -EINVAL` | T record fits `target_str[6]` |
| Restore | `ioctl.c:588` `hdr.gen > U16_MAX → -EINVAL`; `ioctl.c:593` floor≠0 requires gen≥1 | stamps `gen-1` at `ioctl.c:370` stay ≥ 0 and below gen |

### 3.3 Invariant

**INV-C01.** For every reachable state, `0 ≤ sbi->gen ≤ 65535`, and `(u16)sbi->gen == sbi->gen`. Hence `is_current(d) ⇔ staging_gen(d) ≥ gen` is evaluated on exact values, and a stamp below the live gen always forces re-COW.

**Status: holds at the PIN (SOURCE).** Every path that raises `gen` passes through one of the three guards above; `atomic_set` at `ioctl.c:566` receives a `u16`. At 65535 the session refuses further snapshots/travels with `-EOVERFLOW`; that terminal behaviour appears only in `docs/plans/done/58-journal-pre-hardening.md:139` and is a candidate one-line addition to `docs/staging.md`.

Note: INV-C01 bounds the kernel counter. Agreement between kernel gen and journal position (S-GENPOS) is a separate invariant; F3 and F4 are its counterexamples.

### 3.4 Observation — `next_ino` wrap (low severity)

`staging.c:196-198`: `ino = (u32)atomic_inc_return(&next_ino); if (ino == 0) return -ENOSPC;`. The guard rejects exactly the wrap value; the counter has already advanced, so the next call yields ino 1, whose store entry exists. `yolo_lower_create` on a positive dentry is predicted to fail with `-EEXIST` (fail-closed). Reachable only after 2³² allocations. Suggested hardening: `atomic_add_unless`-style saturation. Recorded for completeness; outside the PR priority.

## 4. C03 — Open-write-handle invariant

### 4.1 Invariant

**INV-C03.** `fd_count` equals the number of live `struct file` objects on the mount that can modify a staged inode's data, and becomes 0 only when no such object or mapping exists. Snapshot (`ioctl.c:248`), travel (`ioctl.c:631`) and restore (`ioctl.c:562`) test `fd_count > 0` under `staging.sem` write.

### 4.2 Locking and lifetime (SOURCE)

| Step | Location | Predicate | Lock |
|---|---|---|---|
| Increment, fast path | `file.c:75-79` | `f_flags & (O_WRONLY\|O_RDWR)` (`file.c:70`) | `staging.sem` read |
| Increment, slow path | `file.c:86-98` | same | `staging.sem` write |
| Rollback on open error | `file.c:48`, `file.c:55`, `file.c:101` | — | none needed (atomic) |
| Decrement | `file.c:254-255` | **`file->f_mode & FMODE_WRITE`** | none |
| Gate | `ioctl.c:248`, `562`, `631` | `fd_count > 0` | `staging.sem` write |

The increment predicate reads `f_flags`; the decrement predicate reads `f_mode`. They agree for access modes 0, 1, 2 and disagree for access mode 3.

### 4.3 F1 — access-mode-3 counter leak (PRIMARY)

**Specification.** S-INV1, S-REL.

**Mechanism.** Linux reserves access mode 3 (`O_ACCMODE`): the kernel checks read and write permission and returns an fd carrying neither `FMODE_READ` nor `FMODE_WRITE` (`open(2)`, "File access mode"; `OPEN_FMODE(3) == 0`). `->open` runs normally.

- `file.c:70`: `3 & (O_WRONLY|O_RDWR) == 3` → staged path.
- `file.c:76-79` (current inode) or `file.c:95-96` (COW): `fd_count++`; the COW branch also journals an `S` record and allocates a store inode.
- `file.c:254`: `FMODE_WRITE` clear → no decrement.

**Counterexample (PREDICTED, deterministic).**

```
write  <mnt>/hello.txt "modified\n"        # staged at gen 0, current
fd = open(<mnt>/hello.txt, O_ACCMODE)      # fd_count 0 → 1
close(fd)                                  # fd_count stays 1
yolo snapshot after-close                  # -EBUSY; likewise travel, abort, commit (RESTORE)
```

The condition persists until unmount (`super.c` re-initialises the counter at mount, `super.c:148`). Any process inside the mount with write permission on one file can trigger it; `yolo_open_op` (`file.c:110-115`) classifies the open as a write, so with gating enabled the rule for that file applies.

**EXECUTED support.** Mode-3 open semantics on the assessment host kernel (6.18, plain file in `/tmp`, outside yolofs): `open` succeeds, `read`/`write` both return `EBADF` (§8.3). Confirmation on the 6.8.0-138 VPS kernel through the yolofs mount is pending.

**Secondary effect.** On a non-current inode, a mode-3 open performs a full COW and journals `S` for an fd that cannot write.

**Existing coverage.** `tests/cli/test_ioctl_errors.rs:7-31` (`snapshot_rejects_while_staging_fd_open`) and its abort/travel/commit siblings exercise `O_WRONLY` hold/close only. No test opens with access mode 3.

**Proposed minimal regression test** (`regression-probes.patch`, `tests/internals/test_rlt_yolofs_001c.rs::accmode3_open_close_leaves_snapshot_available`): write, `libc::open(path, O_ACCMODE)`, `close`, then `yolo snapshot` must succeed. Predicted to fail at the PIN with "Device or resource busy".

**Minimal fix direction (for the upstream PR, unimplemented here).** Make increment and decrement read the same fact. Two equivalent options:
1. Gate the staged-write path on `file->f_mode & FMODE_WRITE` (set by `do_dentry_open` before `->open`), so mode 3 takes the read path; or
2. Record `fi->counted = true` in `yolo_file_info` when incrementing and decrement on that flag in `yolo_release`.
Option 2 makes the counter self-balancing for any future predicate change; option 1 additionally removes the spurious COW. Per `AGENTS.md`, the PR order is: `docs/staging.md` S-REL wording → failing test → fix → `make test` → five-way review.

### 4.4 F2 — writable shared mapping outlives the counted fd

**Specification.** S-INV1 (mmap described as a pure pass-through made safe by the fd invariant); INV-C02 below.

**Mechanism (SOURCE).** `file.c:220-240`: `yolo_mmap` installs the lower (store) file as `vma->vm_file` and drops the yolofs file reference (`file.c:239`). After `close(fd)`, `yolo_release` runs (`file.c:246-262`), `fd_count` returns to 0, and the VMA keeps a writable shared mapping of the store inode's page cache.

**Counterexample (PREDICTED, deterministic).**

```
write <mnt>/hello.txt "v1\n"                 # store ino k, stamped gen 0
fd = open(rw); p = mmap(3, RW, MAP_SHARED, fd); close(fd)   # fd_count 0
yolo snapshot s1                             # succeeds: gen 1, P sealed with ino k = "v1\n"
p[0] = 'X'; msync                            # ino k = "X1\n"; no S record
yolo travel 1 → <mnt>/hello.txt reads "X1\n" # snapshot 1 content changed
```

The same mapping also survives TRAVEL and RESTORE (abort/commit), continuing to write ino k after it leaves the live view.

**Existing coverage.** No test in `tests/` uses `mmap` (`grep -rn mmap tests/` returns no hits).

**Proposed test.** `shared_writable_mapping_cannot_mutate_snapshot_content`: accepts either remedy — snapshot refuses while the mapping exists, or the snapshot-retained inode keeps `"v1\n"`.

**Fix direction.** Count writable shared mappings as staging writers (e.g. retain the yolofs file for `VM_SHARED|VM_MAYWRITE` VMAs so release happens at unmap, or check `mapping_writably_mapped()` on staged inodes in the gate). Requires maintainer design input; listed second for that reason.

## 5. C02 — Snapshot preservation

### 5.1 Invariant

**INV-C02.** Let `P_g` be a journal P marker and `k` any store ino reachable in the tree at `P_g`. From the moment `P_g` is appended, the bytes of `.yolofs/inodes/<k/100>/<k>` stay constant.

**Sufficient conditions in the design (SOURCE).**
1. Every data write reaches a store inode through a yolofs fd counted in `fd_count` (S-INV1).
2. Snapshot raises `gen` only while `fd_count == 0` under `staging.sem` write (`ioctl.c:247-265`).
3. Every new write fd on an inode stamped `< gen` re-COWs into a fresh ino (`file.c:76`, `staging.c:287-356`); `do_cow` runs under `staging.sem` write.
4. Every stamp equals the gen in force when the corresponding S record became visible relative to P.
5. Remount stamps snapshot-retained inos one gen behind (`ioctl.c:369-371`, guarded by `ioctl.c:593`), covered by `tests/internals/test_snapshot.rs:250-320`.

INV-C02 holds whenever 1–4 hold. F1 breaks nothing here (it over-counts). F2 breaks condition 1. F6 breaks condition 4.

### 5.2 F6 — create-path stamp outside `staging.sem`

**Specification.** S-COW states the directory lock suffices for create/mkdir/symlink.

**Mechanism (SOURCE).** `inode.c:35-72` (`yolo_stage_inode`): journal `S` at `inode.c:55`, then interpose (`inode.c:65`), pin (`inode.c:69`), and stamp with `atomic_read(&gen)` at `inode.c:70`, holding only the parent `i_rwsem`. Snapshot holds only `staging.sem` (`ioctl.c:247`). `fd_count` is still 0 between `->create` and `->open` of an `O_CREAT` open.

**Interleaving (PLAUSIBLE).**

```
A: create x   — journal S(x, k)                        [journal: … S]
B: snapshot   — fd_count 0, gen g→g+1, append P        [journal: … S P]
A:            — stamp staging_gen = g+1                 (reads new gen)
A: open(x, O_WRONLY) fast path — is_current → write in place into k
```

`P_{g+1}` retains ino k as an empty file; the write changes it without a new S. The mirror interleaving with TRAVEL publishes a pinned STAGED dentry into the injected view whose S record precedes the T record (kernel view ⊄ journal view). Window width is interpose + pin; reproduction needs a concurrent snapshot from outside the mount during agent file creation.

**Existing coverage.** `tests/fs/test_concurrent.rs` (writes, reads, create+readdir) runs no snapshot concurrently.

**Proposed test.** A bounded stress loop: thread A creates `f{i}` with `O_CREAT|O_WRONLY` and writes `"w"`; thread B loops `yolo snapshot --if-changed`; afterwards, for every P marker, every ino in its tree with an S record preceding it must have its recorded content (empty for a create sealed before its write). Probabilistic; suitable as a soak test rather than a CI gate.

**Fix direction.** Hold `staging.sem` for read across `yolo_journal_stage` … `yolo_stamp_staged` in `yolo_stage_inode` (snapshot/travel already take it for write; the open fast path already takes it for read), and update S-COW accordingly.

### 5.3 Metadata scope note

`docs/staging.md:538-543`: setattr propagates mode/owner/times to the lower file "staged inode if COW'd" with no COW. A `chmod` after a snapshot therefore changes the metadata of a snapshot-retained store inode. This is documented behaviour; INV-C02 above is scoped to file bytes. Whether snapshots promise metadata preservation is a specification question for maintainers.

## 6. C04 — Journal publication atomicity

### 6.1 Invariant

**INV-C04.** At every quiescent point, (a) the tree userspace derives from the journal equals the kernel's published overlay view, and (b) the journal's marker count equals the kernel's `gen` (S-GENPOS). Each mutation appends its record before publishing (S-COW), so an append failure leaves both sides unchanged.

### 6.2 Correspondence table (SOURCE)

| Operation | Append | Publish | Order | Append-failure outcome |
|---|---|---|---|---|
| COW / re-COW | `staging.c:324` | `staging.c:335-343` | append → publish | fails open, mapping unchanged ✔ |
| create/mkdir/symlink | `inode.c:55` | `inode.c:65-70` | append → publish | fails op ✔ (interpose ENOMEM leaves phantom S, documented `docs/staging.md:362-368`) |
| unlink/rmdir | `inode.c:129` | `inode.c:136-137` | append → publish | fails op ✔ |
| rename | `inode.c:177` | `inode.c:186-193` | append → publish | fails op ✔ |
| **snapshot** | `ioctl.c:264` | `ioctl.c:263` gen++, `ioctl.c:265` dirty=false | **publish → append, result discarded** | **F4** |
| **travel** | `ioctl.c:646` | `ioctl.c:566-568` | **publish → append** | **F3** |
| G / C notes | `perm.c`, `ioctl.c:154` | — | observational | n/a |

### 6.3 F4 — snapshot discards the P-append result

`ioctl.c:264`: `yolo_journal_snapshot(sbi, name_buf);` — return value unused. On failure (`-EIO` from a NULL `journal_file`, `journal.c:63-64`; `-ENOSPC`; short write `journal.c:93-94`) the ioctl still: raises gen, clears `dirty` (`ioctl.c:265`), returns success with `gen`.

Consequences (PREDICTED): (i) the CLI prints `snapshot g+1`, which addresses no marker; (ii) INV-C04(b) breaks — kernel gen exceeds journal position by one; (iii) with `dirty` cleared, the next `yolo run` auto-snapshot (`YOLO_SNAPSHOT_IF_CHANGED`, `user/cmd/run.rs:231`) is skipped, so the segment's changes stay unsealed by any marker.

**Coverage.** None (no fault-injection harness in `tests/`).
**Proposed test.** Kernel-level: needs journal write failure (e.g. session storage on a size-limited filesystem filled before the snapshot). Minimal fix: append first; on error return it before touching `gen` and `dirty` (matches S-COW ordering).

### 6.4 F3 — failed travel leaves view and gen out of correspondence

`ioctl.c:555-576` `yolo_set_view_locked`: quiesce (drop all pins), `atomic_set(gen, new_gen)` (`ioctl.c:566`), inject; on inject failure, quiesce again (`ioctl.c:569-574`) — the mount falls back to the clean base. `ioctl.c:643-653`: on any error no T is written and gen keeps `new_gen` (deliberate, comment `ioctl.c:647-651`). A T-append failure after a successful inject (`ioctl.c:645-646`) leaves the injected view live with error returned.

**Counterexample (PREDICTED, deterministic).**

```
mv <mnt>/multi.txt <mnt>/moved.txt     # R; tree: moved.txt → redirect b:<base>/multi.txt
yolo snapshot s1                        # gen 1
write <mnt>/hello.txt "live\n"          # S in live segment
rm <base>/multi.txt                     # base drift (outside the mount)
yolo travel 1                           # inject: kern_path ENOENT (ioctl.c:395-397) → quiesce to base
cat <mnt>/hello.txt                     # "base content\n" — journal view says "live\n"
yolo snapshot s2                        # prints "snapshot 3"; journal position is 2
```

A write to `hello.txt` after the failed travel COWs from base and appends `S(hello.txt, m, b:…)`, which supersedes ino k in the journal's live segment; the `"live\n"` content then sits in no reachable marker.

**Coverage (corrected, §13).** `tests/cli/test_travel.rs:1151-1191` `failed_travel_injection_falls_back_to_clean_base` exercises exactly this inject failure and asserts the clean-base fallback plus a working `abort`. The gen-drift consequence and post-failure writes have no coverage.
**Proposed test.** `failed_travel_keeps_view_and_gen_aligned_with_journal` (in the patch).
**Fix direction.** Restore the pre-travel view on inject failure (re-inject the journal's current tree, or validate all redirects/inos before quiescing), and append T before publishing; keep gen monotone (the existing icache rationale) while making the journal record the bump, or document the drift and have the CLI resynchronise via RESTORE after a failed travel.

### 6.5 F5 — torn append bytes merge with the next record

`journal.c:88-94`: `kernel_write` with `O_APPEND`; on a short write the function returns `-EIO` and leaves the partial bytes. The caller fails the operation (correct for state), but the next successful record is appended directly after the fragment. `user/journal/parse.rs:64-136` splits on `\n` then `\0`.

**EXECUTED (userspace parser, §8.2):**

| Journal bytes | Parsed records |
|---|---|
| `S\0/pa\0` + `S\0/b\0003\0a\n` | **0** — the complete, published S for `/b` is dropped |
| `P\0na\0` + `S\0/b\0003\0a\n` | **1** — a phantom `Snapshot{name:"na"}`; the S is dropped |

The first row is a published mount change absent from the journal (violates INV-C04a); the second adds a marker the kernel never counted (violates INV-C04b).

**Coverage.** `parse.rs` tests cover too-few-field records (`parse.rs:256-315`); none cover a torn prefix concatenated with a valid record.
**Fix direction.** On short write, truncate the journal back to the pre-append size (`vfs_truncate` to the saved `i_size`) under `staging.sem`, or write a record terminator before returning the error; optionally have the parser resynchronise on tag boundaries.

## 7. C05 — Restore and travel: cleanup and stamping

| Property | Evidence | Result |
|---|---|---|
| Restore gen validation | `ioctl.c:588`, `593` | holds (SOURCE) |
| Restore stamping by `cow_ino_floor` | `ioctl.c:369-371`; tests `test_snapshot.rs:250-320` | holds; covered |
| Restore failure at mount | `ioctl.c:597-604` sets gen before inject, leaves `dirty`/`next_ino` unchanged on error; CLI unmounts on any restore error (`user/cmd/mount.rs:159-166`) | consistent: the failed view is discarded with the mount |
| Abort/commit restore (empty tree) | `user/cmd/abort.rs:14-19` | inject of an empty tree has only `-EBUSY`/`-EFAULT`/`-ENOMEM` failure modes, all before or without partial injection |
| Travel stamping | floor 0 → all injected at `new_gen` (`ioctl.c:641-644`); `test_travel.rs:183-256` | holds; covered |
| Travel failure cleanup | `ioctl.c:569-574`, `643-653` | **F3** |
| Travel/restore vs in-flight create | `inode.c:55-70` vs `ioctl.c:565` | **F6** (mirror interleaving) |
| Travel/restore vs live writable mapping | `file.c:220-240` | **F2** |

## 8. Execution record

All commands run in the assessment workspace (Linux 6.18 host, rustc/cargo 1.97.0) on a scratch copy of the PIN. No kernel module was built or loaded; no e2e test was executed.

### 8.1 Baseline unit tests (PIN, unmodified)

```
cargo test --release --lib
test result: ok. 295 passed; 0 failed; 0 ignored
```

### 8.2 Parser probe (patch applied to scratch copy)

```
cargo test --release --lib rlt_yolofs_001c_probe
test journal::parse::rlt_yolofs_001c_probe::torn_stage_prefix_drops_next_complete_record ... ok
test journal::parse::rlt_yolofs_001c_probe::torn_snapshot_prefix_absorbs_next_record ... ok
test result: ok. 2 passed; 0 failed
cargo test --release --lib   → 297 passed; 0 failed
```

These probes assert the **current** parser behaviour (they document F5's consequence); they pass at the PIN by design.

### 8.3 Access-mode-3 semantics (host kernel, plain file)

```
os.open('/tmp/acc3.txt', 3) → fd 3
os.read  → [Errno 9] Bad file descriptor
os.write → [Errno 9] Bad file descriptor
```

### 8.4 E2E regression probes — compiled only

```
cargo test --release --test e2e --no-run
Finished `release` profile … Executable tests/e2e.rs
```

The three e2e probes (F1, F2, F3) **compile**; they have **not been run**. Each is predicted to fail at the PIN.

## 9. Artifacts

| File | Purpose |
|---|---|
| `rlt/RLT-YOLOFS-001C/ASSESSMENT.md` | this document |
| `rlt/RLT-YOLOFS-001C/regression-probes.patch` | tests-only patch (unapplied); adds `tests/internals/test_rlt_yolofs_001c.rs`, registers it in `tests/internals/mod.rs`, adds parser probes to `user/journal/parse.rs`. `git apply --check` clean against the PIN. sha256 `52396fc075be691587d68e6b3efa17d4db8b5a160270ad09660539db41497e3d` |

## 10. VPS replay procedure

On the 6.8.0-138 VPS, in a disposable checkout at the PIN:

```
git apply rlt/RLT-YOLOFS-001C/regression-probes.patch
make test-unit                                     # expect 297 passed
make install                                       # builds + installs yolofs.ko and the CLI
sudo sysctl -w kernel.dmesg_restrict=0
yolo reload                                        # loads the module — VPS only
cargo test --release --test e2e -- --test-threads=1 rlt_yolofs_001c
yolo unload
```

This step loads the module on the VPS; it is the first point at which the PREDICTED claims become executable evidence.

Expected at the PIN: `accmode3_open_close_leaves_snapshot_available` FAIL (EBUSY), `shared_writable_mapping_cannot_mutate_snapshot_content` FAIL (inode reads `X1`), `failed_travel_keeps_view_and_gen_aligned_with_journal` FAIL (reads `base content`). Any other outcome refutes or narrows the corresponding PREDICTED claim and should be recorded here.

## 11. Recommended upstream sequence

1. **F1** — one PR, separate branch from `main` at the PIN: `docs/staging.md` (S-REL predicate) → `accmode3_open_close_leaves_snapshot_available` → fix in `kmod/file.c` → `make test` → AGENTS.md five-way review. Smallest, deterministic, single-file kernel change.
2. **F4** — one-line ordering fix in `ioctl.c` with S-SNAP doc update; test requires a fault-injection fixture.
3. **F3 / F5** — journal–view correspondence; benefit from a shared design note (plan under `docs/plans/`).
4. **F2, F6** — need maintainer input on mmap accounting and create-path locking cost.

RLT infrastructure stays on `rlt-yolofs-001`; upstream branches carry only docs, tests and kernel changes.

## 12. VPS replay record — 2026-12-08

Performed by Dan Hawkley on `srv838187`; output relayed to the assessor.

| Item | Value |
|---|---|
| Kernel | `6.8.0-138-generic` |
| Checkout | `rlt-yolofs-001` fast-forwarded `8848c24..18d63d0`; HEAD `18d63d0b8f9cea3f2acb78748191ab6c00fb8c25` |
| Working tree before patch | `git status --short` empty |
| Patch sha256 | `52396fc075be691587d68e6b3efa17d4db8b5a160270ad09660539db41497e3d` (matches §9) |
| `make test-unit` | `297 passed; 0 failed` (incl. both `rlt_yolofs_001c_probe` parser tests) |
| Module | built for 6.8.0-138-generic, installed to `/lib/modules/6.8.0-138-generic/extra/yolofs.ko`, loaded by `yolo reload`, unloaded by `yolo unload` |
| E2E filter `rlt_yolofs_001c` | `running 3 tests` → `0 passed; 3 failed; 586 filtered out` |

Observed failures (each matches the §10 prediction):

| Probe | Panic site | Observed |
|---|---|---|
| `accmode3_open_close_leaves_snapshot_available` | `test_rlt_yolofs_001c.rs:37` | `yolo: ioctl SNAPSHOT: EBUSY: Device or resource busy` |
| `failed_travel_keeps_view_and_gen_aligned_with_journal` | `test_rlt_yolofs_001c.rs:108` | `left: "base content\n"` / `right: "live\n"` |
| `shared_writable_mapping_cannot_mutate_snapshot_content` | `test_rlt_yolofs_001c.rs:80` | `snapshot-retained inode 1 mutated through a mapping`, `left: "X1\n"` / `right: "v1\n"` |

Evidence-class updates:

- **F1** — CONFIRMED on the target kernel. An access-mode-3 open/close leaves `fd_count` raised; the subsequent snapshot returns `-EBUSY`.
- **F2** — CONFIRMED. The snapshot succeeded while a writable shared mapping existed, and a store through it changed snapshot-retained store inode 1 from `v1` to `X1`.
- **F3** — view divergence CONFIRMED: after the failed travel the mount shows base content while the journal's live view holds `live`. The gen-drift assertion sits after the panic site and stays PREDICTED; a separate probe isolating it is a candidate follow-up.
- F4, F5 (kernel side), F6 — unchanged (SOURCE / PLAUSIBLE); this replay exercised none of them.

Notes: `make install` runs `cargo fmt` and `cargo clippy --fix --allow-dirty` on the checkout (Makefile); the pre-patch `git status` was clean, and the probes compiled from the patched tree as recorded. Cargo reported one manifest warning (`unused dependency tempfile`), unrelated to this assessment.

## 13. Correction — F3 scope (2026-12-08)

The F1 full-suite run on the VPS listed `cli::test_travel::failed_travel_injection_falls_back_to_clean_base ... ok`. That upstream test (`tests/cli/test_travel.rs:1151-1191`) builds the same base-drift scenario as probe F3 and **asserts** that a failed travel leaves the clean base view, drops entries injected before the failure, and keeps `abort` working. The fallback is therefore specified upstream behaviour, matching the code comment at `kmod/ioctl.c:570-572`.

Consequences for this assessment:

- §6.4's coverage statement ("No test exercises an inject failure") was wrong; corrected above. The assessor's earlier search used the term `drift`, which matched that file, and the match went unread.
- The F3 probe's first assertion (`mount shows "live"` after a failed travel) tests against the upstream specification. Its observed failure confirms the specified fallback, and is withdrawn as evidence of a defect.
- What remains of F3:
  1. **Gen drift (PREDICTED).** After the failed travel the kernel gen exceeds the journal's marker count by one, contradicting `docs/staging.md:657-658`. A dedicated probe should assert this alone: failed travel → `yolo snapshot s2` → printed gen equals the journal position.
  2. **Live-segment content after fallback (question for maintainers).** The upstream test ends with `abort`. A user who instead keeps writing in the base view supersedes the unsnapshotted live edits in the journal. Whether the intended recovery path is "abort or travel again" is a documentation question, framed as such for upstream.
- F1 and F2 stand unchanged.

## 14. F1 upstream candidate — branch `fix/fd-count-accmode3` (2026-12-08)

Branch from `main` at `8848c24`; commit `7b3fcf8`. Changes: `docs/staging.md` (fd_count row, `yolo_release` pseudocode), `kmod/yolofs.h` (`bool counted` in `yolo_file_info`), `kmod/file.c` (open records the counted state; release decrements on that record), `tests/cli/test_ioctl_errors.rs` (`snapshot_succeeds_after_accmode3_open_close`). No RLT files on the branch.

VPS evidence (Dan Hawkley, `srv838187`, 6.8.0-138-generic, fresh clone at `7b3fcf8`):

| Gate | Procedure | Result |
|---|---|---|
| Failing test before fix | branch tests + `kmod/` and `docs/` restored to `8848c24`; module rebuilt and loaded | `snapshot_succeeds_after_accmode3_open_close ... FAILED` — `ioctl SNAPSHOT: EBUSY` |
| Fix builds | `kmod/` and `docs/` back to `7b3fcf8`, `git status --short` empty; `make test` | `yolofs.ko` built, all ten objects compiled, MODPOST and link clean |
| Full suite with fix | `make test` | unit `295 passed`; e2e `587 passed; 0 failed` (new test included) |

Environment note: the kbuild reported "the compiler differs from the one used to build the kernel" (`x86_64-linux-gnu-gcc-12` vs `gcc-12`, both 12.3.0-1ubuntu1~22.04.3) — same version, different driver name.

### 14.1 AGENTS.md five-way review of `7b3fcf8` (parallel sub-agents)

| Reviewer | Result | Disposition |
|---|---|---|
| Bugs & correctness | No blockers; every fd_count increment/decrement pair balances on all paths, including VFS failures after `->open` | — |
| Code quality | Should-fix: replace `bool *counted` out-parameter with one assignment in `yolo_open` via a shared predicate; should-fix: test should also assert EBUSY while the mode-3 fd is open | Applied in `80af366` |
| Doc consistency | Should-fix: `staging.md` still said the file struct carries zero staging fields (lines 123-125, 162-171); nits on invariant 1, pseudocode, `yolofs.h` fd_count comment, `file.c:27` comment | Applied in `80af366` |
| Missing tests | Should-add: base-file slow COW path (busy while open, success after close); stale-inode re-COW followed by travel. Optional: `O_TRUNC` + abort | Should-adds applied in `80af366`; optional deferred |
| Plan adherence | No active plan covers this area; bug fix, gates met; existing tests unmodified | — |

`80af366` status: `cargo fmt --check` clean; e2e test crate compiles; no new clippy findings in `tests/cli/test_ioctl_errors.rs`.

VPS run of `80af366` (`make test`, 6.8.0-138-generic, relayed by Dan Hawkley 2026-12-08): unit `295 passed`; e2e `589 passed; 0 failed` (587 prior + 2 new), including `snapshot_succeeds_after_accmode3_open_close`, `snapshot_succeeds_after_accmode3_open_close_base_file`, `travel_succeeds_after_accmode3_open_close_stale_inode`. F1 candidate ready for upstream submission.
