<!-- written by rook -->
# CLI Integration — Hermes Agent ↔ Trail Guide

How Trail Guide commands are wired into Hermes Agent (CLI + gateway).

## Adding a new slash command

Three touchpoints:

1. **`hermes_cli/commands.py`** — register a `CommandDef` in `COMMAND_REGISTRY` list
   ```python
   CommandDef("focus", "Description here", "Category"),  # category is plain string, no index
   ```
   The `_build_command_lookup()` function auto-indexes name + aliases.

2. **`cli.py`** — add dispatch branch in `HermesCLI.process_command()`):
   ```python
   elif canonical == "focus":
       self._handle_focus_command(cmd_original)
   ```
   Then implement the handler method on the class:
   ```python
   def _handle_focus_command(self, cmd_original: str) -> bool:
       # parse args, call helpers, print via _cprint() or _assistant_copy_text()
       return True
   ```

3. **`gateway/run.py`** — add dispatch branch in `GatewayRunner.run()` before agent handoff:
   ```python
   if canonical == "focus":
       return await self._handle_focus_command(event)
   ```
   Handler returns `str` (raw text, no telegramify for markdown preservation).

## Vault path resolution

```python
def _resolve_vault_path() -> str | None:
    """Return Obsidian vault root, or None."""
    vault = os.environ.get("OBSIDIAN_VAULT_PATH")
    if vault and Path(vault).is_dir():
        return vault
    default = Path.home() / "tooknotes"
    return str(default) if default.is_dir() else None
```

Always checks env var first, falls back to `~/tooknotes/`. Never creates dirs.

## Hindsight focus data

Location: `<vault>/<YYYY-season>/<class_lowercase>/tg-sessions/_status.md`

Semester sort key: `(year, season_rank)` where spring=1, summer=2, fall=3, winter=4.

### Semester matching — strict regex only

```python
_SEMESTER_RE = re.compile(r"^(\d{4})-(spring|summer|fall|winter)$")
```

Only canonical `YYYY-season` dirs are scanned. Non-canonical names (e.g. `LLM-notes`, `Fall2025`, `2025-Fall`) are silently skipped by `_semester_sort_key()` returning `None`. Do NOT add fuzzy directory-matching fallbacks — a non-canonical name means "not part of the semester index," not "the user made a typo."

### Three-way decision tree for `read_hindsight_focus`

The function returns one of exactly three outcomes:

| Scenario | Return |
|----------|--------|
| 0 class folders found in any semester | `"Class 'X' not found..."` — prompts user to run intake |
| Class folder(s) exist but no `_status.md` | `"No synthesis yet..."` — lists available semesters, notes tg-rook schedule |
| `_status.md` hit | File content verbatim |

**No extraction, no filtering, no fallback.** Return the file body as-is. Do not use `_extract_focus_section` or limit to first-N characters. The content may include YAML frontmatter delimiters (`---`) at the top; return those verbatim — the consumer (Telegram or Obsidian) handles rendering.

### Multi-semester collision

When `_status.md` exists in more than one semester for the same class:
- Return the **newest** semester's content (sorted by `(year, season_rank)` descending)
- Append footer: `"\n\n— also available: <sem1>, <sem2> (showing newest: <picked>)"`
- Only append the footer when `len(status_hits) > 1`

### Character truncation

If output exceeds 3800 chars, truncate at char 3750 and append:
```
\n\n— truncated, open vault for full —
```

### Gateway vs CLI differences

| Aspect | CLI handler | Gateway handler |
|--------|-------------|-----------------|
| Arg parsing | `cmd_original.split(maxsplit=1)` after stripping `/focus` | `event.get_command_args()` returns raw args already stripped |
| Vault check | Prints error via `_cprint()`, returns `True` | Returns error string directly |
| Return | Calls `_cprint(result)`, returns `True` | Returns `result` string (no telegramify) |
| Error messages | User-friendly prose via `_cprint` | Plain string (not translated) |

## Test patterns

Use `tmp_path` fixture + injectable `vault_root` param on the function under test. Structure:

```python
@pytest.fixture
def vault(tmp_path):
    root = tmp_path / "tooknotes"
    root.mkdir()
    return root
```

Helper functions used in tests:
- `_write_status(vault, semester, class_name, body)` — creates `tg-sessions/_status.md` with content
- `_make_class_folder(vault, semester, class_name)` — creates directory without status file (simulates pre-synthesis)

```python
def test_example(vault):
    _write_status(vault, "2026-fall", "chem1220", "# Focus\n\nContent here...")
    result = read_hindsight_focus(str(vault), "chem1220")
    assert "Content here" in result
```

Required test cases (13 total):
1. Missing vault path → error message
2. Empty vault (no semesters) → "not found"
3. Class name not in any semester → "not found"
4. Class folder exists but no `tg-sessions/` dir → "no synthesis yet"
5. `tg-sessions/` exists but no `_status.md` → "no synthesis yet"
6. Single valid status file → verbatim content
7. Case-insensitive class match (`CHEM1220` → `chem1220`)
8. Multi-semester: newest wins, footer lists others
9. Multi-semester: only one has status → returns that one, no footer
10. Semester filter narrows to one match
11. Semester filter with no match → "not found"
12. Long status file → truncated at 3800 chars + footer
13. Non-canonical semester folder → silently ignored
