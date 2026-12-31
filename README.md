# wang-kaimer-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m wang_kaimer_kit.cli --help
```

```python
from wang_kaimer_kit.core import WangKaimerTool

tool = WangKaimerTool()
print(tool)
```

## Layout

```
wang_kaimer_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 wang-kaimer
