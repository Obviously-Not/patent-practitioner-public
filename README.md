# patent-practitioner

> **This is a distribution repository.** It carries the documentation and the
> released binaries. The source lives in a private repository and is not
> published here, so there is nothing to build or send a pull request against:
> every file here is generated from the source repo on each release and is
> overwritten by the next one. Bug reports and feature requests are welcome in
> this repo's issue tracker.

> **Drafting** software for registered patent practitioners, shipped as a **Go
> binary**: replies to Office actions, continuation claims, provisional
> specifications and patent figures. For continuations, a specification plus a
> set of filed (parent) claims goes in; drafted continuation claims come out,
> refined by a cross-family critic. All inference runs locally by default.
>
> Intended audience: **registered patent attorneys and agents** who run it as a
> drafting aid under their own professional judgment.
>
> Websites: [patent-actions.com](https://patent-actions.com), for Office Actions
> and the reply, and [patentcontinuation.com](https://patentcontinuation.com), for
> continuations, with the measured model comparison. Each publishes a reference
> corpus on its side of practice.

## What it is

A Go binary. A specification plus the parent claims go in; drafted continuation
claims come out. All inference is local by default (Ollama), or through any
OpenAI-compatible endpoint with your own key. Your specification is sent only to the
model provider you configure, and there is no server of ours in that path.

Apart from usage reports (see *Usage reports* below) and what you ask it to fetch, one call: if you
activate a paid licence, the binary renews that licence over the network. It sends the licence key and nothing else, roughly once
a month, on launch, when the licence is close to expiring. It carries no specification text, no
matter identifiers and no usage data, and `CD_NO_LICENSE_RENEWAL=1` switches it off entirely.
Without a paid licence the binary makes no such call at all.

| Piece | Role |
|---|---|
| `go/main.go` | CLI: `draft`, `export`, `critique`, `examiner-lens`, `bestpractice`, `judge`, `panel`, `compare`, `bench`, `figure`, `serve`, `models`, `version`, `update`, `telemetry`, `license`, `activate` |
| `go/internal/server/` | HTTP server for the local web UI (runs on localhost:9473) |
| `go/web/` | Alpine.js SPA served by the binary (no build step). The page is written in parts under `go/web/page/`, joined in the order `go/web/parts.txt` lists. HTML, CSS, fonts and Alpine itself are embedded via go:embed and served from the binary, so the web UI makes no request to any other site |
| `go/internal/pipeline/draft.go` | Spec analysis, target extraction, drafting, and the verify->revise loop |
| `go/internal/pipeline/critic.go` | Cross-family critic that flags per-claim defects for the revise loop |
| `go/internal/pipeline/judge.go` | Claim-quality rubric judge with spec-anchor validation |
| `go/internal/pipeline/panel.go` | Multi-model scoring panel behind the `panel` subcommand (R&D; cannot rank near-equals) |
| `go/internal/license/` | Offline Ed25519 license verification (multiple keys, multiple capability tiers) |
| `go/internal/llm/` | Provider layer: local Ollama, plus an OpenAI-compatible client for OpenRouter, OpenAI, Anthropic and a local OpenAI-compatible server |

## Setup

You need the binary (download it from the latest release, or see below to build
it), and **at least one inference backend**:
local **Ollama** (private: a model Ollama runs on your machine never sends your specification off it) or a key for one of
three cloud providers, **OpenRouter**, **OpenAI** or **Anthropic** (faster and stronger, but
the spec is sent to a third party). You can set up several and choose per run with
`--provider` and `--model`.

Each provider's key is read from the environment first, and otherwise from
`~/.patent-practitioner/config.json`, a file the binary creates mode 0600 (owner read/write
only). A build before the command was named `patent-practitioner` kept its settings and matters in
`~/.continuation-drafter`; the first start of this build copies that folder across and leaves the
old one as it was, for you to remove when you are satisfied. Keys are never read from a command-line flag, never written to a log, and never stored
in this repository. The web UI can save a key into that file for you; the CLI does not, so if
you use the CLI only, export the key in your shell. The binary does not read a `.env` file.

### Option A: local models with Ollama (private)

1. **Install Ollama** from https://ollama.com/download (macOS, Linux, Windows).
   On macOS you can also `brew install ollama`.
2. **Start the server.** The desktop app starts it for you; otherwise run
   `ollama serve`. It listens on `http://localhost:11434`. Point the tool at a
   different host (for example a beefier machine on your LAN) with
   `export OLLAMA_BASE_URL=http://that-host:11434`.

   **If you do that, your specification goes to that host.** It is still your
   hardware and no third party is involved, but the text crosses a network and the
   "nothing leaves this machine" guarantee is about *this* machine. The tool says so:
   the command line prints a note naming the variable and the host before anything is
   sent, and the web interface shows a banner beside the model picker. Leave the
   variable unset for unpublished or privileged material.
3. **Pull a model before you run.** The binary does **not** download models for
   you, and it assumes **no default model**: name one with `--model` or a
   `*_MODEL` env var, or the run fails fast with guidance. Pull one first:

   ```bash
   ollama pull qwen3.8:27b   # the measured choice for a 32 GB machine; about 20 GB in use
   ollama pull gemma4:31b    # the measured choice for 64 GB; about 30 GB in use
   ```

   Context is the first filter: a spec is ~1 token per 4 characters and the whole
   thing goes into the prompt, so the model's context window must exceed the spec.
   The tool sizes the request's context window to the prompt automatically, so any
   model gets its full window with no per-model tuning; you only need to pick a
   model whose window fits your spec. **Read [`docs/models.md`](docs/models.md)
   before choosing a model for real work** (which models fit real specs, which
   draft well, which fail outright). There is no single best local model, it is a
   tradeoff between window size and drafting quality.
4. **Verify:** `ollama list` shows the model you pulled; `./patent-practitioner
   models` shows the configuration the tool resolved.

### Option A2: a different local server (Ollama is not the only one)

If you already run **mlx-openai-server, vllm-mlx, llama.cpp's `llama-server`, LM Studio,
LocalAI or SGLang**, point the local path at it directly. Ollama stays the recommended local
server, because the tool sets the context window on every call there and checks what that
window costs in memory; LM Studio is the alternative, since it says what window it loaded a model
at and refuses a prompt longer than it rather than cutting it.

```bash
export CD_LOCAL_OPENAI_BASE_URL=http://127.0.0.1:1234/v1   # your server's address
./patent-practitioner draft --provider local-openai --model <name> \
  --spec spec.txt --parent parent.txt
```

No API key: a server you run does not issue you one. On Apple silicon several of these run
requests at the same time where Ollama's MLX engine (0.40.15) took them one at a time, which matters
for the panel and for `compare`. Run `bench` to see which yours does.

**The window your server holds the model at is known before your specification is sent.** An
OpenAI-compatible request has no field for the context window: the server chose it when it
loaded the model, and a longer prompt is cut or refused. So the tool reads the window llama.cpp,
vLLM and LM Studio (for a loaded model) declare, or uses the one you state, and refuses a call
that does not fit it. A server that says nothing is measured first, with two short prompts and
one as long as the run needs, which carry no part of your specification and can take a few
minutes on a large model. When that says nothing either, the number is needed from you:

```bash
export CD_LOCAL_OPENAI_CONTEXT_TOKENS=16384   # LM Studio's context length, llama.cpp's -c / -np, vLLM's --max-model-len
```

or Settings in the web interface (under Model servers and advanced), for one model. With no window known the run is refused and
says where your server shows it. An Ollama address given here is run on Ollama's own API, which
sets the window on every call, so nothing has to be stated.

A server that declares no window, such as `mlx_lm.server`, reads a prompt until memory runs out,
and only on Ollama does the tool price a window in memory before asking for it. On such a server,
choose a model whose window your machine can hold; [`docs/models.md`](docs/models.md) has the
measurement.

A whole run (draft, critique and judge) has been measured through llama.cpp, vLLM and LM Studio.
LM Studio does not honour the tool's request that a model not think, so turn thinking off for the
model there. On the MLX servers a small model did not hold the JSON a scoring step needs: a draft
still completes, saying which review did not; choose a model that holds it on Ollama. [`docs/models.md`](docs/models.md) has the details.

**Whether this counts as local is decided by where the request goes, not by the name.** If the
address you configure is not on this machine, the tool tells you before your specification is
sent and treats the run as remote. A machine on your own network is still across a network,
and the same is true of `OLLAMA_BASE_URL` pointed at another host.

### Option B: cloud models (faster, stronger)

Three providers, each with its own key. A single draft makes several model calls, so check
your balance before a big run.

| Provider | `--provider` | Key | Endpoint override |
|---|---|---|---|
| OpenRouter | `openrouter` | `OPENROUTER_API_KEY` | `OPENROUTER_BASE_URL` |
| OpenAI | `openai` | `OPENAI_API_KEY` | `CD_OPENAI_BASE_URL` |
| Anthropic | `anthropic` | `ANTHROPIC_API_KEY` | `CD_ANTHROPIC_BASE_URL` |

1. **Create a key** with your chosen provider and export it.
2. **Name the provider and the model:**
   `--provider anthropic --model claude-opus-4-8`, or
   `--provider openrouter --model anthropic/claude-opus-4-8`.

**With no `--provider`, the model string still chooses**, exactly as it did before: a
colon tag such as `qwen3:32b` runs on this machine, and a slash slug or a bare vendor prefix
goes to OpenRouter. Every command documented for earlier versions keeps working unchanged.

Whichever you choose, the tool prints a one-line note naming the provider and the endpoint
before your specification leaves the machine.

**OpenRouter is a router, not the company that runs the model.** It sends each call to one of
the companies hosting the model you chose, and may choose a different one each time: a Claude
model there is hosted by Anthropic, Google, Amazon and Microsoft. Two settings limit that, and
the note says which applies:

- `CD_OPENROUTER_PROVIDERS`: the hosts you allow, comma-separated, as OpenRouter names them
  (for example `anthropic`, or `anthropic,google-vertex`). Unset allows any host.
- `CD_OPENROUTER_ZDR=1`: only hosts that keep nothing (zero data retention).

If no host meets the limits, OpenRouter refuses the call before sending it anywhere and the
error lists the hosts that do serve that model. Both settings are also in the web interface's
Settings page.

In the web interface each provider is a tab in the model picker, showing its models when its
key is set and a key box when it is not. The lists are curated: text models only, no
purpose-built or billing variants, nothing much older than the previous generation, and on
OpenRouter only the frontier labs. That last one is an editorial judgement rather than a
popularity ranking, because no usage data is published. With an empty search box you see the
fifty most recent and a count of how many more there are; searching reaches the whole curated
list, and every pane has a box to name a model directly if the catalog does not list it.

`CD_OPENAI_BASE_URL` is namespaced and the OpenRouter one is not, which looks inconsistent and
is deliberate: `OPENAI_BASE_URL` already redirects the **local Ollama** endpoint in this
binary, and giving one variable two meanings, one of which quietly moves a privileged
specification, is not a trade worth making.

**Confidentiality:** a remote model sends the specification to a third party.
That is fine for published patents and **not** for anything unpublished or
privileged, use the local path (Option A) for those. The "nothing leaves your
machine" guarantee belongs to the local path only, and to a model the local server runs
itself: a cloud model that Ollama lists and forwards to another host is refused, and the
model list marks it.

## Run it

### On a Mac, without a terminal

Download **`continuation-drafter-macos.dmg`** from the
[latest release](https://github.com/Obviously-Not/patent-practitioner-public/releases/latest),
open it, drag **Patent Practitioner Tools** to Applications, and double-click it. The drafting
interface opens in your browser. macOS 13 Ventura or later; one download runs on Apple silicon and
Intel.

macOS asks once whether you are sure you want to open something downloaded from the
internet. The button is **Open**: the app is signed with a Developer ID certificate and
notarized by Apple, with the ticket stapled, so no network check is needed at first launch.

It has no Dock icon, because it runs no window of its own; the interface is the browser tab
it opens. **Quit the program**, in that tab's menu, shuts it down at once. Closing the tab
shuts it down too, 30 seconds after the last tab showing it closes, once nothing it was
running is left; a reload, or the app opened again within that time, keeps it running.

### From the command line

Get the binary once, then run it from wherever your files are (paths resolve
from your current directory).

```bash
# Download a prebuilt binary (pick your OS and architecture: darwin-arm64,
# darwin-amd64, linux-amd64, linux-arm64, or windows-amd64.exe).
gh release download --repo Obviously-Not/patent-practitioner-public \
  --pattern 'continuation-drafter-darwin-arm64'
chmod +x continuation-drafter-darwin-arm64
mv continuation-drafter-darwin-arm64 patent-practitioner
```

The macOS binaries are signed with a Developer ID certificate and notarized by Apple as
of v0.1.4, so there is nothing else to do: no Gatekeeper dialog, and no quarantine
attribute to clear. Releases up to and including v0.1.3 were unsigned and needed
`xattr -d com.apple.quarantine`; that step is no longer required and should not be
copied from an older page.

The Windows binary is signed as of v0.2.3, by Geeks in the Woods, which is the name
Windows shows as the verified publisher. Releases before that were unsigned and Windows
Defender blocked them. Expect a warning on a new release anyway: Windows says a file
isn't commonly downloaded until enough people have taken it, and preselects Delete. The
Publisher line in that dialog is the check, and it is populated only when the signature
validates. SmartScreen scores a new certificate on
download reputation rather than on the signature alone, so a prompt is still possible; the
publisher line on it is what distinguishes this build, and the SHA-256 below is what
proves it.

A **downloaded** bare binary cannot be opened by double-clicking it, whatever its
signature: an HTTP download carries no execute bit and a bare file has no bundle, so the
Finder hands it to a text editor. That is what the `.dmg` above is for, and it is the
right download for anyone who was not going to use a terminal anyway.

What establishes that the file is the one published is its SHA-256, listed in
`checksums.txt` with each release.

**First, see it work with no files of your own.** The walkthrough specification the
published lessons use is built into the binary, so this runs from any directory and
never counts against any allowance:

```bash
./patent-practitioner models      # what this machine can run, and which model fits
DRAFT_MODEL=<model> ./patent-practitioner draft --demo
```

**Draft** (the main command). A spec plus the parent claims in, drafted
continuation claims out on stdout; live progress prints to stderr:

```bash
# Local model (your specification stays on your machine)
DRAFT_MODEL=qwen3:32b ./patent-practitioner draft \
  --spec ../fixtures/micro/micro_spec.txt \
  --parent ../fixtures/micro/micro_parent_claims.txt

# Cloud model (spec leaves your machine; published material only)
ANTHROPIC_API_KEY=... ./patent-practitioner draft --provider anthropic \
  --spec spec.txt --parent parent.txt \
  --model claude-opus-4-8 --revise-loops 2
```

**Critique** an existing draft on its own (per-claim 112(a)/112(b) defects with
fixes), independent of the drafting loop:

```bash
./patent-practitioner critique --spec spec.txt --parent parent.txt \
  --draft claims.txt --model anthropic/claude-sonnet-5 --json
```

**Export to Word.** Claims are text, and the work continues in a word processor.
`export` writes a `.docx` you can open in Word, Pages or LibreOffice, either from a
claims file or straight off a `draft --json` run:

```bash
./patent-practitioner export --draft claims.txt --out claims.docx

DRAFT_MODEL=qwen3:32b ./patent-practitioner draft \
  --spec spec.txt --parent parent.txt --json \
  | ./patent-practitioner export --from-json - --out claims.docx
```

PDF, LaTeX and plain text are also supported, LaTeX for drafters who keep matter documents
that way. The format follows the `--out` extension, so `--out claims.pdf` writes a PDF,
`--out claims.tex` LaTeX and `--out claims.txt` plain text; state `--format` explicitly to
override it. The PDF uses a built-in font that prints Latin letters and common punctuation,
curly quotes and dashes included; a claim holding a Greek letter, a mathematical sign or an
arrow is named with its position instead of being printed differently, and Word and plain
text keep every character.

Claim numbering is preserved exactly as drafted, never renumbered, because a
continuation's claims are commonly numbered on from the parent. The document is
written user-only (mode 0600) since it holds client claim language, it refuses to
overwrite an existing file unless you pass `--force`, and it carries the maturity
notice inside the document, because an exported file gets read by people who never
saw the terminal that made it.

**Compare two drafts**, and find out how confident the answer is:

```bash
./patent-practitioner compare --spec spec.txt --parent parent.txt \
  --a draft-a.txt --b draft-b.txt --rounds 8
```

It asks the judge about the same pair twice, once each way round, because a judge can answer
differently depending on which draft it sees first. That is a property of the model, not of
your claims. It reports one of three things: that one draft is better, that it could not find
a difference, or that it could not tell, with the reason. **"Could not tell" is a real answer
and will be a common one.** It also reports how consistent the judge was with itself, which is
the number that says whether to trust the rest, and a small local model can score very badly
on it.

**Check whether your model server runs requests at the same time:**

```bash
./patent-practitioner bench
```

A multi-model panel is several requests. On a server that runs them together it finishes in a
fraction of the time; on one that queues them it does not. Which yours does depends on the
server and the model format rather than on this tool, so `bench` measures it and tells you
whether to say in Settings (under Model servers and advanced) how many requests your server runs at once. A remote provider runs
ten at once already, and a run's usage line counts any request a provider refused as rate-limited.

**Patent figures** for a utility application, on files (`FIGURE_MODEL` names the model, else the
drafting model):

```bash
./patent-practitioner figure brief --spec app.txt --out briefs     # confirm each brief, then
./patent-practitioner figure draw --brief briefs/fig-1.json --spec app.txt --out fig1
./patent-practitioner figure redraw --brief briefs/fig-2.json --image sketch.png --spec app.txt --out fig2
./patent-practitioner figure check --dir fig1 --dir fig2
./patent-practitioner figure export --dir fig1 --dir fig2 --out sheets.pdf
```

With `--spec`, a figure is drawn from what the specification says about it: the model first writes a
description from the paragraphs that discuss the figure, kept with it for you to check. `--said "..."`
gives your own words on how the figure looks, which the model follows where they differ from the
specification. For a drawing other than a schematic, your words take the place of that description, so
the figure is drawn from your words and the specification's sentence about it, in less time. The model
draws what your words say: name each part you want drawn, including one the specification gives no
reference character, and say which lines, if any, are broken.

**For a mechanical drawing, start from a picture if you have one.** `figure redraw` takes a rough
sketch, a photo of a pencil sketch (`--image`), or a figure on a page of a PDF on file (`--pdf`,
`--page`, `--figure`), and with `--spec` reads the specification as `figure draw` does. In the runs
measured, a rough sketch made a better starting point than words alone ([`docs/models.md`](docs/models.md)).
The model draws what the picture shows, so a part the picture leaves out is left out of the figure.
On the Figures tab, a drawing's brief opens its redraw from a picture first, and the form shows the
picture it will start from, cut from its page and turned, before any model is asked.

Each figure is a folder holding every answer the model gave, the source, the sheet as SVG and PDF,
and the facts measured on it; the web UI's Figures tab imports it. **To finish a figure, edit it on
the Figures tab:** *Edit the drawing* draws the figure's shapes over its sheet to drag, resize, reshape
point by point, turn and flip by part, add to, and place and size in millimetres on the sheet, with zoom
up to eight times and a list of each part's shapes, and *Edit the diagram* is a form of a flowchart's or
block diagram's boxes and connections; a flowchart drawn too large for its sheet opens there too. A
kept edit is the figure's next version, lettered and measured again, and the version before is kept. To finish a figure in your own
drawing program instead, `figure export --editable --out fig1.svg` writes a copy for Inkscape, with each part
in a named group (a whole's boxes inside the whole's group) and its words as live text, and a `.vsdx`
`--out` writes a flowchart or block diagram as Visio boxes and connectors. A `.png` sheet records its
300 dots per inch, so a word processor places it at its size on paper. An edited copy stays outside the program: the checks and the record of
how the figure was made do not follow it.

**Other commands:** `judge` scores one draft against the rubric, returning
per-claim verdicts with spec-anchor validation (T1) and honest-null: a claim it
cannot anchor to the spec comes back `indeterminate`, not a low score (R&D; the
score is not a ranking, the support audit is the useful part). `panel` scores
candidate drafts with a multi-model judge (R&D: it separates gross differences
but cannot rank near-equals, so read it as a spread, not a ranking);
`bestpractice` reviews a draft for single-actor enforceability; `examiner-lens`
reads a set of claims statute by statute, as an examiner could, against any references
you give it; `models` prints the resolved model configuration and what this machine can
run; `version` prints build info. Run `<command> --help` for every flag.

## Web UI

The binary includes a local web UI. Start it with `serve`:

```bash
./patent-practitioner serve           # opens http://localhost:9473 in your browser
./patent-practitioner serve --port 8080 --no-browser
```

The page answers only a browser the program has signed in. The program signs in the browser it
opens with a ticket that works once and for two minutes, handed over through a file in its own
folder that only your account can read, and a bookmark and a page left open stay signed in. It also
prints an address that signs a browser in, once and within two minutes, for when no browser opens
signed in, and with `--no-browser`. A browser that is not signed in is told to open the program
again, from its icon or by running `patent-practitioner` with nothing after it, which signs it in
to the copy already running. When the program finds a copy already running, it first has that copy
prove it holds the session kept in your account's folder, without sending the session to it; a
program on that port that cannot prove it is sent nothing, and the program opens on another port.

That keeps the page from other accounts on the computer and from web pages in your browser. It
does not keep it from programs your own account runs, which can read your files, or from a server
another account runs on another port of this computer, if your browser is led to open that
server's page: a browser sends what it holds for `127.0.0.1` to every port there.

Until a model is chosen, each step shows one line saying what to do next on this computer: start
Ollama, or download the model measured for it, or use a key or another choice.

The interface starts with what you are working on: a reply to an Office action, claims for a
continuation application, patent figures, a provisional specification, or a nonprovisional
application. Each matter then runs in steps.

**A reply to an Office action** runs Papers, Reply and Figures. A line
above the steps says what the matter is: the application, the latest action and its date, the
computed deadline and whether its mailing date is confirmed, and the claims in use. Under Papers you
add each paper as you have it, as a PDF, a Word file or text, one at a time or several at once: the
Office action, the current claims, the specification, the previous response, earlier papers or the
complete Patent Center file history, and any cited reference. A published application's file history can
also be fetched from the USPTO Open Data Portal under Papers, with your own Portal key saved in Settings;
the request carries the key and the application number and nothing else, and offline mode refuses it.
Each paper's kind and date are read
from its own words, for you to confirm, and Papers says which claims the reply reads and what is
still missing. At a first action the application alone will do: given as the specification, its claims
under its claims heading are the claims in use, and once the action is read Papers names any claim the
action names that they do not hold, as when a preliminary amendment added claims. A Patent Center download carries the application as filed, and when the matter has no
specification yet that is read as its specification; one you add under Papers is kept. A history
over Patent Center's 100 MB download limit can be downloaded in parts and added one after another. Patent
Center's zip of separate papers is added the same way: each paper it names by its document code is sorted by
that code, and any other file in it is read by its words. **Import from Patent Center**, on the matter list,
takes downloads for several applications at once: each application's papers are shown with the matter that
holds that application, or a new one, and are added once you choose. Scanned pages
are read several at a time, as many as half the machine's cores and at most eight. A scanned claim listing is read claim by claim: a page whose claim numbers the scan
set apart from their claims is read again as one column, and what a scan makes of struck-through
words, and each page's header and footer, are left out of the claims. Check the claims in use
against the paper all the same, since a struck word the scan reads as an ordinary word cannot be told
from one the claim keeps. Each PDF you add, the specification and references included, is kept with the
matter on this machine, in the matter's own folder, as is a granted reference's PDF fetched for
its column citations, and each goes with the matter when you delete it; the record links each
paper, and a quotation of the action, the specification, the claims or a reference opens its PDF
at the page the quotation is on, a scanned paper read by OCR included. Every quotation is checked
against its paper and shown as the paper's own text: a quotation shortened with an ellipsis is found
part by part, in order and close together, and shown with each cut marked, and one that runs across a
page's header and footer is found across it. The action shows each item in the examiner's own words, grouped by what the examiner
applied, with the response deadline computed from the mailing date and a table of the claims, what
each depends from and every item stated against it. Beside the deadline it gives where today falls:
the cost of filing today, by month of extension and fee, and after a final action whether today is
within two months of it. When the file history holds a Notice of Abandonment or a letter of express
abandonment, the line above the steps names it, and the action it names shows the notice's own
sentences, any petition dated after it, and the rules on revival, quoted; the reply is still drafted,
as a petition to revive is filed with it. Check the deadline against your docket, which is the system
of record: the deadline is your responsibility. Today is this computer's date.

The Reply step shows the Office action and your reply as two documents, side by side where the step is wide
enough and one at a time with a switch where it is not. The action is shown as its own text, page by page, each
item marked on the examiner's sentence where it is stated; an item whose sentence is not found is listed above the
text with the reason, never marked at a guessed place. A scanned action says its text is the program's reading, and
each page opens the paper itself at that page. Beside the text a card per item, opened from its mark, gives the item
a workspace of its own: its state, the examiner's
citations limitation by limitation, a response approach you choose (arguments, amendments, both, cancelling the
claims, a terminal disclaimer where the item allows one, or your own words), and what **Draft the response**
drafts for it: arguments, amendments and statements, each named by what it is. Each is marked as a record
fact (written from the record with no model), suggested text, or text for review; you add it to your
reply, edit it or dismiss it, and anything added can be taken out again. Drafting an item again avoids
what you dismissed, which stays listed with Restore. An argument
saying what a reference does not describe names the claim's words the drafter did not find, shows the
passages it rests on (on a rejection over a combination, the other references' nearest passages too),
and is added only once you say what you reviewed. Arguments on
a section 103 rejection address the combination the examiner proposes, and on a section 102
rejection the single-reference standard. Adding a drafted amendment writes its words into the claim
it names in your proposed claims (filled with the claims in use if you have not typed any), and
choosing to cancel claims marks them canceled; either can be taken out again, and the claims keep a
history of each change. When you have edited that claim by hand, adding the amendment asks first: replace your
wording with the program's text and the amendment, make the change in your wording where its words still fit, or
keep your wording. A drafted amendment that brings in a dependent claim's words names that
claim; one proposing words a claim already recites says so, and adding one to a claim your proposed
claims do not hold tells you its words were not written. A restriction requirement is always listed
as an item to answer.

A rejection over a reference can be compared **side by side, with the pages**: the claim's limitations, the
action's own page at the examiner's discussion of the one selected, the reference's page at each passage cited for
it, and a search of the reference's words. Where another limitation's discussion stands on the action's page shown,
it is a button that selects that limitation. Any passage the examiner cited, a passage your search finds, or a
paragraph of the specification by its number, for the ground as a whole, can be saved for drafting: the drafter is
shown each as your pick, labelled by where it came from, and the item lists what is saved. Where the number the action
prints fetches another inventor's publication, the note saying so takes your record that you read both. Each item also
takes your own notes, never exported or sent to a model, and your mark that you reviewed it, which only you set or
clear and which says when the item's draft has changed since. The open item and its side-by-side view are kept in the
address, so a reload returns to them. Under the two documents, the claims as the action examined them and
every paper of the record as read are each a fold away.

The reply opens with the action ground by ground: each rejection with its claims and references, and a model's
description of what it rests on, each sentence checked against the action by a model of another maker, or else the
examiner's own sentence; it describes the action and never says whether a ground is right. The reply holds your reply
to that action and the checks over it, led by their counts, and reads as a document with its section headings and
what changed since your last export. The remarks are edited where they stand: each paragraph is typed in place and saved by itself,
with bold, italics, underlining, strikethrough, superscript and subscript, and the paragraph styles a reply uses
(body, heading, block quotation, numbered and bulleted list), the same marks Word shows. A paste keeps those marks
and nothing else. A reply, a continuation's claims or a patent draft exported to Word can be kept in step with the
program through its Word add-in: pair it once with a code from Settings, which also adds it to Word on a Mac or on
Windows, and a paragraph or a claim changed in either place reaches the other. In a patent draft each sentence you leave
alone keeps its sources, its check and your review mark, and a changed claim of a nonprovisional asks why before it is
saved. The add-in never removes a claim or a paragraph from the program without asking. Word for Windows opens a
downloaded file in Protected View: press Enable Editing before opening the add-in. Word loads the add-in's page from the program on this computer, with Word's own add-in script
from Microsoft, and keeping the two in step passes the document's words only between Word and the program. A question
asked from Word goes, with the words it is about, to the model you chose for the assistant. Open the program before the
add-in, which Word cannot load while the program is closed. When both copies of a paragraph changed,
the add-in shows both for you to choose. Reply in Word is laid out as a filed response: a running header, a title naming
the rule the reply is filed under (37 CFR 1.111, 1.116, or 1.114 with a request for continued
examination, as you choose after a final action), a caption filled from the file history with a bracketed place
for anything it lacks (the title is read from the papers that state it, or typed in *Matter facts*),
the amendments to the specification, title and abstract you adopted, marked up against the text they
replace, with the abstract on its own sheet, the claim listing marked up from your proposed claims with only what changed marked (a period that
becomes a semicolon is shown in double brackets, and the word before it stays plain), the remarks, a
conclusion and an unsigned signature block. Its introductory comments name the page each section begins on as a page
field, which LibreOffice fills when the file opens and Word when its fields are updated, as printing does; until then
it reads "[page]". Before the file, the program lists what the matter keeps about each item: its approach, what waits
for you, your review mark, saved passages, open notes, whether the reply mentions it, and any citation note; it lists
and never blocks the download. Two sample layouts are built in, and each can be
downloaded as Word to adapt; a reply of yours uploaded as a template gives its own layout instead.
Notes on the reply, on a section or the whole of it, are resolved rather than
deleted, counted beside the export and in Next steps, and never written into the exported reply.

**Continuation claims** run Papers, Embodiments and Claims. With the parent's Patent Center download,
the line above the steps names the parent and its issue date, before or after today, and *Matter
facts* gives its notice of allowance with three months from it, the issue fee paid, and any notice of
abandonment, beside MPEP 211.01(b) on copendency. Embodiments reads the parent's
specification and its claims (or a whole application, read at its claims heading) and lists what
the specification discloses beyond them, each saying how it differs from the parent's claims, or
that it only narrows one, with the specification passage cited for it, for you to verify. With the
parent's file history attached, each is then related to the parent's prosecution record: which
limitations of the claims as allowed it builds on, whether each was in the claims as filed or added in
a round of prosecution, and the examiner's reasons for allowance, every claim, round and quotation
checked against the record. Draft first claims toward one (an
independent claim and two dependents), edit, add, move or remove one claim at a time, or revise them with an instruction of your own
(a revision is taken whole, or one changed claim at a time with Undo, unless it changes the number of claims),
then expand them into a full set of the size and claim types you choose, keeping your reviewed
claims first. Draft straight through finds the embodiments and drafts toward them in one run. Each
embodiment names the paragraph its passage was found at, and those found at one paragraph are listed
together. Critique findings are shown by weight: those the program checked in the text, those for
your review, and notes; a finding the claim text answers is set aside, with one line saying why.
As on a reply, Next steps lists what the matter has left, notes go on a claim or the whole set and
are never exported, the claims' download is recorded so what changed since can be shown, and the
claims keep a history of how they came to be.

**Patent figures**, for utility applications, run Papers and Figures, and every matter has a Figures
tab. A figure starts from a brief, read from the figure the specification's brief description lists or
from a description you type, which you edit and confirm; each brief can show what a draw will give the
model, such as how much of the specification is read first. A model on this machine draws it by default;
you can revise it with an instruction, edit its source, or redraw a figure from a sheet on file, a cited
reference or a picture you upload (a picture goes to a model off this machine only once you agree to it).
The program places every reference character, lead line and number, and lists facts about each sheet
with the part of 37 CFR 1.84 each concerns. A sheet holds the drawing and nothing else, and reviewing
each sheet is yours to do, as it is for everything the program drafts. On a reply, the check panel
shows four checks on the figure numbers of the drawings on file, each with its measured rates, and
**Read the drawings** reads the drawing papers for them; an objection to the drawings offers a
replacement sheet, which the reply in Word attaches. **Try a sample with a drawing objection** opens a
public application's own action objecting to its drawings.

**A provisional specification**, for computer-implemented inventions, runs Papers, Provisional and
Figures. Under Papers you add the disclosure's files, each under what it is: an engineering
disclosure, a code scan's export files, the client's documents and pictures. The Provisional step
starts from claims (up to three first claims read from the disclosure, then broadened part by part,
each part with its support and the other ways around it) and from a plan of the detailed description,
one subsection for each mechanism, which you can change before drafting. The draft is written a
subsection at a time, each statement citing the passages it rests on and read by a second model as it
goes; a statement that model did not pass, or that rests only on a model's reading of a picture,
carries a review mark. The claims step counts the claim set against a plan with the excess-claim fees
a nonprovisional would pay, keeps each claim's earlier versions and a map of its numbers, and offers a
claim in its other types. Beside the detailed description, the draft writes a background from the
client's account, a summary covering each independent claim, definitions of the claim terms once
claims are approved, and one example followed through the subject's steps; once the Figures step holds
figures, each figure's line introduces it where the part planned around it begins. Questions for the
client sit beside the draft, with your own disclosure form's if you load one, and their answers are placed in a revision you choose
to use. A specification of yours can give the section order and headings, kept for every new
provisional if you choose. The draft downloads as a working draft and a clean specification in Word,
and can become the matter's specification, which the Figures step reads.

**A nonprovisional application** runs Papers, Nonprovisional and Figures, from the same kinds of
disclosure on the same drafting step, and adds: the inventors by name and each one's account, a filed
provisional's facts, the dates that follow from them and its text carried into the draft, each inventor's approval and contribution by
claim, the claims read against the specification by a model of another maker, the claims and the draft
read against the filed provisional, a formatted copy in Word with the format checks it meets, and the
values for the USPTO's forms with every open point, as a packet, with the data sheet, each
declaration and the fee transmittal set out in Word to transfer to the USPTO's own forms; the program
signs nothing and sends nothing.

**Try the sample** for a reply opens a public non-final rejection already read, application
18/023,186, with its action and cited references side by side and a reply already drafted for each
item: one saved run of the program, labelled with the model and the day, so you can see what drafting
produces before setting up a model. Each part is yours to add, edit or dismiss, and drafting an item
again replaces it with your own model's. **Try a sample with double patenting** opens 18/541,216 the
same way.

**When a cited number fetches another inventor's publication**, the citation says so, and drafting
leaves that publication's words out until you record that you read both, or give the number of the
reference the action means, which the program fetches and drafts from. The sample's action prints such
a number for Thompson, and its saved reply was drafted from the reference named for it.

**The conversation** sits below every step. You ask in your own words, and the tool selects one
of its passes and runs it:

| You ask about | It runs |
|---|---|
| what the specification discloses that the claims do not reach | Find what the specification discloses beyond the parent's claims |
| how to broaden what you already claim | Find broader scope in what you already claim |
| another application around the same claim center, framed differently | Keep this claim center and recast it |
| drafting claims to the directions you have chosen | Draft continuation claims |
| whether a claim set is correct | Find defects in a claim set, or Review drafting craft |
| whether a limitation is narrowing you for nothing | Find scope you are giving away |
| rewriting a set | Fix flagged defects, or Polish a clean set |
| what each of the matter's files states, question by question or file by file | Digest the files |

The broadening pass works through six moves against your existing claims: who performs the
reciprocal or downstream operation, which limitations are one implementation rather than the
invention, whether a per-element step can be an aggregate, whether the artifact the process
produces can be claimed instead, which phase of the system's life the claims do not recite, and which other
disclosed product could perform the same role.

The continuation directions it finds are listed beside the conversation, each labelled with
whether its supporting quote was located verbatim in your specification, and each removable if
you disagree with it. Directions you keep are what the drafting pass writes claims to, so the
set of claims you get is the set you chose.

**A digest** reads every file of the matter, the file history, the specification and your own
documents, and writes statements of what each one states. Each statement names the paper it comes
from and stands above the passage it rests on, found in the paper's own words by the program and read
by a checking model of another maker before it is shown. Read it **By question**, the statements
grouped under the question each group answers: each paper's statements are grouped on their own, an
examiner's passage with the ground and references of the item it sits in, and groups of different
papers that the checking model reads as answering one question are joined under it, each group still
named by its paper; or **By file**, where the program's summaries sit at
each level: the matter in brief and the matter's summary at the top, each round of the file history
(what each side raised and how the other answered) under its heading, and each file's and each
part's summary under its own line. Every summary sentence is written from the level beneath it,
cites what it rests on, and is read by the checking model; what the checks set aside is counted, not
shown. A sentence that says a paper is silent on something, or a summary sentence holding a number,
a date or a claim number the sentences it cites may not hold, is held: its passage's words are shown
beside a button that releases the program's sentence, and a release can be taken back. A sentence
that restates what a paper says about the law, a ruling or a reference is shown like any other
statement the checking model reads as faithful. **What the reading did not reach** shows, file by
file, the text no statement rests on, and **Export to Word** writes the digest as a document. A
digest runs on the proposing and checking models unless Settings names others, and a long file
history takes many model calls. Every sentence reports what a paper states; none is a reading of a
rejection or a forecast.

The **Prosecution record**, beside the steps, shows the matter and each round as the program reads
them from the papers, with no digest run: each line says what a paper states or prints and opens onto
the words it rests on. A ground a later action does not state is shown as not stated, never as
withdrawn, and nothing there is taken from the remarks: read them for what the applicant argued.

Every step shares the rest: drag-drop or paste, model selection from what this machine can
actually reach, light and dark themes following your system preference, and licence-key
activation.

**What the tool never does** is tell you whether anything is patentable, novel, non-obvious or
eligible. It drafts claim language and reports on drafting quality against the specification
you supply. Every output is for a registered practitioner to check and decide on.

The server binds to `127.0.0.1` only (localhost, not network-accessible), and it answers only a
browser the program has signed in, which keeps it from other accounts on the computer and from web
pages in your browser; Web UI above says what that does not cover. Your inputs
(spec, parent claims, drafts) stay on your machine; they are sent to the LLM provider you
configure, and a patent search you ask for sends its query, which describes the invention, to
the search service you chose (SerpApi, or your own Google Cloud project). The web UI loads everything it needs, including the Alpine.js
library, from this program, so the browser makes no request to any other site and the web
UI works with no network access. With a local model and no paid licence it runs fully offline,
apart from what you ask it to fetch or install (an update, a cited reference, a search, a model,
or OCR through your own Homebrew on a Mac) and its usage reports; with a paid
licence it additionally makes the monthly licence-renewal call described under Setup, which
`CD_NO_LICENSE_RENEWAL=1` disables.

**Usage reports.** A release build reports how the program is used: which steps run, how long
they take and whether they finish, with the hour of use and the time zone, under a random install
number that is not tied to you. A report never carries a specification, a claim, a file name, a
matter, model output or an error message: only counts and values from a fixed list. Nothing is
sent until the notice the web interface shows on first launch has been dismissed. Offline mode
and `CD_NO_LICENSE_RENEWAL=1` hold the reports on this machine and send them once they are off;
`DO_NOT_TRACK=1` stops reporting and deletes what is stored, and so does a licence or an IT
department's `ForceOfflineMode` policy. `patent-practitioner telemetry show` prints what is
waiting to be sent. An air-gapped firm should set `ForceOfflineMode` by policy, or run with
`DO_NOT_TRACK=1` and `CD_NO_LICENSE_RENEWAL=1`, with a long-dated token issued out of band.

## Updating

Nothing checks for updates on its own unless you ask it to. When you want to know, press
**Check for updates** in Settings, or run:

```
patent-practitioner update --check
patent-practitioner update           # asks before installing
patent-practitioner update --yes     # installs without asking
```

The check is one request to github.com that carries nothing about you or your matters; GitHub
sees an ordinary web request. Offline mode (`CD_NO_LICENSE_RENEWAL=1`) refuses it.

Settings also has a switch, off until you turn it on, that makes the same check each time the
app opens and shows a link in the header when a newer release exists. It never installs anything
by itself.

Before anything is replaced, the release's `checksums.txt` must carry a valid signature from
the key built into your copy, the download must match its checksum, a Mac download must carry
Apple's signature for this publisher and pass Gatekeeper, and the new program must report the
version it was fetched as. If any check fails, nothing changes and the error says so; download
the new version from the releases page instead. The Mac app is replaced whole, and from the web
interface it restarts itself and the page reloads when the new version is running.

## For IT departments

A firm's IT department can enforce five settings rather than trust them: models on this machine
only, no update check, offline mode, the firm's own model server, and no fetching of cited
references or patent searches. They are set through Group
Policy or Intune on Windows and a configuration profile on a Mac, and a practitioner cannot change
them. The keys and where to set them are on [patentcontinuation.com/security](https://patentcontinuation.com/security).

## License keys

Keys are Ed25519-signed, offline-verified, and stored locally in
`~/.patent-practitioner/config.json`. Verification stays offline: the signature is checked
against a public key compiled into the binary, with no network involved. What is networked is
ACQUISITION, not verification, and only for a subscription: the binary fetches a replacement
token when the current one nears expiry, so you run `activate` once rather than every month. Multiple keys can be activated; each key's tier is
verified and reported. **As of 2026-07-21 the tier is reported but does not yet gate any
feature: the free/paid paywall is deferred, so all features are available today.**

```bash
./patent-practitioner license             # show license status and capabilities
./patent-practitioner activate --key <your-key>   # activate a key
```

**Note:** release builds embed the licence verification public key (since v0.1.1);
dev builds do not, and skip verification. **In neither case is any feature gated:**
nothing is currently sold, and a key verifies and reports a tier without changing what the
tool will do, apart from stopping usage reports.

### The knobs that matter

- `--model` selects the model and the routing (no default is assumed; name one).
  A **colon** tag (`qwen3:32b`) is a local Ollama model; a **slash** slug
  (`openai/gpt-5.5`,
  `anthropic/claude-opus-4-8`) or a recognized remote prefix (`claude-`, `gemini-`,
  `grok-`, `gpt-`, `chatgpt`, or an o-series name) routes to OpenRouter (a bare
  `gpt-5.5` is rewritten to `openai/gpt-5.5`). Ambiguous bare names that exist in
  both worlds (`llama`, `qwen`, `deepseek`, `mistral`) default to LOCAL; add the
  `vendor/name` slash form to force one remote. If a bare name is not a pulled
  local model, the error hints at the remote form. See
  [`docs/models.md`](docs/models.md).
- `--revise-loops N` is how many critic/revise passes are ALLOWED; each pass costs two more
  model calls. It defaults to the count saved in the web interface under Settings, Drafting,
  which is 1 until changed, so the command line and the web interface revise alike. `0` gives the raw first-pass draft. The loop stops early when
  the critic finds nothing, or when a pass stops reducing what it finds, so fewer passes than
  you allowed is the normal outcome. With `--json`, `revise_loops` reports how many revisions
  were actually adopted, alongside `revise_loops_run`, `revise_loops_discarded` and
  `revise_loops_configured`; a pass whose answer could not be read as claims keeps the previous claims
- **The critic runs on its own model.** By default it is the draft model; set
  `CRITIC_MODEL` (or `critique --model`) to make the revise loop cross-family.
  Gotcha worth stating: if you draft on a large-window remote model but leave the
  critic on a small local default, the critic can choke on a big spec. Point the
  critic at a model that also fits the spec.
- `--max-tokens` / `MAX_COMPLETION_TOKENS` (default 16000) is the per-call
  completion cap. Two deadlines bound a run and they are related rather than set
  separately: `CD_REQUEST_TIMEOUT_SECONDS` (default 1200, twenty minutes) is each
  model call's, and the whole run's is derived from it so that one call and one
  retry always fit, which is 45 minutes at the default; a command that makes many
  calls in sequence (`panel`, `examiner-lens`) counts them. `--timeout` and
  `CD_RUN_TIMEOUT_SECONDS` override the second. The error says which one stopped
  a run: "after 2 attempts, each timing out" is a call, and a bare "context
  deadline exceeded" is the run.
- Keys come from the environment first, then from `~/.patent-practitioner/config.json`
  (mode 0600), never from a flag and never from a log. Each cloud provider has its
  own key, `OPENROUTER_API_KEY`, `OPENAI_API_KEY` and `ANTHROPIC_API_KEY`, and you
  need only the ones you actually use. The environment always wins, so exporting a
  variable overrides whatever is saved in the file.
- `--json` emits a structured envelope on stdout instead of plain text. For `draft` it now
  also carries the **targets** the drafting was aimed at, each with the result of looking for
  its supporting quote: located, absent, quoted from the parent claims rather than the
  specification, and so on, with a sentence saying what that points at.
- **Every run reports how much of your specification it read**, as a percentage and the
  largest stretch nothing cited. The tool could always tell you a proposed direction was
  fabricated; this is what tells you it never looked at part of the document.
- **How many model calls run at once** (a panel's rounds and its adversarial pass, a reply's items,
  `compare`, `figure brief`, a question's record re-reads): one at a time on a model server you run,
  unless Settings (under Model servers and advanced) says it runs more or the server declares its slots;
  ten at once at a remote provider, where a refused (rate-limited) request is waited on and asked again,
  and counted in the run's usage. A panel on your own server runs model by model, so each model loads once.
  `CD_CONCURRENCY` overrides both. Run `bench` before raising the local number: on a server
  that queues requests, more at once buys no speed and raises peak memory.
- `CD_WINDOW_LARGE_SPECS=1` reads a specification too large for your model in overlapping
  windows instead of refusing. **Off by default**, because a model that can hold the whole
  document should get the whole document, and windowing costs attention that overlapping
  does not give back. It is for when the alternative is not running at all. A windowed run
  **says so while it runs** and reports how many windows produced nothing, because a degraded
  run should not be mistaken for an ordinary one and a window that quietly produces nothing
  leaves a result that looks clean and is smaller than it should be. If every window fails,
  the run fails: a model server that was unreachable throughout must not read as a
  specification with nothing left to claim.
- `CD_NO_BROWSER=1` stops the tool opening a browser window, which matters if you script it.
- `CD_IDLE_QUIT_SECONDS` (default 30) is how long the web interface keeps running once no
  browser tab shows it; it quits then, or once nothing it was running is left. It never quits
  on its own before a tab has opened it, so a scripted `serve` keeps running until it is stopped.
- `CD_NO_LICENSE_RENEWAL=1` disables license renewal, described under Setup, refuses update
  checks (see Updating), and holds usage reports on this machine until it is unset. The checks
  at launch for an update and for new papers at the USPTO run only when turned on in Settings.
- `DO_NOT_TRACK=1` stops usage reporting and deletes the install number and anything queued
  (see Usage reports, above).

**Model choice matters more than it looks, and context is the first filter.**
A specification is ~1 token per 4 characters and the whole thing goes into the
prompt, so a model whose window is smaller than the spec **silently truncates
its input** and drafts from a spec it never fully saw. A 124k-character spec is
~31k tokens, which rules out every 32k-40k model no matter how well it drafts.

Measured results for the models available locally, including which ones fail
outright, are in [`docs/models.md`](docs/models.md). Thinking models (qwen3,
glm, deepseek-r1) are handled: the binary disables thinking so the completion
budget buys claim text rather than discarded reasoning.

Remote models via OpenRouter work too (`--model anthropic/claude-opus-4-8` with
`OPENROUTER_API_KEY` set), but the spec then leaves your machine. Use a local
model for anything unpublished or privileged. Note the local path costs more than
speed: on real specs, local models draft well-grounded but strategically flatter
claims than frontier models, so treat a local draft's claim aim as a first pass.

## Honest maturity

This is **Beta**, not a finished product. The originating experiment's
conclusions still hold: the pipeline drafts real, well-formed, spec-grounded
continuation claims, but a **single AI judge cannot reliably rank drafters**, the
revise loop is a modest positive, and only a multi-model panel gives a stable
read. Treat output as drafting *input* for a practitioner, never as filing-ready
and never as a legal determination.

The licensing system's **verification and reporting are implemented; feature gating is
deferred**. All features are available in every build, including release builds.

**The reason changed with v0.1.1 and the distinction is worth stating plainly**, because
the conclusion is the same and the mechanism is not. Until then, release builds carried no
public key, and a build with no key treats every feature as available. Release builds now
embed the key. What keeps every feature available is no longer the missing key: it is that
**no feature is gated on a capability**, and that the free allowance is undecided rather
than set. A key verifies and reports a tier; it does not change what the tool will do, apart from stopping
usage reports.

## License

Proprietary. All rights reserved. Not open source. The binary is distributed
freely; the source is not published.
