# Choosing a model

Measured on 2026-07-19 against the public micro fixture
(`fixtures/micro/`, 3.7KB) with `--revise-loops 0`, so this ranks **raw
drafting**, not the critic repairing it. Every model got the same spec, the
same prompt, and one attempt.

Treat this as a screen, not a ranking: it says who is disqualified, not who is
best. Claim quality beyond form needs a practitioner's eye.

## Results

| model | claims | indep | proper transition | structured body | form defects | secs |
|---|---|---|---|---|---|---|
| `qwen3:32b` | 15 | 4 | 7 | 4 | 0 | 194 |
| `qwen3-coder:30b` | 10 | 5 | 9 | 4 | 0 | 32 |
| `devstral-small-2:24b` | 8 | 4 | 7 | 3 | 0 | 72 |
| `qwen3:8b` | 8 | 3 | 5 | 3 | 0 | 31 |
| `deepseek-r1:14b` | 7 | 3 | 4 | 0 | 0 | 110 |
| `codestral:22b` | 4 | 2 | 4 | 4 | 4 | 76 |
| `glm-4.7-flash` | FAILED | | | | | 12 |

"Proper transition" counts claims using `comprising`/`consisting of`.
"Structured body" counts claims with semicolon-delimited elements.
"Form defects" counts claims using bullet hyphens inside the claim body, which
is not valid US claim form.

## A second axis: structured-JSON validity for judge/critique/panel (2026-07-21)

The table above ranks **drafting**, whose output is plain claim text. `judge`,
`critique`, and `panel` are different: they require the model to emit strict,
schema-valid JSON, and a model that drafts acceptably can still fail these.

Measured 2026-07-21 against the same micro fixture, via the web UI:

| model | draft | judge | critique |
|---|---|---|---|
| `qwen2.5-coder:7b` | ok (3 claims) | FAILED (emitted claim number `1.1`, not an int) | FAILED (no parseable JSON) |

Takeaway: a small local coder model may pass the drafting screen yet be unusable
for scoring/critique because it cannot hold the JSON contract. When judge/critique/
panel return "unparseable JSON", suspect the model before the pipeline. This is a
known limitation, not a bug; the tool reports the parse failure honestly and the
UI surfaces it as an error rather than fabricating a result. Use a stronger model
(a larger local model or a remote model via OpenRouter) for the scoring surfaces.

**On a server you run, a score can depend on what that server computed before it.** Measured on
2026-10-11 with `gemma4:26b` at the judge's temperature of 0: one claim set scored 37 on a freshly
loaded model and 79 after the server had judged a different claim set, ten times out of ten each,
and turning the server's prompt cache off did not change it. With `qwen2.5:14b` the verdict was the
same both ways. `compare`, a panel's rounds and judging drafts one after another are the case it
reaches, and the run says so wherever it reports a score. To score drafts on equal terms, score each
on a freshly loaded model (`ollama stop <model>` between them).

## Spec size is the first filter, before any model question

> **Updated 2026-07-20:** the fixed 160k-char refusal below is superseded by a
> model-aware ceiling. The tool now detects each model's real context window
> (Ollama `/api/show`, OpenRouter `/models`) and allows any spec that fits it,
> minus the output budget and a 10% margin. `encrepo` (383k chars) and the other
> large specs draft on a 1M-context model; they are refused only on a model too
> small to hold them, and refused in tokens against that model's window. The
> fixed 160k value survives ONLY as the fallback when a window cannot be
> detected.
> The table below documents the OLD behavior for reference. Large specs were
> subsequently confirmed to draft at the same quality as small ones (no
> lost-in-the-middle collapse); see the findings doc.

The tool refuses outright above `SpecFocusThreshold` (160,000 chars, about 40k
tokens) in `go/internal/pipeline/draft.go`:

    specification is N chars, above the 160000-char focus threshold:
    retrieval-focused grounding is not implemented in this build, so drafting
    would be grounded in a silently truncated spec

This is a fail-loud guard, and it is correct: without retrieval-focused
grounding (the accepted, unimplemented coverage gap), drafting from a larger
spec means drafting from a silently truncated one. Refusing beats pretending.

But it is a hard product limit and it bites early. **Five of the ten specs in
this repo's own public corpus exceed it**, for every model, regardless of that
model's context window:

| spec | chars | |
|---|---|---|
| `networking` | 660,011 | refused |
| `encrepo` | 383,384 | refused |
| `gpuml` | 299,127 | refused |
| `llmcollab` | 281,634 | refused |
| `selfescrow` | 166,012 | refused (barely) |
| `storage` | 154,233 | ok |
| `glucose` | 142,041 | ok |
| `dnnquant` | 123,942 | ok |
| `compression` | 50,466 | ok |
| `cryptotoken` | 48,414 | ok |

A million-token model does not help here: the refusal happens before any
provider call. Check the spec size first.

Resolving it means one of: implementing the retrieval-focused grounding step,
raising the threshold and accepting truncation (which the guard exists to
prevent), or documenting large specs as unsupported. Until then, roughly 160k
chars is the ceiling on what this tool can draft from.

## Context is the first filter among models that clear the threshold

A specification is roughly one token per four characters, and the whole spec goes
into the analysis and drafting calls. The tool sizes each Ollama request's
context window (`num_ctx`) to the prompt plus the output budget automatically, so
a model gets its full trained window with no per-model tuning and no context-baking
aliases; you only have to pick a model whose window is large enough. If a spec is
larger than the model's window, the draft path REFUSES up front (`checkSpecFits`,
against the model's detected window; the 160,000-character ceiling above survives only for a
window that cannot be detected), rather than
silently drafting from a truncated spec.

Check the window before blaming the model:

```bash
ollama show <model> | grep "context length"
```

A 124k-character specification is ~31k tokens, which rules out every 32k-40k
model regardless of how well it drafts.

| model | context | takes a 124k-char spec? |
|---|---|---|
| `devstral-small-2:24b` | 393k | yes |
| `qwen3-coder:30b` | 262k | yes |
| `deepseek-r1:14b` | 131k | yes |
| `qwen3:32b` | 41k | **no** |
| `qwen3:8b` | 41k | **no** |
| `codestral:22b` | 33k | **no** |

This produces an awkward result worth stating plainly: `qwen3:32b` drafted the
best claims in the screen and **cannot be used on a full-length specification**.

**That is Ollama, where the tool chooses the window.** An OpenAI-compatible server
(`--provider local-openai`) chose its window when it loaded the model, and a request has no
field to ask for another, so a longer prompt is cut or refused. Before your specification is
sent the tool finds that window: what the server declares, else what you state
(`CD_LOCAL_OPENAI_CONTEXT_TOKENS`, or Settings for one model), else by measuring it with
prompts that carry none of your specification. It refuses a call that does not fit, and a run
whose window nothing can say. Where each server sets it:

| Server | Where the window is set |
|---|---|
| Ollama, its own API | nothing to set: the tool asks for the window on every call |
| llama.cpp | `-c N`, which is shared among the `-np` slots: each holds N divided by the slots |
| LM Studio | the context length chosen when the model is loaded, in its load settings |
| vLLM | `--max-model-len N` |

**What a window costs in memory.** On Ollama every request the server runs at once
(`OLLAMA_NUM_PARALLEL`) holds the whole window again. Before a model is loaded at a larger
window the tool works this out from the model's own description and refuses one that cannot fit
this machine at all, and says when the load is tight. Ollama does not report how many requests
it runs at once, so say it in Settings if you changed it; `models` reports it for a model loaded
now.

## Measured against a real corpus (2026-07-30)

The screen above uses a 3.7 KB fixture. Ten real parent/continuation pairs were
then run end to end, specifications from 47 KB to 645 KB (median 154 KB, roughly
12k to 165k tokens). Two results matter more than any ranking.

**Coverage, not claim counts, is what separates local models.** Of the models
available locally, these drafted all ten specifications including the 645 KB one:

| model | drafted | resident memory | note |
|---|---|---|---|
| `qwen3.8:27b` | 8/9 tried | **20 GB, flat** | 20.3 GB peak measured; best drafting at this size |
| `gemma4:26b` | 10/10 | **20 GB, flat** | A4B mixture-of-experts; the only one that finished all ten |
| `gemma4:31b` | 9/10 | **30 GB, flat** | fails only the 645 KB spec |
| `qwen3-coder:30b` | 10/10 | 44 GB at 65k, **122 GB at 262k** | grows steeply with context |
| `gemma4:12b` | 9/10 | 12 GB, flat | uneven quality across specs |
| `qwen3.5:9b` | 10/10 | 6.6 GB to **13.7 GB** | measured 2026-09-21, scored 65.0 against `gemma4:12b`'s 67.3; finishes every spec, KV cache grows with the spec |
| `qwen3.5:4b` | 2/10 | not measured | answers, but not in the structured form the first pass needs; unreliable, not rankable |
| `devstral-small-2:24b` | 7/10 | 20 GB to **187 GB** | steep growth |
| `deepseek-r1:70b` | 6/10 | 111 GB at 65k | returns prose, not JSON, on several |

**`qwen3.8:27b` is the 32 GB recommendation as of 2026-08-29, and it is a trade.**
Measured locally at Q4_K_M: peak resident **20.3 GB**, range 20.1 to 20.3 across 252
samples taken during a draft, so the KV cache is flat. It finished 8 of the 9
specifications tried, up to about 145 pages, in 2 to 12 minutes each. It **could not
finish the longest, about 240 pages**, timing out at 30 minutes with nothing produced.

Against the model it replaces it is far stronger: a six-specification panel scored the
local drafts 2.5 points behind the cloud copy of the same weights, which places it near
85 on the published scale against `gemma4:26b`'s 66.5, at the same memory. **If your
specification runs past about 150 pages, use `gemma4:26b`**, which is slower to nothing
and weaker on quality but finished every specification tested.

**Re-measured on 2026-10-17 on ten further specifications** (40 to 263 KB, continuations filed in
2023 and 2024), after the reload fix below: `qwen3.8:27b` drafted all ten, in **3 to 18.5 minutes**
each, and `gemma4:26b` all ten in 1 to 4.3 minutes, on the same machine one model at a time. A
four-vendor panel scored the two batches 88.8 and 63.4, which keeps their order; those two figures
compare with each other only, not with the scores above, since a panel score is relative to its batch.

It is NOT placed above `gemma4:31b`: 85.5 against 81.3 is 4.2 points measured in
different batches, and a cross-batch difference under about four points is not a
ranking here.

**On a PC, the graphics card's memory decides the tier, not the system memory.** Every
figure in this file was measured on a Mac, where the processor and the graphics chip share
one pool and the model sits on the GPU whole. A PC with a separate card holds only what
fits in the card's own memory on the GPU and runs the rest on the processor, which is many
times slower. Reported by a practitioner on 2026-09-21: a 64 GB Windows machine with an 8 GB
card could not finish a 32,400-token specification with `qwen3.8:27b` (about 18 GB) inside
the twenty-minute per-call deadline, with the GPU at 5.5 of 8 GB and the server process at
18 GB of system memory; `qwen3.5:9b` (6.6 GB) drafted it. With an 8 GB card, choose from the
16 GB tier whatever the system memory, and expect a specification past roughly 30,000
tokens to spill even the 9b model, since its cache grows with the input.

**Model file size does not predict memory in use.** `qwen3-coder:30b` is an 18 GB
download that occupies 122 GB once given a context window large enough for the
largest specifications. `deepseek-r1:70b` is a 42 GB download that occupies 111 GB.
The ratio ranges from about 1x to 6x and cannot be estimated from the download.

**Some architectures make long context nearly free, and that decides what fits.**
Both Gemma 4 variants hold a 645 KB specification in essentially the same memory as
a 47 KB one, because their attention design keeps the key-value cache almost
constant. Qwen3-Coder climbs 21 GB to 122 GB across the same range, and Devstral
20 GB to 187 GB. This is why a 31B model can fit a workstation while a 24B one does
not, and it is the single most useful thing to check before choosing a model for
long specifications.

## If a specification is refused, check `--max-tokens` before changing model

`--max-tokens` does two things: it caps the completion, and it reserves that much
of the context window. The reservation is what usually bites.

Measured across 127 drafts: the largest output was about 3,217 tokens against the
default 16,000 cap, the median about 1,292, and **no run was ever truncated**. The
cap never binds on output. It binds only by reserving context that nothing uses.

Consequence: several models that refused the 645 KB specification at the default
drafted it fine at `--max-tokens 8000`, which raises the usable spec ceiling by
roughly 8,000 tokens. They had missed by a few hundred. Before concluding a
specification is too large for a model, halve the completion budget and retry.

> **THIS DOES NOT APPLY TO A THINKING MODEL, AND FOLLOWING IT THERE MAKES THINGS
> WORSE. Corrected 2026-08-29.** The measurements above came from 127 drafts that
> contained no forced-reasoning models, so they are true of that sample and do not
> generalize. Reasoning tokens are billed against the SAME budget as the answer, so
> a model that deliberates until the budget is gone returns an empty completion
> with `finish_reason: length`. Measured on `z-ai/glm-5.3` against a 49 KB
> specification: **13,604 reasoning tokens and zero characters of output** at the
> 16,000 default. Halving to 8,000 truncates it sooner and still yields nothing.
>
> **Raising the budget does not fix it either**, which is the counter-intuitive
> part: at 40,000 the same call spent 41,944 tokens reasoning and still returned
> nothing, because the model reasons to fill whatever it is given.
>
> **The fix is `--reasoning-effort`, not `--max-tokens`.** See the next section.

This does not rescue a model whose window is genuinely too small. A 131k-token
window cannot hold a 165k-token specification at any output budget.

## If a local run is slow, most of it may have been moving the model (fixed 2026-09-26)

Ollama unloads and reloads a model whenever the requested context window changes. This tool
sized that window from the exact length of each prompt, and no two passes of a run send the same
number of characters, so **every pass reloaded the model**. Two consecutive passes over one
specification asked for windows nine tokens apart, and the weights were moved between them.

Measured on the running server: two calls at a context of 8192 left the model loaded; a third at
**8193** reloaded it. One token.

The window is now rounded up to a fixed step, so the passes of a run ask for the same one and the
model stays where it is. Each pass sends the same text, instructions and output budget as before;
only the context window it asks for is rounded. **A model's answers can differ from one run to the
next**, as they always could: two runs of one specification are two samples, so compare them as
samples rather than expecting the same claims.

**The timings published on this page predate that change and were measured with the reload
present.** The drafting results, scores and coverage figures on this page were measured before it,
under the conditions each one states, and are reported as measured. The wall-clock figures ("2 to 12 minutes
each") were measured with the reload present, and the re-measurement above, on different and longer
specifications, took longer still, so they are not an upper bound for every specification, and the
larger your model the more of that time was weights rather than drafting. They are left as
recorded rather than adjusted by estimate, because a timing this page has not re-measured is not
a timing this page should publish.

## If a model returns nothing after a long wait, it is a thinking model

Added 2026-08-29, from the batch C run.

Some models deliberate before they answer, and that deliberation is billed against the
completion budget. Given a budget they can exhaust, they will: they reason until it is
gone and return an empty result. The symptom is distinctive and easy to misread as the
model being slow or the tool being broken:

- a long wait, then nothing, with no error that names a cause
- more `--max-tokens` makes it slower and no more likely to succeed

**Set `--reasoning-effort`.** `none`, `low`, `medium` or `high`; unset keeps the provider's own
default, which for some models is effectively unbounded. The digest's steps, unset, ask for no reasoning
where the model takes the ask, and send no reasoning field to a model that refuses it. The run now names this case when it
happens: a model that spends its whole output limit reasoning, with no answer, stops with advice
to lower the effort or choose another model, and its limit is not raised for it.

```
patent-practitioner draft --spec spec.txt --parent claims.txt \
  --model z-ai/glm-5.3 --reasoning-effort high
```

Measured on `z-ai/glm-5.3`, same 49 KB specification, same 16,000-token budget:

| | result |
|---|---|
| provider default | 13,604 reasoning tokens, **0 characters**, no draft |
| `--reasoning-effort high` | a complete 16-claim draft in 13 seconds |

**`high` is the right starting point.** It is the least restrictive setting that still
guarantees the model emits an answer, and it costs nothing in quality: measured across
ten specifications in one panel, `gpt-5.5` scored 88.8 at `high` against 88.6 at its
default, and `glm-5.2` 85.5 against 84.4. Both differences are inside this benchmark's
~3-point floor. **Reasoning effort rescues models that would otherwise produce nothing;
it does not make a working model draft better.**

Models measured to need it: `glm-5.3`, `glm-5.3-flash`, `kimi-k3`, `kimi-k2.6`,
`nemotron-3-super`, and the `qwen3.8` family. Models that were unaffected either way:
`gpt-5.5`, `glm-5.2`, `llama-4-maverick`, `deepseek-v4-flash`.

**One model refuses the parameter, and the failure looks like a provider outage.** Added
2026-09-12, from the batch D run. `mistralai/mistral-medium-3-5` answers any request carrying
`reasoning_effort` with `400 Bad Request, message: Provider returned error`, on a 3.7 KB
specification as readily as on a 645 KB one, and drafts normally the moment the flag is
removed. If a Mistral model returns a bad-request error, remove `--reasoning-effort` before
suspecting anything else. It was measured at its default for that reason, and every other
batch D model at `high`.

**Two deadlines, and the error says which one stopped you.** Each model call has its own
(`CD_REQUEST_TIMEOUT_SECONDS`, twenty minutes by default) and the whole run has one,
derived from it so that a call and its one retry always fit, 45 minutes at the default and
overridable with `CD_RUN_TIMEOUT_SECONDS` or `--timeout`; `panel` and `examiner-lens` size it to
the calls they make one after another. A failure naming the provider
("after 2 attempts, each timing out") is a call; a bare "context deadline exceeded" is the
run. Until 2026-09-22 the run deadline was a flat 30 minutes set independently of the
per-call 20, so a first call could spend 20 of the 30 and the retry be killed mid-attempt,
and in the local web UI it was hardcoded: no variable could move it.

**A context refusal is not a truncation.** A model with a 128k window (`meta/muse-glimmer-30b`
is the measured case) refuses the two largest specifications in the corpus before any call is
made, with an error naming the ceiling. The remedy is a larger-context model or a smaller
`--max-tokens`, because the input ceiling is the window minus the output budget; raising
`--max-tokens` makes the refusal more likely. Until 2026-09-12 the recovery steps printed for
that error said the opposite.

## What the screen actually established

**Coder-tuned models draft fine.** An earlier experiment found `codestral:22b`
fabricating 100% of its spec anchors and the conclusion drawn was that coder
models were the wrong class for patent work. That conclusion was wrong.
Anchor extraction is a retrieval task; drafting is generative prose under formal
constraints, and `qwen3-coder:30b` scored the highest rate of proper
transitional phrases in the set. Judge a model on the task you are giving it.

**`codestral:22b` is genuinely weak here**, but for a specific reason: it emits
`- ` bullet hyphens inside claim bodies. That is a form defect, not a style
preference.

**`glm-4.7-flash` cannot be used**, despite having the largest context of any
general-purpose model available. It returns structurally broken JSON even on a
trivial request, with thinking already disabled:

```json
{"targets": [{"scope": "A Valve", "\"system\": \"valve\""}, "{\"description\":...
```

That is a model capability limit, not a configuration problem.

**`deepseek-r1:14b` produced zero structured claim bodies.** Its claims are
prose-shaped rather than element-delimited.

## Figures: use `qwen3.8:27b`

Measured on 2026-11-10 on this machine's Ollama (0.40.14), at a 24,576-token window, one sample per
figure, each sheet read blind by one AI reader against the published figure. Two sets of public
figures that share no figure: six (five drawings and a block diagram), then seven (five drawings and
two flowcharts), each figure drawn in two ways on each model.

| Model | Resident, 24,576-token window | Points, first set | Points, second set | Sheets delivered, second set | Minutes, second set |
|---|---|---|---|---|---|
| `qwen3.8:27b` | 18.5 GB | 14 | 16 | 13 of 14 | 37.5 |
| `gemma4:31b` | 17.2 GB | 12 | 10 | 11 of 14 | 58.7 |

Resident is the memory in use with the model loaded at the window figures run at, measured on the same
machine. `patent-practitioner models` suggests the first of these that fits your machine for figures, and
a figure command with no model names it. A sheet scores 2 when the reader would start from it rather
than a blank page, 1 for maybe. A gap under 4 points is read as even, so the first set ranked the two even and the second ranks
`qwen3.8:27b` ahead. On the second set `qwen3.8:27b` drew both flowcharts as the published structure
in every run; `gemma4:31b` wrote one flowchart's boxes too long to fit the sheet at the required
lettering height, and the program refused it with what to change. A mechanical drawing on either model
is a starting point at best: the right parts, roughly arranged.

**A mechanical drawing comes out better redrawn from a picture**, and `qwen3.8:27b` redraws as well as
`gemma4:31b`. Measured on the same day and machine, on the second set's five drawings: each was
redrawn from a rough sketch (drawn for the test by an AI model shown the published figure, with no
reference characters) with the program's own description of the figure, and read in one blind line-up
beside the same figures drawn from words alone. The sketch scored 12 points of 20 over both models with
3 sheets a reader would start from, against 6 points and none for the specification's words or a
person's words with no picture. Over all their redraws (from the sketch, from the sketch with words,
and from the published figure) `qwen3.8:27b` scored 14 and `gemma4:31b` 16, which is even, delivering
13 and 14 of 15. A redraw draws what the picture shows, so a part the sketch leaves out is left out of
the figure.

**From the command line, `qwen3.8:27b` can reason before it draws**, which gives a better sheet in
about four times the time. Add `--reasoning-effort low --max-tokens 32000` to `figure draw`: the room
matters, because a figure call at `low` used 15,000 to 39,000 output tokens. Measured on 2026-11-12 on
an Apple M3 Ultra with Ollama 0.40.13, its graphics shared with other models, one sample per figure. On
five tuning figures it drew all five, with an exploded view in perspective and a schematic that reads as
the circuit. On ten held-out figures read blind it scored 11 points of 20 (3 sheets a reader would start
from) against 8 (2) with no reasoning, a median of 194 seconds a figure against 44, and a cloud model,
Gemini 3.1 Pro, scored 13 (5) on the same ten, ahead on the four mechanical drawings.

## Thinking models

`qwen3`, `glm`, and `deepseek-r1` are thinking models. On Ollama's native
`/api/chat` their reasoning returns in a separate field but **still counts
against `num_predict`**, so the model can spend its whole budget reasoning and
return a truncated, empty answer.

The binary sends `think: false` by default, so this is handled. A call that
asks for a reasoning effort with `--reasoning-effort` sends that effort as the level instead, to a model whose description
lists the thinking capability, because a model that cannot turn its reasoning off
answers at a level and not at `false`. `--reasoning-effort none` sends `think: false`
to every model, and so does a figure call that names no effort. Set `CD_OLLAMA_THINK=1` to restore the
model's own default when comparing behavior.

Symptom if you ever hit it: `done_reason=length` with no usable content, on an
input far too small to justify it.

## Cloud models in an Ollama list

Ollama can serve a model it does not run. Once a person signs in to Ollama, a cloud model can
be pulled and listed beside the others, and each request for it is sent on to another host.
The address this tool dials is still your machine, so without a check the specification would
leave while every note said it had not.

The tool asks Ollama where it runs each model before sending anything to it, and refuses one
Ollama forwards, naming the host. The model list marks such a model and does not offer it, and
`models` names it with its host. Choose a model Ollama runs itself, or a named remote provider,
whose note says where the specification goes. This reads what Ollama says about itself: a
server other than Ollama, or a proxy, that forwards a request without saying so is not seen.

## Remote models (OpenRouter)

Any model with a **slash**, or a recognized remote prefix (`claude-`, `gemini-`,
`grok-`, `gpt-`, `chatgpt`, or an o-series name like `o3`), routes to OpenRouter
instead of local Ollama. A bare recognized name is rewritten: `claude-opus-4-8`
becomes `anthropic/claude-opus-4-8`, `gpt-5.5` becomes `openai/gpt-5.5`.

```bash
export OPENROUTER_API_KEY=...
patent-practitioner draft --spec s.txt --parent p.txt --model anthropic/claude-opus-4-8
```

**Since 2026-08-25 there are three cloud providers, and `--provider` chooses between them.**
The rewrite above is OpenRouter's own addressing scheme, so it applies to OpenRouter alone:
name Anthropic or OpenAI directly and the model goes as you wrote it.

| Provider | `--provider` | Key | Endpoint override |
|---|---|---|---|
| OpenRouter | `openrouter` | `OPENROUTER_API_KEY` | `OPENROUTER_BASE_URL` |
| OpenAI | `openai` | `OPENAI_API_KEY` | `CD_OPENAI_BASE_URL` |
| Anthropic | `anthropic` | `ANTHROPIC_API_KEY` | `CD_ANTHROPIC_BASE_URL` |
| **a server on this machine** | `local-openai` | **none** | `CD_LOCAL_OPENAI_BASE_URL` |

**The fourth is not a cloud provider and is listed here because it shares the addressing.**
`--provider local-openai` reaches any OpenAI-compatible server you run yourself:
mlx-openai-server, vllm-mlx, llama.cpp's `llama-server`, LM Studio, LocalAI, SGLang. It needs
no key, because a server you run does not issue you one.

**Why you might want it over Ollama.** On Apple silicon several of those run requests at the
same time, where Ollama's MLX engine took them one at a time at `OLLAMA_NUM_PARALLEL=4`
(Ollama 0.40.15, measured 2026-11-16). That matters for the panel and for `compare`, which are several requests each. It is a
property of the server rather than of this tool, so measure rather than assume:

```bash
patent-practitioner bench
```

**Whether it counts as local is decided by the address, not the name.** If
`CD_LOCAL_OPENAI_BASE_URL` is not on this machine, the run is treated as remote and the tool
says so before your specification is sent. A box on your own network is still across a
network, and the same is true of `OLLAMA_BASE_URL`.

**Which local server.** Ollama is the recommended one: the tool sets the window on every call,
checks what a window costs in memory, and can see a model the server would forward to another
machine. LM Studio is the alternative: it declares the window of a model it has loaded, refuses
a prompt longer than it rather than cutting it, and runs several requests at once since 0.4.0.
An Ollama address given as `local-openai` is run on Ollama's own API, and the run says so.

**A digest needs to know which maker each of its models comes from**, because the model that checks
its statements must come from a different maker's base model than the one writing them. Ollama and LM
Studio report it. llama.cpp, vLLM and most other OpenAI-compatible servers do not, so for a model on
one of them, state its maker in Settings, under the lineage of a model on your OpenAI-compatible
server, as the model's card names it. A family the server reports is used instead, and each digest
records which it used.

**A server that declares no window can run your Mac out of memory.** `mlx_lm.server` reads a
prompt of any length until memory runs out: measured on a 128 GiB MacBook on 2026-10-10, a prompt
past what memory held ran Metal out of memory and the server dropped the request with no answer.
The tool refused that run rather than draft from a cut specification, but on such a server it
cannot price a window in memory before asking for it, as it does on Ollama, so the memory was
spent before the refusal. mlx-openai-server and vllm-mlx declare no window either, and
mlx-openai-server started with `--context-length 8192` still read a 16,384-token prompt whole
(measured 2026-10-11). With a server like that, choose a model whose window your machine can
hold, or use Ollama.

**What runs end to end, measured 2026-10-12** (a draft, a critique and a judge of the walkthrough
fixture through each server). llama.cpp, vLLM and LM Studio ran all three with `qwen3:8b` or
`Qwen3-4B`. The tool asks a server you run not to let a model think, and sends a structured step its
JSON schema, as it does on Ollama. **LM Studio ignores the first**, so a model that thinks there
runs correctly but writes about three times as much: turn thinking off for the model in LM Studio,
or choose one that does not think. **On `mlx_lm.server`, mlx-openai-server and vllm-mlx, a 4B model
did not hold the JSON a scoring step needs** (two of them do not constrain to the schema): a draft
still completes, saying that its best-practices review did not, and on mlx-openai-server `judge`
failed outright. Use a model that holds the contract on Ollama, as the table above describes.

**What the picker and `models` show for it** is what the server declares: each model's window
and where the server says it, or that it does not and that a run measures it first. Nothing is
sent to find out. Nothing in this document's measured table was taken through this path; the
figures below are Ollama runs, measured with Ollama's defaults, and they do not say how many
requests at once the server held the window for.

```bash
export ANTHROPIC_API_KEY=...
patent-practitioner draft --spec s.txt --parent p.txt \
  --provider anthropic --model claude-opus-4-8
```

### What the picker lists, and what it leaves out

The model picker curates each provider's catalog rather than showing it whole. Three of the
rules are about capability and one is an editorial choice, which is stated because they are
not the same kind of decision:

| Rule | Why |
|---|---|
| Text output only | read from the provider's own capability field, not guessed from the name |
| No purpose-built variants | `codex`, `-search`, `deep-research` and `instruct` builds take a prompt but are specialised away from drafting |
| No duplicate variants | `:free` and `:batch` are a listed model under other billing terms; a `preview` or `-exp` build is left out beside the model it previews, and listed when it is the only form of its model |
| Nothing older than about 18 months | keeps the current and previous generation; the rest are not serious candidates |
| **Major labs only, on OpenRouter** | **an editorial choice, not a measurement.** See below |

**"Most used" is not something this tool can know.** OpenRouter's API publishes no usage or
ranking data: `/models` returns the same entries in the same order whether or not an
`order=top-weekly` parameter is supplied, and there is no rankings endpoint. So its catalog is
narrowed by a list of frontier labs, which is a judgement about which models a practitioner
would draft with, not a popularity ranking. It will go out of date as labs come and go.

**Nothing is unreachable because of any of this.** With an empty search box the picker renders
the fifty most recent and says how many more there are; typing filters the whole curated set;
and every provider pane has a box to name a model directly, which reaches past the catalog
entirely. That last one matters for Anthropic, whose OpenAI-compatible endpoint serves chat but
answers `/v1/models` with 401, so its catalog is fetched over the native API instead.

The flag is needed because the model string cannot express the choice: `anthropic/claude-opus-4-8`
is OpenRouter's slug for that model, so the same string would name two different destinations.
**With no `--provider` the string still decides, exactly as described above**, which is what
keeps every command in this document working unchanged.

**Ambiguous bare names default to local, by design.** Families that exist BOTH as
local Ollama models and as remote models (`llama`, `qwen`, `deepseek`, `mistral`)
are deliberately NOT auto-routed: a bare `deepseek-chat` is treated as a local
Ollama tag, because the string alone cannot tell a legitimate local `llama3.1`
from a remote model the user forgot to slash, so the safe default is local. To
force remote, write the `vendor/name` slug (e.g. `deepseek/deepseek-chat`). If a
bare name is not a pulled local model, the run fails with a not-found error that
now hints at the remote form.

**Kimi: use `kimi-k2.5`, not `kimi-k3`.** Both are reasoning models. `kimi-k3`
(1M context, $3/$15 per M) spends a large reasoning budget and drafts a single
pair in ~33 minutes, 6x the fastest model, and timed out once on the corpus.
`kimi-k2.5` (262k context, $0.57/$2.85) is the smaller, faster variant: ~9
minutes on the same pair, 1/5 the cost, comparable output. 262k context clears
everything under the 160k-char draft threshold anyway. The base `kimi-k2` is
faster still (non-reasoning) but its OpenRouter provider (Novita) does not
support structured-output mode, which this pipeline requires, so it fails at the
target-extraction step.

**Confidentiality.** A remote model means the specification leaves the machine
and reaches a third party. For published patents that is fine. For an
unpublished or privileged application it is not: use a local model. The
"nothing leaves your machine" property belongs to the local path only, and to a model the
local server runs itself (see "Cloud models in an Ollama list"), and is
not a property of the tool as a whole. Three things can leave, and they are different in kind:
your SPECIFICATION, only ever to a model provider you configure; if you hold a paid licence,
your LICENCE KEY to the renewal endpoint about once a month, which `CD_NO_LICENSE_RENEWAL=1`
disables; and, from a release build with no licence, USAGE REPORTS, which hold counts and values from a
fixed list and never any text, and which `DO_NOT_TRACK=1` stops. Neither of the last two carries
specification text.

**The local path costs more than speed and context.** On a real spec, the strong
local models drafted well-grounded, cleanly-formed claims that were aimed at the
single most literal locus in the disclosure, while frontier models spread their
independent claims across the strategically relevant loci (and reproduced that
aim run-to-run). So the local-vs-remote choice is not only privacy-for-speed, it
is privacy-for-strategic-reach: a local draft can be perfectly supported and
still strategically flat. For strategy-sensitive drafting on material that may be
sent remotely, prefer a frontier model; keep the local path for anything
privileged and treat its aim as a first pass a practitioner sharpens.
