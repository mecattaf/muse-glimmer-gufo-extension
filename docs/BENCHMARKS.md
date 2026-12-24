# muse_legacy 0.6.2 benchmarks: Muse Glimmer 1.5 30B

The registry benchmark of `muse_legacy` 0.6.2: Gufo's `model-bench`
(`tools/bench/model-bench.py`) over HTTP, on one Strix Halo (gfx1151) host,
with the module installed from this repository's Git source at the measured
commit. The results are in [benchmarks.json](benchmarks.json) and the
configuration in [artifacts/bench.json](artifacts/bench.json).
The Muse Glimmer 1.0 models are in [glimmer-1.0/BENCHMARKS.md](glimmer-1.0/BENCHMARKS.md).

Each variant in the tables below is one model id of `extension.json`:

| Variant | Gufo model id | Provider | Weights (pinned in `models.lock.json`) |
| --- | --- | --- | --- |
| BF16 | `muse-glimmer-1.5-30b` | `muse_legacy` | `meta-models/Muse-Glimmer-1.5-30B` at `4bc2b405`, 12 safetensors shards, 59.6 GB |
| INT4 Q4_K (Meta) | `muse-glimmer-1.5-30b-int4-q4-k` | `muse_legacy_gguf` | `Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf` of `meta-models/Muse-Glimmer-1.5-30B-GGUF` at `916bf4e6`, 15.7 GB |
| UD-Q4_K_XL (Unsloth) | `muse-glimmer-1.5-30b-ud-q4-k-xl` | `muse_legacy_gguf` | `Muse-Glimmer-1.5-30B-UD-Q4_K_XL.gguf` of `unsloth/Muse-Glimmer-1.5-30B-GGUF` at `1491ead8`, 15.7 GB |
| Q8_0 (Unsloth) | `muse-glimmer-1.5-30b-q8-0` | `muse_legacy_gguf` | `Muse-Glimmer-1.5-30B-Q8_0.gguf` of `unsloth/Muse-Glimmer-1.5-30B-GGUF` at `1491ead8`, 29.6 GB |

- **Settings:** greedy (temperature 0), seed 1, `--think off`. Each GGUF
  file sat in its own directory with the tokenizer pair of
  `meta-models/Muse-Glimmer-1.5-30B` (`4bc2b405`) and no drafter or
  image projector, so every table is autoregressive text. Every file the
  runs loaded matches its SHA-256 in `models.lock.json`; the drafter and
  projector files of the GGUF profiles were not downloaded.
- **Gufo:** the release package of v0.44.0 (`6162ae2b`, extension API
  0.3.122), its SDK built from the same derivation.
- **Extension:** `muse_legacy=0.6.2@9a70c5c4f8d3`, installed with
  `gufo extension install https://github.com/mecattaf/muse-legacy-gufo-extension@9a70c5c4f8d37b2b96012f40288964d7e204defe`.
  The release commit differs from it only in the benchmarks files, their
  `artifacts/bench.json` and Markdown. No charts were drawn.
- **Host:** AMD Ryzen AI MAX+ 395 with Radeon 8060S (gfx1151, 40 CUs),
  125 GiB LPDDR5X unified memory, Linux 7.4.0-rc6, ROCm 10.1.0. All tables
  ran on 2026-12-24.
- **Other CPU load:** the host's CPU was not idle. A desktop service kept
  one of its 32 threads busy all day, and other jobs of mine ran on the CPU
  from about midday; at the start of the loading tables they used about
  24 threads. The 1-minute load average when a table started was 2 to 12 for
  the Q4_K and Q8_0 tables, and 4 to 89 for the UD-Q6_K_XL, BF16 and
  loading tables. Decode rates barely varied between repetitions (sd at most
  0.08 tok/s). Prefill rates varied more in some tables, with no clear
  link to the load (sd from 0.4% to 8% of the mean; the tables show each).
- **Files:** the weights were read over NFS from a hard disk on a network
  share, at about 150 MB/s. A loaded file's pages did not stay in the
  host's page cache (`fincore` showed 32 MB of 14.6 GB resident after a
  load), so every server start read the whole file from the share again.
  Loading time is therefore mostly that read. Before each launch of the
  loading table the files' pages were also dropped on the host with
  `posix_fadvise(POSIX_FADV_DONTNEED)`, which needs no root. The file
  server's own cache was not dropped; that machine has 22 GB of memory
  and had last read a different file each time.
- **Shared GPU:** the host also runs an on-demand model server for other
  users. Its `/running` list was empty before and after every run, so the
  GPU ran nothing else. Device-global HIP memory in use before each memory
  table's server started was 6.38 GiB.

**TODO** means unmeasured.

## Single user, autoregressive

pp2048 / tg128 from an empty cache (depth 0), three repetitions, server
context 32,768 positions (the providers' maximum). Only depth 0 is measured.
`model-bench` confirms a depth from the response's `cached_tokens`, and
these providers keep a shared prefix on the device themselves without
reporting the reused tokens to Gufo, so a deeper depth fails its tolerance
check. The 0.6.1 run of the Meta Q4_K file showed it: `reused=4081` in the
provider's log beside `cached_tokens 0` in the response. The depths from
4,096 to 28,672 are therefore not measured.

At depth 0 the providers also reuse the chat template's first 149 tokens
from the warm-up request (`reused=149` in their logs), while the rate
divides all of the roughly 2,040 prompt tokens by the prefill time: the
prefill rates read about 7% high.

### BF16

<!-- bench:single-ar-bf16 -->
| Muse Glimmer 1.5 30B BF16 AR<br>Depth (tokens) | Gufo pp (tok/s) | llama.cpp pp (tok/s) | Gain | Gufo tg (tok/s) | llama.cpp tg (tok/s) | Gain |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 436.57 ± 2.37 | TODO | TODO | 2.72 ± 0.04 | TODO | TODO |
<!-- /bench -->

### INT4 Q4_K (Meta)

<!-- bench:single-ar-int4-q4-k -->
| Muse Glimmer 1.5 30B INT4 Q4_K (Meta) AR<br>Depth (tokens) | Gufo pp (tok/s) | llama.cpp pp (tok/s) | Gain | Gufo tg (tok/s) | llama.cpp tg (tok/s) | Gain |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 303.43 ± 1.24 | TODO | TODO | 8.37 ± 0.04 | TODO | TODO |
<!-- /bench -->

### UD-Q4_K_XL (Unsloth)

<!-- bench:single-ar-ud-q4-k-xl -->
| Muse Glimmer 1.5 30B UD-Q4_K_XL (Unsloth) AR<br>Depth (tokens) | Gufo pp (tok/s) | llama.cpp pp (tok/s) | Gain | Gufo tg (tok/s) | llama.cpp tg (tok/s) | Gain |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 303.94 ± 1.44 | TODO | TODO | 8.37 ± 0.05 | TODO | TODO |
<!-- /bench -->

### Q8_0 (Unsloth)

<!-- bench:single-ar-q8-0 -->
| Muse Glimmer 1.5 30B Q8_0 (Unsloth) AR<br>Depth (tokens) | Gufo pp (tok/s) | llama.cpp pp (tok/s) | Gain | Gufo tg (tok/s) | llama.cpp tg (tok/s) | Gain |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 215.58 ± 17.86 | TODO | TODO | 5.36 ± 0.03 | TODO | TODO |
<!-- /bench -->

## Multiple users, autoregressive

pp2048 prose prompt, tg128, context 4096 per user. `muse_legacy` serves
one session (`--sessions 1`), so only one user is measured; two to eight
users are declared unsupported in benchmarks.json. The tables report decode
only. The prompt is the warm-up's prompt, which the provider kept on the
device (`reused=2045` of 2,046 tokens in its log).

Every variant decodes faster here, with `--context 4096`, than in the
single-user tables above, with `--context 32768`, at the same 2,048-token
prompt.

### BF16

<!-- bench:multi-ar-bf16 -->
| Muse Glimmer 1.5 30B BF16 AR<br>Users | Gufo AR (tok/s) | llama.cpp AR (tok/s) | Gain |
| ---: | ---: | ---: | ---: |
| 1 | 3.74 | TODO | TODO |
<!-- /bench -->

### INT4 Q4_K (Meta)

<!-- bench:multi-ar-int4-q4-k -->
| Muse Glimmer 1.5 30B INT4 Q4_K (Meta) AR<br>Users | Gufo AR (tok/s) | llama.cpp AR (tok/s) | Gain |
| ---: | ---: | ---: | ---: |
| 1 | 13.51 | TODO | TODO |
<!-- /bench -->

### UD-Q4_K_XL (Unsloth)

<!-- bench:multi-ar-ud-q4-k-xl -->
| Muse Glimmer 1.5 30B UD-Q4_K_XL (Unsloth) AR<br>Users | Gufo AR (tok/s) | llama.cpp AR (tok/s) | Gain |
| ---: | ---: | ---: | ---: |
| 1 | 13.51 | TODO | TODO |
<!-- /bench -->

### Q8_0 (Unsloth)

<!-- bench:multi-ar-q8-0 -->
| Muse Glimmer 1.5 30B Q8_0 (Unsloth) AR<br>Users | Gufo AR (tok/s) | llama.cpp AR (tok/s) | Gain |
| ---: | ---: | ---: | ---: |
| 1 | 7.58 | TODO | TODO |
<!-- /bench -->

## Loading time

One session, capacity 32,768 tokens, AR. Cold model file to HTTP readiness;
see "Files" above for the network read, which is most of each figure.

<!-- bench:loading -->
| Muse Glimmer 1.5 30B<br>Target | Gufo ready (s) | llama.cpp ready (s) | Gain |
| --- | ---: | ---: | ---: |
| BF16 | 337.54 | TODO | TODO |
| INT4 Q4_K (Meta) | 102.96 | TODO | TODO |
| UD-Q4_K_XL (Unsloth) | 136.15 | TODO | TODO |
| Q8_0 (Unsloth) | 226.75 | TODO | TODO |
<!-- /bench -->

## Memory occupation

AR, context capacity 32,768 tokens. Peak device-global HIP memory in use
while the workload runs. Only the pp2048 + tg128 workload is measured; the
16K-prefix workload needs the same cached-prefix check as the deeper
single-user rows (above). Each figure includes the 6.38 GiB in use before
the server started.

### BF16

<!-- bench:memory-bf16 -->
| Muse Glimmer 1.5 30B BF16 AR<br>Workload | Gufo GiB | llama.cpp GiB | Gain |
| --- | ---: | ---: | ---: |
| pp2048 + tg128 | 61.07 | TODO | TODO |
<!-- /bench -->

### INT4 Q4_K (Meta)

<!-- bench:memory-int4-q4-k -->
| Muse Glimmer 1.5 30B INT4 Q4_K (Meta) AR<br>Workload | Gufo GiB | llama.cpp GiB | Gain |
| --- | ---: | ---: | ---: |
| pp2048 + tg128 | 23.28 | TODO | TODO |
<!-- /bench -->

### UD-Q4_K_XL (Unsloth)

<!-- bench:memory-ud-q4-k-xl -->
| Muse Glimmer 1.5 30B UD-Q4_K_XL (Unsloth) AR<br>Workload | Gufo GiB | llama.cpp GiB | Gain |
| --- | ---: | ---: | ---: |
| pp2048 + tg128 | 23.28 | TODO | TODO |
<!-- /bench -->

### Q8_0 (Unsloth)

<!-- bench:memory-q8-0 -->
| Muse Glimmer 1.5 30B Q8_0 (Unsloth) AR<br>Workload | Gufo GiB | llama.cpp GiB | Gain |
| --- | ---: | ---: | ---: |
| pp2048 + tg128 | 36.21 | TODO | TODO |
<!-- /bench -->

## Not measured

- llama.cpp, the reference engine of the tables: not run.
- DFlash-2 drafting and image input: the model directories held no drafter
  and no projector.
- Single-user depths 4,096 to 28,672 and the 16K-prefix memory workload
  (see "Single user, autoregressive"). Depths above 28,672 are beyond the
  providers' 32,768-position limit.
- Two to eight concurrent users: the providers serve one session.
