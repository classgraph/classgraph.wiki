# Memory mapping benchmark

ClassGraph can read jarfiles through `FileChannel#map` rather than through positioned `FileChannel#read` calls.
Which one it uses is not configurable: **ClassGraph memory-maps on Windows, and reads through the file channel
everywhere else.** This page records the measurements behind that decision, so that anyone who wants to
challenge it knows exactly what to measure. The JDK version
does not change *whether* a file is mapped, only how the mapping is released afterward, which is covered under
[releasing a mapping](#releasing-a-mapping).

The benchmark sources named below are in the
[`benchmark` directory](https://github.com/classgraph/classgraph/tree/main/benchmark) of the ClassGraph
repository.

## How the numbers were produced

`benchmark/Bench.java` runs paired scans: within each pair it scans the whole corpus once with mapping off and
once with mapping on, swapping which arm goes first on alternate pairs so that neither arm always pays the
warm-up cost. The first third of the pairs is discarded as JIT warm-up, and the median of the rest is reported.
Every scan reads class, field, method and annotation info, ignoring visibility modifiers, and is followed by `getAllClasses()`.

Three workloads, all built from the same Maven dependency set:

| Workload | Contents | Point of it |
|---|---|---|
| `corpus` | 144 jars, 122 MB, 61555 classes | An ordinary application classpath |
| `mixed`  | 280 jars, 172 MB, 61555 classes | The same jars plus their source jars, so only about a third of the bytes are classfiles, as on a real classpath full of resources |
| `huge`   | 1 jar, 59 MB (`kotlin-compiler-embeddable`) | One very large jar, where mapping has the least per-file overhead to amortize |

Two page-cache states. **Warm** means the corpus was just read, so it is all in the page cache. **Cold** means
the corpus was evicted first -- with `posix_fadvise(POSIX_FADV_DONTNEED)` per file on Linux, and with `purge` on
macOS. Windows has no equivalent that does not need a third-party tool, so Windows is measured warm only.

The cross-platform numbers come from GitHub Actions runners (`ubuntu-latest`, `windows-latest`, `macos-latest`)
on Zulu JDK 17 and JDK 25. JDK 17 maps and unmaps through the cleaner; JDK 22 and above map and unmap through a
`java.lang.foreign.Arena`, so both paths are covered. Linux and macOS have two independent samples; the Windows
jobs in the first run failed for an unrelated reason, so Windows has one.

To take the measurements again: populate the corpus with
`./mvnw -f benchmark/pom.xml dependency:copy-dependencies -DoutputDirectory=benchmark/corpus`, then run
`benchmark/Bench.java` locally, or copy `benchmark/benchmark-workflow.yml` into `.github/workflows` and push the
branch it names. `benchmark/evict.py` is what drops a file from the Linux page cache between cold runs.

The corpus sizes in the table above are what `benchmark/pom.xml` resolved to when these timings were taken, at
commit [`ae76dbc6`](https://github.com/classgraph/classgraph/blob/ae76dbc6/benchmark/pom.xml). Two of the pinned
jars have been bumped since, to move off published CVEs, so the same command today yields a slightly larger
corpus -- 142 jars, 130 MB, 66012 classes. That does not affect the comparison the page is making, since both
arms of every pair always scan the same corpus as each other, but it does mean the absolute millisecond figures
below belong to the older one. Re-pin to the versions at that commit to reproduce them exactly.

## Warm page cache, median milliseconds

Lower is better. `off` is mapping disabled, `on` is mapping enabled.

| Platform | corpus off → on | mixed off → on | huge off → on |
|---|---|---|---|
| Linux, JDK 17   | 1995 → 1935 &nbsp;&nbsp; (1956 → 1774) | 2090 → 1881 &nbsp;&nbsp; (2118 → 1838) | 772 → 737 &nbsp;&nbsp; (808 → 859) |
| Linux, JDK 25   | 1964 → 1906 &nbsp;&nbsp; (1952 → 1852) | 2012 → 1909 &nbsp;&nbsp; (1990 → 1869) | 801 → 754 &nbsp;&nbsp; (750 → 745) |
| **Windows, JDK 17** | **3621 → 2290** | **3863 → 2411** | **1539 → 1036** |
| **Windows, JDK 25** | **2719 → 2255** | **2820 → 2372** | **1121 → 945** |
| macOS, JDK 17   | 3375 → 3341 &nbsp;&nbsp; (2460 → 2243) | 2929 → 3019 &nbsp;&nbsp; (2300 → 2577) | 1214 → 1132 &nbsp;&nbsp; (1537 → 1653) |
| macOS, JDK 25   | 2705 → 2729 &nbsp;&nbsp; (3189 → 3127) | 3179 → 3109 &nbsp;&nbsp; (3297 → 3273) | 1296 → 1122 &nbsp;&nbsp; (1591 → 1444) |

The second figure in brackets is the independent second sample.

## Cold page cache, median milliseconds

| Platform | corpus off → on | mixed off → on | huge off → on |
|---|---|---|---|
| Linux, JDK 17 | 2292 → 1934 &nbsp;&nbsp; (2078 → 1882) | 2163 → 1936 &nbsp;&nbsp; (1986 → 1966) | 923 → 993 &nbsp;&nbsp; (1196 → 877) |
| Linux, JDK 25 | 2227 → 2043 &nbsp;&nbsp; (1902 → 2008) | 2048 → 2007 &nbsp;&nbsp; (2053 → 2026) | 861 → 901 &nbsp;&nbsp; (957 → 920) |
| macOS, JDK 17 | 4600 → 3306 &nbsp;&nbsp; (4567 → 3985) | 4743 → 3842 &nbsp;&nbsp; (4241 → 4753) | 2297 → 1883 &nbsp;&nbsp; (1677 → 1466) |
| macOS, JDK 25 | 3913 → 4438 &nbsp;&nbsp; (3420 → 4254) | 3511 → 3915 &nbsp;&nbsp; (3682 → 4136) | 1639 → 1628 &nbsp;&nbsp; (1679 → 1937) |

The macOS cold numbers disagree between samples in both directions, and should be read as noise: `purge` empties
the whole page cache rather than just the corpus, so every cold macOS scan also re-faults the JDK, the runner's
own files and everything else.

## The one clear regression, on local hardware

On a 32-core Linux workstation with local NVMe storage and JDK 26, scanning a real Maven repository -- 200 jars,
345 MB, 41353 classes, so mostly *not* classfiles -- mapping is the slower option when the cache is cold:

| Page cache | off | on |
|---|---|---|
| warm | 785 ms | 767 ms |
| **cold** | **1458 ms** | **2003 ms (37% slower)** |

Reproduced twice with the same tool used in CI. Neither the CI corpus nor the mixed corpus reproduces it on the
same machine, so the corpus composition drives it, not the machine.

## Why: read amplification

Measured from `/proc/self/io` `read_bytes`, which counts bytes actually fetched from the block device. Fully
deterministic across four runs of each row.

| Corpus | Size | Device reads, mapping off | Device reads, mapping on |
|---|---|---|---|
| Maven repository | 345 MB | 108 MB (31%) | **172 MB (50%)** |
| CI corpus | 122 MB | 120 MB (98%) | 120 MB (99%) |
| mixed | 172 MB | 125 MB (73%) | 137 MB (80%) |
| huge (one jar) | 59 MB | 59 MB (100%) | 59 MB (100%) |

A positioned `FileChannel#read` fetches the bytes asked for. A page fault on a mapping fetches the faulting page
plus the kernel's fault-around window, so a jar whose classfiles are scattered among resources that ClassGraph
never reads costs extra device traffic. That is why the effect appears on the Maven repository and vanishes on a
corpus that is nearly all classfiles.

Amplification alone does not fully account for the timing gap: the mixed corpus shows amplification
(73% → 80%) with no time penalty on fast NVMe. Amplification is measured, and it contributes to the gap, but it is
not a complete explanation.

## Two hypotheses that were tested and refuted

**Mapping does not make a scanned jar undeletable.** `benchmark/LockProbe.java` scans a jar and tries to delete
it while the `ScanResult` is open and again after it is closed:

| Platform | Delete while open, mapping off | Delete while open, mapping on | After close |
|---|---|---|---|
| Linux | deleted | deleted | deleted |
| macOS | deleted | deleted | deleted |
| Windows | `FileSystemException: ... being used by another process` | `FileSystemException: ... being used by another process` | deleted |

Windows refuses the delete either way, because ClassGraph holds the file open regardless of how it reads it. So
"mapping locks the file on Windows" is not a reason to leave mapping off -- the lock is already there. Mapping
does add a second lock that outlives the file handle, and releasing that one is what
[the next section](#releasing-a-mapping) is about; the "after close" column above is
measured with that release in place.

**`FileChannel` monitor contention is not the mechanism on Linux.** Lucene
[#16044](https://github.com/apache/lucene/issues/16044) reports positioned `FileChannel` reads contending on
`sun.nio.ch.NativeThreadSet`'s monitor above about four threads, and ClassGraph really does share one
`FileChannel` per jar across scan threads. Measuring the single-jar workload at 1, 2, 4, 8, 16 and 32 threads
(`benchmark/ThreadScaling.java`) gives a flat advantage at every thread count:

| Threads | 1 | 2 | 4 | 8 | 16 | 32 |
|---|---|---|---|---|---|---|
| off | 1271 | 760 | 528 | 415 | 393 | 405 |
| on | 1210 | 729 | 511 | 400 | 387 | 390 |

About 4% at one thread and about 4% at thirty-two. If channel contention were the mechanism the gap would widen
with thread count; it does not.

## What other software does

- The JDK's own `java.util.zip.ZipFile` does not map at all -- it reads through a `RandomAccessFile` with
  `readFullyAt`. The JDK maps the modules image (`jdk.internal.jimage.BasicImageReader` maps the whole jimage on
  64-bit), but that is one file opened once for the life of the VM, not a set of user-supplied jars.
- Lucene's `MMapDirectory` is the best-known argument for mapping, and Lucene has spent years on its sharp
  edges: [#16044](https://github.com/apache/lucene/issues/16044) (2026-05-08) reports page-fault storms under
  cgroup memory limits, which is exactly the environment a containerized application scans in.
- The CIDR 2022 paper *"Are You Sure You Want to Use MMAP in Your DBMS?"* argues against mapping for two reasons
  that apply here: error handling, and throughput on fast storage.

## Error handling is worse with mapping

If a jar is truncated while it is being scanned, a positioned read returns `-1` and ClassGraph reports a clean
end of file. A mapping turns the same event into a `java.lang.InternalError` raised from a signal handler, which
cannot be handled meaningfully. Verified on JDK 17 and JDK 26.

## Releasing a mapping

A mapping outlives the read that created it: it stays until the `ScanResult` or the `Vfs` that owns it is closed.
Whether that matters is a platform question, not a speed question. Windows refuses to delete, rename or overwrite
a file while a mapping of it is live; Linux and macOS allow all three, unlinking the file and leaving the mapping
readable. Measured with
[`benchmark/MapProbe.java`](https://github.com/classgraph/classgraph/blob/v5/benchmark/MapProbe.java) (on the v5
branch) on GitHub Actions runners, on JDK 8, 17 and 21 alike:

| While a mapping is live | Linux | macOS | Windows |
|---|---|---|---|
| delete the file | deleted | deleted | `FileSystemException` |
| rename the file | OK | OK | refused |
| overwrite the file | OK | OK | `FileNotFoundException` |

So a close that returned with the files it had mapped still mapped would leave them locked on Windows, and every
file that was mapped is therefore unmapped before the close returns, on every JDK version. What the JDK version
decides is how.

**On JDK 22 and later, closing the arena unmaps the file.** The file is mapped in a shared
`java.lang.foreign.Arena`, and closing that arena unmaps it at the instant the `ScanResult` or `Vfs` is closed.
Closing a shared arena synchronizes with the threads reading through it, so a thread that touches the region
afterward gets an `IllegalStateException` rather than a signal. ClassGraph reports that as the `IOException`
that any other read interrupted by a close throws, so closing early is a recoverable error rather than a crash.

**Below JDK 22 the address range is freed by `sun.misc.Unsafe#invokeCleaner`**, which is the only method there is
that can unmap a file on demand. It comes with no safety net: it tears the mapping down immediately and
unconditionally, whatever any other thread is doing with it, and a thread that reads one byte afterward does not
get an exception -- it takes a `SIGSEGV`, and the whole JVM dies. Reproduced on JDK 17.0.12: closing a `Vfs`
while another thread was reading a mapped entry killed the JVM with exit code 134.

So below JDK 22 ClassGraph counts what it has handed out that could still be reading the mapping. Two things
can: the `CloseableByteBuffer` returned by `Resource#read()` or `VfsEntry#read()`, which is a slice of the
mapping, and a `SeekableByteChannel` opened over an entry through `java.nio.file`, which reads the mapping at
whatever offset it is asked for. Both outlive the call that produced them; everything else -- `load()`,
`loadAsString()`, a stream -- copies the bytes out and is done with the mapping before it returns. A root records
each of those as it hands it out, and closes any that the caller has not closed as the step before it releases
what it owns, so the count is zero and the file can be unmapped by the time the close returns. The count and the
close check each other rather than one locking the other out: taking a view increments the count and then reads
whether the owner has closed, while the close records that it has closed and then reads the count, so of two
threads racing at least one sees what the other did. What the close cannot revoke is a raw `ByteBuffer` reference
the caller took out of a `CloseableByteBuffer` beforehand and read through afterward, which is a use-after-close
and, below JDK 22, a `SIGSEGV`.

One case sits outside that, on every JDK: a read already in flight on another thread when the close happens.
Readers check that the file is still mapped before each read, but a close landing between the check and the read
can still pull the memory out from under it. Closing a `ScanResult` or a `Vfs` while another thread is reading
through it is a use-after-close whatever the JDK, and is documented as one.

### Why the collector is not what releases it

The alternative below JDK 22 is to drop the last reference to the mapped buffer and let the JDK's own cleaner
unmap the file, asking for a collection at the close so that it happens at a predictable moment rather than
whenever the heap next fills up. That is what ClassGraph did first, and the probe is what showed it is not
enough. `System.gc()` returns once the collection itself is over, which is before the references that collection
found have been processed, so the file can still be mapped when the call returns -- which on Windows means still
locked, and the delete that follows still fails.

Test T8 of [`benchmark/MapProbe.java`](https://github.com/classgraph/classgraph/blob/v5/benchmark/MapProbe.java) measures that directly on Linux, where `/proc/self/maps` can be asked which files the process has mapped
instead of the answer being inferred from whether a delete succeeded. Each round maps eight files, unlinks each
one while it is still mapped -- the shape a scan has, since it maps the temporary files it extracted and then
deletes them -- drops every reference, and calls `System.gc()`:

| Out of 300 rounds on Linux, a file was still mapped when `System.gc()` returned in | JDK 8 | JDK 17 | JDK 21 |
|---|---|---|---|
| `System.gc()` alone | 298 rounds | 296 rounds | 21 rounds |
| `System.gc()`, then wait for reference processing | 300 rounds | 260 rounds | 5 rounds |

How often it happens moves a great deal with the JDK and the machine -- the same measurement on a developer
machine gave 266, 296 and 297 rounds for JDK 17 and 217 rounds twice for JDK 26. What does not move is that it is
never zero on any of them. The collector does get there in the end: after two more collections and 100ms every
straggler was gone in every run but one, where a single round on JDK 17 still had a file mapped after three
collections and 100ms. It just does not get there by the time the request to collect returns, which is when a
caller waiting to delete or overwrite the file needs it gone. Waiting for the collection's references to be
processed afterward -- by enqueuing a phantom reference to an object the same collection finds unreachable, and
waiting for that -- helps on some JDKs and not on others, because the order within one batch of references is
arbitrary, so it is a wait that sometimes helps rather than a guarantee.

So the collector is now only the fallback. It is asked for, on Windows alone, when a file could not be unmapped
explicitly, and once more before the last attempt at deleting a temporary file. Two things defeat it even there,
and a library can do nothing about either:

- **A reference the caller kept.** A `duplicate()` or a `slice()` of a mapped buffer pins the mapping on its own.
  With only a duplicate reachable, the file was still undeletable on Windows after ten collections and the
  duplicate was still readable through, and it became deletable one collection after the duplicate was dropped as
  well. Explicit unmapping is what makes this a non-issue for the buffers ClassGraph hands out: those are counted,
  not waited for.
- **`-XX:+DisableExplicitGC`.** That flag turns `System.gc()` into a no-op, and with it set the probe never freed
  the file on Windows -- not after forty requests to collect spread over two seconds, and not once in three
  hundred map-drop-delete cycles, against never once failing in those same three hundred cycles without it.
  Explicit unmapping does not go through `System.gc()` at all, so it is unaffected; only the fallback is lost.

## Conclusion

Memory mapping earns its place on Windows and nowhere else:

- **Windows:** 16% to 38% faster, on both JDKs and all three workloads, with the `off` and `on` ranges not even
  overlapping (JDK 17 corpus: `off` never faster than 3446 ms, `on` never slower than 2530 ms).
- **Linux:** 0% to 10% faster warm, a wash cold, and up to 37% *slower* cold on a resource-heavy classpath.
- **macOS:** inside the noise, in both directions.

Mapping everywhere is wrong, because it regresses the cold, resource-heavy Linux case, which is the one users
notice. Mapping nowhere is wrong too, because it gives up a win on Windows that is larger than anything else in
this page. And leaving it to the user as an opt-in asks a question no one can answer without repeating this
whole exercise on their own workload.

So **ClassGraph memory-maps on Windows, and reads through the channel everywhere else**, chosen for you. There
is nothing to configure, and no JDK version is left out: the JDK decides only how the mapping is released once
the scan is over.

The measurement that would change this: a bare-metal Windows machine with local NVMe showing the same gap. The
Windows numbers here come from a GitHub Actions VM with network-backed storage and only one sample, so it is not
yet clear whether Windows is genuinely slower at positioned reads or whether the virtualized disk exaggerates
it. If bare metal shows no gap, the right call becomes reading through the channel everywhere.
