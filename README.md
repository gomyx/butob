# butob

Small Python command for header typ across JSON Web Tokens, written so the output can be committed and diffed.

butob - header typ for JSON Web Tokens, in Python

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)

## Getting it

```sh
pip install git+https://github.com/gomyx/butob
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m butob sample.jwt
```

From code:

```python
from main import run

code = run(["--write", "sample.jwt"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--silent` | suppress output; rely on the exit code |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: the payload is only encoded, not encrypted, unless it is a JWE. Also, exp, nbf and iat are seconds since the epoch, not milliseconds.

## What it catches

- Clock skew between issuer and verifier needs a small leeway.
- Alg none must be rejected, or anyone can forge a token.
- Base64url drops padding, so standard base64 decoders may fail.
- HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**How big can inputs be?**
Inputs are processed token by token, so size is bounded by disk, not memory.


## Helping out

Bug reports with a tiny reproducing token get fixed first.

## Notes on JSON Web Tokens

The payload is only encoded, not encrypted, unless it is a JWE. Exp, nbf and iat are seconds since the epoch, not milliseconds. Clock skew between issuer and verifier needs a small leeway. Alg none must be rejected, or anyone can forge a token. Base64url drops padding, so standard base64 decoders may fail. HS256 and RS256 confusion lets a public key be used as an HMAC secret.

## Sample output

```
butob [repair] token #1: the payload is only encoded, not encrypted, unless it is a J
butob [repair] token #2: exp, nbf and iat are seconds since the epoch, not millisecon
butob [repair] token #3: clock skew between issuer and verifier needs a small leeway
butob [note] token #4: alg none must be rejected, or anyone can forge a token
butob [repair] token #5: base64url drops padding, so standard base64 decoders may fai
butob [pass] token #6: HS256 and RS256 confusion lets a public key be used as an HM
butob [note] token #7: the payload is only encoded, not encrypted, unless it is a J
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Strict by default, with flags to loosen. Flags only, no config file. Ambiguity is reported, never guessed.

## History

- main: work in progress.
