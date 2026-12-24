# butob guide

Small Python command for header typ across JSON Web Tokens, written so the output can be committed and diffed.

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
