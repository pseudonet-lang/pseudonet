# Pseudo.NET

Write **free-form pseudocode** (English, French, Spanish, Chinese… no imposed syntax) and run it as a program:
a language model reads it and the compiler turns it into C#. By default the model is **local**
([Ollama](https://ollama.com)): no account, no API key, nothing leaves your machine.

## You're using it? Tell me

Pseudo.NET is made by one person and has no telemetry: if you don't say so, I never know you exist.
Even one line helps: what worked, what broke, what programs you or your class write.

- **Leave a word:** https://github.com/pseudonet-lang/pseudonet/discussions (English or French)
- **For teachers**, what it does and does not do, with test results: https://pseudonet-lang.github.io/educators/

## What you get

- **PseudoCode**: console projects, ideal for algorithms and teaching.
- **PseudrawCode**: window projects with drawing, keyboard and timer, for small games.
- Six ready-to-run samples as project templates: **Snake, Tetris, Bounce, Primes, Bubble sort, Guess the number**.
  They ship their pre-computed answer, so the first run needs no model at all.

## Requirements

- Visual Studio 2026 (tested). Visual Studio 2022 is targeted but not yet tested.
- For your own programs, either:
  - [Ollama](https://ollama.com) with the model pulled once (about 5 GB): `ollama pull qwen2.5-coder:7b`, or
  - a **free [OpenRouter](https://openrouter.ai) key**, set up in about ten minutes:
    [guide](https://github.com/pseudonet-lang/pseudonet#optional-a-remote-model-instead-of-ollama).
    Your pseudocode is then **sent to that service**; the compiler warns each time it sends something.

## Getting started

*File → New → Project*, search **Pseudo**, choose a template, press **F5**.

## Does a wrong program stay wrong?

For a debugging exercise, the compiler must keep the student's mistakes. In our test of eight deliberately wrong
programs, the default local model kept the mistake in 7, and repaired one where a comment stated the expected result.
So do not write the expected output in a comment, and read the generated C# when the output surprises you.
Details: [fidelity test](https://github.com/pseudonet-lang/pseudonet/tree/main/docs/examples/faithfulness).

## Links

- Website (English / Français): https://pseudonet-lang.github.io/
- Source code and issues: https://github.com/pseudonet-lang/pseudonet
- `dotnet new` templates (no Visual Studio needed): `dotnet new install PseudoNet.Templates`

## Free and open source

MIT license. If it helps you or your students, a voluntary donation to say thanks is welcome (link in the
repository README). Never required.
