# puddingMoon

> **Status: discontinued.** Last commit: July 2025. It stays public as a record of my first attempt at building a programming language, not as something usable.

puddingMoon was my **first attempt at designing a programming language**, written as a hobby, in Lua, with **no libraries at all**: no parser generator, no LPeg, no third-party code. Only the Lua 5.4 standard library (string patterns, `load`, metatables). Every module in this repo is one I wrote. The source files use the extension `.pud`.

## The language idea

Declarations with explicit types, in a `name: type = value` style:

```
a:int   = 0
b:float = 1
name :string = "davi"

soma: int = function(a: int, b: int)
    return a + b
end
```

(These are the files in [`src/tests/`](src/tests/).)

## How far it got

**It never ran a program.** What exists is the front end of an interpreter: it *recognizes* declarations and turns them into tokens. Nothing evaluates expressions, checks types, or executes code. I stopped before writing the part that would make it a language.

It went through two approaches, in this order:

### 1. Line-based interpreter (`backup/`)
Reads a `.pud` file line by line and uses Lua patterns to recognize typed variables and typed functions, builds a token for each, and stores them in a global environment table.

```sh
cd backup/src
lua -e 'package.path="./?.lua;"..package.path' -e '
local I = require("interpreter")
local f = I.getFile("../../src/tests/Test Function.pud")
for _, t in ipairs(I.interpret(f)) do print(t) end
I.closeFile(f)'
```
```
Token (1: var, 2: n1, 3: int, 4: 2)
Token (1: function, 2: soma, 3: int, 4: (a: int, b: int), 5: return a + b)
```

This is the part that works. The type annotation is only stored as text: `x:int = 'abc' + 1` is accepted, and every value is kept as a raw string.

### 2. Pattern-based block extractor (`src/`)
A rewrite that scans a whole script (not line by line) with named patterns (`var`, `function`, `call_function`) and a brace matcher (`find_block`) to extract blocks. It also changed the function syntax to `name(args)=>{ body }`. It gets there by tokenizing blocks into "tokens", obfuscating them with a byte-shift cipher, and decoding them back with `load`.

```sh
cd src
lua -e 'package.path="./?.lua;"..package.path' -e 'require("patterns")'
```
Requiring `patterns.lua` runs its built-in self-test (`DEBUG` defaults to `true`) and prints the log.

## Layout

```
src/                       second approach
  patterns.lua             named patterns, find_block, extract_blocks
  tokens.lua               create/validate tokens (serialize + byte-shift "crypt")
  serializer.lua           table -> Lua source string
  runtime.lua              round-robin runner of load()-ed snippets
  rules.lua                stub
  log.lua                  tiny logger
  tests/*.pud              sample programs in the typed syntax

backup/src/                first approach, set aside in the July refactor
  interpreter.lua          line-based recognition of typed vars and functions
  tokens.lua               var / function token constructors
  environment.lua          global table of declared names
  interfaces.lua           property-type contracts (defined, never used)
  runner.lua               loads a .pud, interprets it, saves the log
  log.lua                  logger with assert

dockerfile, docker-compose.yaml   a Lua 5.4 container with ./src mounted (untested here)
```

## Known limitations

Verified by running the code:

- **No evaluation, no type checking, no execution** (see above). Both approaches stop at tokens.
- **The two approaches disagree.** The `.pud` samples use the typed syntax of the first interpreter; the second approach uses a different function syntax (`=>{ }`) and nothing in `src/` handles the typed one.
- **`extract_blocks` is not deterministic.** It iterates the patterns with `pairs()`, so the result depends on iteration order: sometimes `sum(a, b)=>{ ... }` is recognized as a function, sometimes its `sum(a, b)` prefix is tokenized as a function call instead. (Over 12 runs of the self-test, both outcomes appeared.)
- **Tokens only live inside one process.** The "encryption" key is generated randomly at load time, so a token created in one run cannot be decoded in the next. It is obfuscation, not security.
- **Tokens break on double quotes.** The serializer does not escape strings and `validate` rebuilds the token with `load`, so a function body containing `"` fails to decode. The same `load` design would also be unsafe with untrusted input.
- **`interfaces.lua` is dead code**, and `rules.lua` is an empty stub.
- **Logs were committed** (`src/logs/log`, `backup/src/logs/log`): only parser output, but they don't belong in the repo.

## What this project touched

Tokenizing text with Lua patterns, and where patterns stop being enough (nested blocks, quotes, ambiguity between rules); a hand-written brace matcher; a global environment/symbol table; a small scheduler; and the groundwork a language still needs beyond this point: a real lexer, a parser that builds a syntax tree, and an evaluator.

## License

MIT, Copyright (c) 2025 Davi dos Santos Passos. See [`LICENSE`](LICENSE).
