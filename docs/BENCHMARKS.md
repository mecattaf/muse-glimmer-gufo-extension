# muse_legacy 0.6.1 benchmarks

The registry benchmark of `muse_legacy` 0.6.1: Gufo's `model-bench`
(`tools/bench/model-bench.py`) over HTTP, on one Strix Halo (gfx1151) host,
with the module installed from this repository's Git source at the measured
commit. The results are in [benchmarks.json](benchmarks.json) and the
configuration in [artifacts/bench.json](artifacts/bench.json).

- **Model:** `muse-glimmer-1.5-30b-int4-q4-k`, Meta's
  `Muse-Glimmer-1.5-30B-INT4-Q4_K.gguf` (revision `916bf4e6`, SHA-256
  `ded20b3b...`) served by the `muse_legacy_gguf` provider, with the
  tokenizer pair of `meta-models/Muse-Glimmer-1.5-30B` (`4bc2b405`) beside
  it. No drafter and no image projector in the model directory, so every
  table is autoregressive text. Greedy (temperature 0), seed 1,
  `--think off`.
- **Gufo:** the release package of v0.44.0 (`6162ae2b`, extension API
  0.3.122), its SDK built from the same derivation.
- **Extension:** `muse_legacy=0.6.1@8daed13c6276`, installed with
  `gufo extension install https://github.com/mecattaf/muse-legacy-gufo-extension@8daed13c6276531042bd248e3fb4f3f96fe88815`.
  The release commit differs from it only in this file, `benchmarks.json`,
  `artifacts/bench.json` (cut down to the rows that were run) and other
  Markdown. No charts were drawn.
- **Host:** AMD Ryzen AI MAX+ 395 with Radeon 8060S (gfx1151, 40 CUs),
  125 GiB LPDDR5X unified memory, Linux 7.4.0-rc6, ROCm 10.1.0. All four
  tables ran on 2026-12-22.
- **Files:** the GGUF was read over NFS from a network share, at about
  155 MB/s cold. Loading time therefore includes reading 15.7 GB over the
  network: before the launch the file's pages were dropped from the page
  cache with `posix_fadvise(POSIX_FADV_DONTNEED)`, which needs no root.
- **Shared GPU:** the host also runs an on-demand model server for other
  users. It had no model loaded before, during or after the runs (its
  `/running` list was empty and its log shows no model start), so the GPU
  ran nothing else. Device-global HIP memory in use before the memory
  table's server started was 6.38 GiB.

**TODO** means unmeasured.

## Single user, autoregressive

pp2048 / tg128 from an empty cache (depth 0), three repetitions, server
context 32,768 positions (the provider's maximum). Only depth 0 is measured.
`model-bench` confirms a depth from the response's `cached_tokens`, and this
provider keeps the shared prefix on the device itself without reporting the
reused tokens to Gufo. In the first run of this table, at depth 4,096 the
provider logged `prompt_tokens=5989 reused=4081 appended=1908` while the
response said `cached_tokens 0`, so each deeper depth failed its tolerance
check four times. Its prefill rate would also have counted the whole
prompt. The depths from 4,096 to 28,672 are therefore not measured.

At depth 0 the provider also reuses the chat template's first 149 tokens
from the warm-up request (`reused=149` in its log), so about 1,900 of the
2,048 prompt tokens were computed while the rate divides all of them by
the provider's prefill time: the prefill rate reads about 7% high. Time to
first token was 12.5 to 13.3 s per request.

<!-- bench:single-ar -->
| Muse Glimmer 1.5 30B INT4 Q4_K (Meta GGUF) AR<br>Depth (tokens) | Gufo pp (tok/s) | llama.cpp pp (tok/s) | Gain | Gufo tg (tok/s) | llama.cpp tg (tok/s) | Gain |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 0 | 299.14 ± 9.96 | TODO | TODO | 8.29 ± 0.08 | TODO | TODO |
<!-- /bench -->

## Multiple users, autoregressive

pp2048 prose prompt, tg128, context 4096 per user. `muse_legacy` serves
one session (`--sessions 1`), so only one user is measured; two to eight
users are declared unsupported in benchmarks.json. The table reports decode
only. Its prompt is the warm-up's prompt, which the provider kept on the
device (time to first token 0.14 s).

The decode rate depends on the server's context capacity: at the same
2,048-token prompt it was 13.2 tok/s here with `--context 4096`, and 8.3
tok/s in the single-user table and 7.4 tok/s in the memory table's server
log, both with `--context 32768`.

<!-- bench:multi-ar -->
| Muse Glimmer 1.5 30B INT4 Q4_K (Meta GGUF) AR<br>Users | Gufo AR (tok/s) | llama.cpp AR (tok/s) | Gain |
| ---: | ---: | ---: | ---: |
| 1 | 13.16 | TODO | TODO |
<!-- /bench -->

## Loading time

One session, capacity 32,768 tokens, AR. Cold model file to HTTP readiness;
see "Files" above for the network read.

<!-- bench:loading -->
| Muse Glimmer 1.5 30B INT4 Q4_K (Meta GGUF)<br>Target | Gufo ready (s) | llama.cpp ready (s) | Gain |
| --- | ---: | ---: | ---: |
| Q4_K | 102.58 | TODO | TODO |
<!-- /bench -->

## Memory occupation

AR, context capacity 32,768 tokens. Peak device-global HIP memory in use
while the workload runs. Only the pp2048 + tg128 workload is measured; the
16K-prefix workload needs the same cached-prefix check as the deeper
single-user rows (above). The figure includes the 6.38 GiB in use before
the server started; the engine's own claim at this context is 17.47 GB
(16.27 GiB): weights 15.67 GB and K/V cache 1.75 GB.

<!-- bench:memory -->
| Muse Glimmer 1.5 30B INT4 Q4_K (Meta GGUF) AR<br>Workload | Gufo GiB | llama.cpp GiB | Gain |
| --- | ---: | ---: | ---: |
| pp2048 + tg128 | 23.28 | TODO | TODO |
<!-- /bench -->

## Not measured

- llama.cpp, the reference engine of the tables: not run.
- The other model ids, DFlash-2 drafting and image input. The 1.5 BF16
  model's weights were on the share but it was not measured. The Unsloth
  1.5 UD-Q4_K_XL and Q8_0 files, every Muse Glimmer 1.0 model and the
  Jacobian lens had no weights there.
- Single-user depths 4,096 to 28,672 and the 16K-prefix memory workload
  (see "Single user, autoregressive"). Depths above 28,672 are beyond the
  provider's 32,768-position limit.
- Two to eight concurrent users: the provider serves one session.
