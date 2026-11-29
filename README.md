# Pseudo.NET

**Write pseudocode in your own words. Get a running program.**

Pseudo.NET compiles *free-form* pseudocode to C# using a **local** language model ([Ollama](https://ollama.com)).
There is no imposed syntax: write in English, French, Spanish, Chinese… with braces, with indentation only, or just
sentences. No account, no API key, nothing leaves your machine.

> **Note:** the extension does not include the language model that reads your pseudocode. It needs [Ollama](https://ollama.com) and a model of about 5 GB installed on your computer, or, optionally, a free [OpenRouter](https://openrouter.ai) key instead ([see how](#optional-a-remote-model-instead-of-ollama); your pseudocode is then sent to that service). The ready-made samples run without either.

[Français](README.fr.md) · [Samples gallery](https://pseudonet-lang.github.io/gallery/) · [Marketplace](https://marketplace.visualstudio.com/items?itemName=pseudonet-lang.pseudonet) · [Website](https://pseudonet-lang.github.io/) · [Support the project](#support)

![Tetris written in pseudocode](docs/demo-tetris.gif)

## What it looks like

```text
We want to find all the prime numbers up to 50.

primes = a new list

define whether counter is prime, which returns a boolean
	isPrime = true
	if counter is less than 2 then
		isPrime = false
	repeat divisor from 2 to 50
		if divisor is less than counter then
			remainder = counter modulo divisor
			if remainder is equal to 0 then
				isPrime = false
	return isPrime

repeat counter from 2 to 50
	candidate = whether counter is prime
	if candidate then
		add counter to primes

print the text "Prime numbers up to 50:"
for each number in primes
	print number
```

The same program works written in French (`définir est-ce que compteur est premier…`), or any other language
the model understands. Tabs, braces or plain sentences: the compiler does not care.

## Two project types

| Template | Produces | Good for |
|---|---|---|
| **PseudoCode** | Console application | algorithms, teaching, exercises |
| **PseudrawCode** | Window (WinForms): drawing, keyboard, timer | small games, animations |

Six ready-to-run samples ship as project templates: **Snake, Tetris, Bounce, Primes, Bubble sort, Guess the number**.
They carry their pre-computed answer, so the *first run needs no Ollama at all*.

## Why

Agents write code now, yet people still need to learn to *think* algorithmically. Pseudocode is the classic way to
teach it, but it has never been executable. Pseudo.NET makes it executable without taking away its freedom, and the
generated C# is a real program the learner can open and read afterwards.

## Install

1. Install **Visual Studio 2026** (Community is fine). Visual Studio 2022 is intended to work but is not tested yet.
2. Install **[Ollama](https://ollama.com)** and pull the model once (about 5 GB), or use a free remote model instead ([see below](#optional-a-remote-model-instead-of-ollama)):
   ```bash
   ollama pull qwen2.5-coder:7b
   ```
3. Install the extension from the **[Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=pseudonet-lang.pseudonet)**, or directly in Visual Studio:
   *Extensions → Manage Extensions* → search **Pseudo.NET** → *Install*. (Alternatively, download
   `PseudoNet.Vsix.vsix` from the [Releases](../../releases) page and double-click it.)
4. *File → New → Project* → search **Pseudo** → pick *PseudoCode*, *PseudrawCode* or a sample. Press **F5**.

### Or from the command line (any editor, .NET 8+ SDK)

```bash
dotnet new install PseudoNet.Templates
dotnet new pseudocode -n Hello
cd Hello
dotnet run
```

Short names: `pseudocode`, `pseudrawcode` (Windows), and the samples `pseudo-snake`, `pseudo-tetris`, `pseudo-bounce`,
`pseudo-primes`, `pseudo-bubble-sort`, `pseudo-guess-number`. The compiler itself is the NuGet package
`PseudoNet.Build`, usable from any SDK project that contains `.pseudo` files.

## How it works

```
.pseudo → local LLM → JSON AST → validation / repair → C# → your normal build
```

- Answers are **cached** (by pseudocode hash) in `%LOCALAPPDATA%\PseudoNet\cache`: an unchanged program never calls
  the model again, and a rebuild is instant.
- The AST is validated; if the model slips, the compiler asks it to correct itself (max 2 rounds), and warns otherwise.
- The generated C# is hidden by default; an option makes it visible and editable.
- Compiler messages are localized; colour and key names (`rouge`, `gauche`, `红色`…) have per-language tables in
  [`PseudoNet.Compiler/PseudoNet.Compiler/Colors`](PseudoNet.Compiler/PseudoNet.Compiler/Colors) and
  `Keys`: adding your own language is a JSON file.

## Optional: a remote model instead of Ollama

By default nothing leaves your computer. If you would rather not install Ollama and its 5 GB model (to try the
language, for instance), the compiler can ask a remote model instead, including a free one.

> **Your pseudocode is then sent to that service.** Everything in the `.pseudo` file leaves your computer, and is
> subject to the provider's own terms; with OpenRouter, it goes to OpenRouter and to the provider of the model. If
> students write the programs, decide whether that is acceptable for them before turning this on. The compiler
> prints a warning (`PSEUDO008`) naming the destination each time it actually sends something; answers already in
> the cache are not sent again.

### Free, in about ten minutes: OpenRouter

1. Create an account on [openrouter.ai](https://openrouter.ai), then **Keys > Create Key**. Copy the key (it starts
   with `sk-or-`); it is shown only once.
2. In a Windows terminal, run these four commands (paste your key in the last one):
   ```
   setx PSEUDONET_PROVIDER openai
   setx PSEUDONET_API_URL https://openrouter.ai/api/v1
   setx PSEUDONET_MODEL nvidia/nemotron-3.5-lightning:free
   setx PSEUDONET_API_KEY "sk-or-your-key"
   ```
3. Restart Visual Studio (or open a new terminal if you use `dotnet run`) so it sees the variables.
4. Create a PseudoCode project, write your program, build. A new program takes about 20 to 60 seconds; an unchanged
   one is instant.

What we measured with `nvidia/nemotron-3.5-lightning:free` (29 November 2026, one run each): the
[fidelity test](docs/examples/faithfulness) **8 of 8** (every deliberately wrong program stays wrong; the local
default model gets 7 of 8) and the [AP CSP-style programs](docs/examples/ap-csp-style) **6 of 10** (local default:
5 of 10).

Limits of the free route:
- Free models have a daily request limit and can be saturated at busy times: then retry later, or pick another
  model whose name ends in `:free` on [openrouter.ai/models](https://openrouter.ai/models). Google's free Gemma
  models were rate-limited on every attempt over two days of testing.
- The list of free models changes; the one above may disappear.
- `setx` stores the key in your Windows user environment. Revoke it in OpenRouter when you no longer need it.

### All the settings

| Variable | Meaning |
|---|---|
| `PSEUDONET_PROVIDER` | `anthropic` (Claude API) or `openai` (OpenAI, or any OpenAI-compatible API such as OpenRouter). Unset = Ollama. |
| `PSEUDONET_API_KEY` | your API key (or `ANTHROPIC_API_KEY` / `OPENAI_API_KEY`). Only read from the environment, never written anywhere. |
| `PSEUDONET_MODEL` | the model name. Default `claude-haiku-5-5` with `anthropic`; required with `openai`. |
| `PSEUDONET_API_URL` | optional base URL; for an OpenAI-compatible service, up to `/v1` (e.g. `https://openrouter.ai/api/v1`). |

With a paid key (Claude, OpenAI...), each call is billed by the provider. `PseudoNet.Compiler --check-ollama` checks
the configuration without sending anything. Answers are cached separately per provider and model. Among remote
models, only `nvidia/nemotron-3.5-lightning:free` has been measured so far.

## Repository layout

| Folder | Contents |
|---|---|
| `PseudoNet.Compiler` | the compiler (F#, .NET 8) |
| `PseudoNet.Build` | the `PseudoNet.Build` NuGet package (MSBuild targets + compiler) |
| `PseudoNet.Templates` | the 2 base templates + 6 generated sample templates (Visual Studio) |
| `PseudoNet.DotnetNew` | the same templates as a `dotnet new` pack (`PseudoNet.Templates` NuGet package) |
| `PseudoNet.Samples` | sample catalog + `verify-samples.ps1` regression check |
| `PseudoNet.Vsix` | the Visual Studio extension |
| `docs` | notes for contributors and for publishing |

The presentation website lives in its own folder/repository, separate from this solution.

## Honest limits

- A 7B local model is good, not perfect. Very large or very ambiguous programs may need rewording; the validator
  and correction loop reduce this but cannot remove it.
- **A wrong program is usually kept wrong, but not always.** Pseudo.NET should transcribe a student's logic, bugs
  included, so that the student sees it fail. We tested this with
  [six deliberately wrong programs](docs/examples/faithfulness) (off-by-one loop, wrong comparison, inverted test,
  `return` inside a loop, operator precedence...). The default model kept the bug in five of them. In the sixth, a
  running total that is never reset, a comment stating the goal ("print 6, 12, 18") made the model quietly repair the
  code; the same program without that comment was kept wrong (a seventh test). So for debugging exercises, **do not write the expected
  result in a comment**, and when the output surprises you, read the generated C# (the option that makes it visible).
  The larger `qwen2.5-coder:14b` model (9 GB, slower; `PSEUDONET_MODEL=qwen2.5-coder:14b`) kept every bug. This
  is one run of a small test, not a guarantee.
- Windows + Visual Studio only for now.
- First generation of a *new* program takes seconds to minutes depending on your hardware.

## Feedback

Questions, ideas, programs that break or that you would like as samples: [start a discussion](https://github.com/pseudonet-lang/pseudonet/discussions).

## Support

Pseudo.NET is free and MIT-licensed, and will stay that way. If it helped you or your students and you would like to
say thanks for the idea, a voluntary donation is very welcome, never required:

**[Support on Ko-fi](https://ko-fi.com/pseudonetlang)** (PayPal or card)

Stars, bug reports, new language tables and sample programs help just as much.

## License

[MIT](LICENSE.txt) © 2026 Malek AIT OUARET
