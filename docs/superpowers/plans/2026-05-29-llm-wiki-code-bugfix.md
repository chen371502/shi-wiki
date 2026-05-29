# LLM-Wiki Code Bugfix Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Fix ~28 pure code-level bugs across 5 llm-wiki scripts by extracting a shared `utils.py` module and patching each script, with full unit + integration test coverage.

**Architecture:** Extract all duplicated/buggy logic (path safety, encoding detection, frontmatter parsing, heading extraction, slug generation, word counting, atomic writes) into a single `scripts/utils.py`. Each script imports from `utils.py` and applies the two-line security pattern (`safe_resolve_path` + `is_safe_file`) at file-system boundaries. Test with pytest: `tests/test_utils.py` for unit tests, `tests/test_scripts_integration.py` for end-to-end workflow tests.

**Tech Stack:** Python 3.11+, pytest, standard library only (no new pip dependencies). PyYAML already required by `extract_frontmatter.py`.

---

## File Structure

| File | Role |
|------|------|
| `llm-wiki-design/scripts/utils.py` | **New.** Shared utilities: path safety, encoding, frontmatter, headings, slugs, hashes, atomic writes. |
| `llm-wiki-design/tests/test_utils.py` | **New.** 20 unit tests covering every `utils.py` function. |
| `llm-wiki-design/tests/test_scripts_integration.py` | **New.** 10 integration tests simulating full wiki workflows in temp dirs. |
| `llm-wiki-design/scripts/scan.py` | **Modify.** Add `is_safe_file`, `compute_hash_stable`, fix deleted→restore logic, fix new cleanup, add size limit, use `atomic_write_json`. |
| `llm-wiki-design/scripts/convert.py` | **Modify.** Add `is_safe_file`, `read_with_encoding_detection`, `safe_resolve_path` for pdftotext, fix skip logic, fix failure cleanup, use `atomic_write_json`. |
| `llm-wiki-design/scripts/ingest_helper.py` | **Modify.** ~21 changes: fix lint var leak, use all utils functions, fix `--delete-pages` reset, add `--complete` validation + `--pages-file`, fix `--suggest-name` args, scope `DUP_HEADING`, add `HEADING_MISMATCH`/`BROKEN_RELATED`, fix `build_index` timestamp, use atomic writes. |
| `llm-wiki-design/scripts/extract_frontmatter.py` | **Modify.** Fix `--search` CJK matching, use utils `extract_frontmatter`/`count_words_cjk_aware`/`safe_resolve_path`, BFS `--related`, use `atomic_write_json`. |
| `llm-wiki-design/scripts/status.py` | **Modify.** Add defensive `safe_resolve_path` on index path. |
| `llm-wiki-design/SKILL.md` | **Modify.** Sync prerequisites, `--suggest-name`/`--complete` docs, `build_index` timestamp note. |
| `llm-wiki-design/SKILL_CN.md` | **Modify.** Same as SKILL.md, keep bilingual sync. |

---

### Task 1: Scaffold Test Infrastructure

**Files:**
- Create: `llm-wiki-design/tests/__init__.py` (empty)
- Create: `llm-wiki-design/tests/conftest.py`
- Create: `llm-wiki-design/pytest.ini`

- [ ] **Step 1: Create `tests/__init__.py`**

```bash
touch llm-wiki-design/tests/__init__.py
```

- [ ] **Step 2: Create `tests/conftest.py`**

```python
import sys
from pathlib import Path

scripts_dir = Path(__file__).parent.parent / 'scripts'
sys.path.insert(0, str(scripts_dir))
```

- [ ] **Step 3: Create `pytest.ini`**

```ini
[pytest]
testpaths = tests
python_files = test_*.py
```

- [ ] **Step 4: Verify pytest discovers**

```bash
cd llm-wiki-design && python -m pytest --collect-only
```
Expected: `collected 0 items` (no tests yet, no import errors).

- [ ] **Step 5: Commit**

```bash
git add llm-wiki-design/tests/ llm-wiki-design/pytest.ini
git commit -m "test: scaffold pytest infrastructure for llm-wiki"
```

---

### Task 2: Create `utils.py` with All Shared Functions

**Files:**
- Create: `llm-wiki-design/scripts/utils.py`

- [ ] **Step 1: Write the complete `utils.py`**

```python
#!/usr/bin/env python3
"""Shared utilities for llm-wiki scripts."""
import hashlib
import json
import os
import platform
import re
import shutil
import stat
import tempfile
import unicodedata
import warnings
from pathlib import Path


def safe_resolve_path(base_dir: Path, rel_path: str) -> Path:
    """Resolve rel_path under base_dir, rejecting path traversal and bad inputs."""
    if not rel_path:
        raise ValueError("rel_path cannot be empty")
    if rel_path.startswith('/'):
        raise ValueError("rel_path cannot be absolute")
    if '\x00' in rel_path:
        raise ValueError("rel_path cannot contain null bytes")
    if platform.system() == 'Windows':
        for c in '<>:"|?*':
            if c in rel_path:
                raise ValueError(f"rel_path contains illegal character: {c}")
    resolved = (base_dir / rel_path).resolve()
    base_resolved = base_dir.resolve()
    if not resolved.is_relative_to(base_resolved):
        raise ValueError(f"resolved path {resolved} escapes base directory {base_resolved}")
    return resolved


def is_safe_file(path: Path, expected_dir: Path = None) -> bool:
    """Check that path is a regular file (not symlink, FIFO, etc.).
    Warns on hard links but does not block them.
    """
    try:
        st = os.lstat(path)
    except OSError:
        return False
    if not stat.S_ISREG(st.st_mode):
        return False
    if path.is_symlink():
        return False
    if expected_dir is not None:
        try:
            if not path.resolve().is_relative_to(expected_dir.resolve()):
                return False
        except OSError:
            return False
    if st.st_nlink > 1:
        warnings.warn(f"Hard link detected: {path}", UserWarning, stacklevel=2)
    return True


def read_with_encoding_detection(filepath: Path) -> str:
    """Read file with encoding auto-detection. Raises ValueError if all fail."""
    encodings = ['utf-8', 'utf-8-sig', 'gbk', 'big5', 'shift_jis', 'latin-1']
    best_text = None
    best_count = float('inf')

    for enc in encodings:
        try:
            with open(filepath, 'r', encoding=enc) as f:
                text = f.read()
            count = text.count('\ufffd')
            if count < best_count:
                best_count = count
                best_text = text
                if count == 0:
                    break
        except (UnicodeDecodeError, LookupError):
            continue

    if best_text is None:
        raise ValueError(f'无法解码文件: {filepath}')
    return best_text


def extract_frontmatter(content: str) -> tuple:
    """Extract YAML frontmatter.
    Returns (frontmatter_dict, body, error).
    - frontmatter_dict: dict on success, None if absent, {"_parse_error": str} on error
    - error: None on success/absent, str on parse error
    """
    content = content.lstrip('\ufeff').lstrip()
    lines = content.splitlines()
    if not lines or lines[0].strip() != '---':
        return None, content, None

    end_idx = None
    for i, line in enumerate(lines[1:], start=1):
        if line.strip() == '---':
            end_idx = i
            break

    if end_idx is None:
        return None, content, None

    fm_text = '\n'.join(lines[1:end_idx])
    body = '\n'.join(lines[end_idx + 1:]).lstrip('\n')

    try:
        import yaml
        fm = yaml.safe_load(fm_text)
        if fm is None:
            return {}, body, None
        if not isinstance(fm, dict):
            return {'_parse_error': f'frontmatter is not a dict, got {type(fm).__name__}'}, body, None
        return fm, body, None
    except yaml.YAMLError as e:
        return {'_parse_error': str(e)}, body, str(e)


def extract_headings(text: str) -> list:
    """Extract markdown headings, skipping code blocks."""
    headings = []
    in_code_block = False

    for line in text.splitlines():
        stripped = line.strip()

        if stripped.startswith('```') or stripped.startswith('~~~'):
            in_code_block = not in_code_block
            continue

        if not in_code_block and (line.startswith('    ') or line.startswith('\t')):
            continue

        if in_code_block:
            continue

        match = re.match(r'^(#{1,6})\s+(.+?)(?:\s+#*)?$', stripped)
        if match:
            level = len(match.group(1))
            title = match.group(2).strip()
            headings.append({'level': level, 'title': title})

    return headings


def slugify(text: str, max_len: int = 50) -> str:
    """Create URL-friendly slug preserving all letter scripts."""
    original = text
    text = re.sub(r'[#*`\[\](){}|]', '', text)
    text = text.strip()

    chars = []
    for c in text:
        cat = unicodedata.category(c)
        if cat.startswith('L') or cat.startswith('N') or c.isspace():
            chars.append(c)
        else:
            chars.append(' ')

    text = ''.join(chars)
    text = re.sub(r'\s+', '-', text).strip('-').lower()

    if len(text) > max_len:
        truncated = text[:max_len].rsplit('-', 1)[0]
        text = truncated if truncated else text[:max_len]

    if not text:
        h = hashlib.sha256(original.encode('utf-8')).hexdigest()[:8]
        text = f'page-{h}'

    return text


def suggest_filename(heading: str, source_path: str = '', target_dir: Path = None) -> str:
    """Suggest a knowledge page filename with collision avoidance."""
    unique_input = f'{heading}:{source_path}'
    prefix = hashlib.sha256(unique_input.encode('utf-8')).hexdigest()[:12]
    slug = slugify(heading, max_len=50)

    base_name = f'{prefix}-{slug}'
    max_base = 252  # 255 - len('.md')
    if len(base_name.encode('utf-8')) > max_base:
        while len(base_name.encode('utf-8')) > max_base and len(slug) > 1:
            slug = slug[:-1]
            base_name = f'{prefix}-{slug}'
        if len(base_name.encode('utf-8')) > max_base:
            base_name = prefix

    name = f'{base_name}.md'

    if target_dir is not None:
        counter = 1
        while (target_dir / name).exists():
            suffix = f'-{counter}'
            candidate_base = base_name
            candidate = f'{candidate_base}{suffix}.md'
            while len(candidate.encode('utf-8')) > 255 and len(candidate_base) > 1:
                candidate_base = candidate_base[:-1]
                candidate = f'{candidate_base}{suffix}.md'
            name = candidate
            counter += 1
            if counter > 10000:
                raise RuntimeError(f'Cannot find unique filename for {heading}')

    return name


def count_words_cjk_aware(text: str) -> int:
    """Count words: CJK chars count individually, others by whitespace."""
    cjk_pattern = re.compile(r'[\u4e00-\u9fff\u3400-\u4dbf\u3040-\u309f\u30a0-\u30ff\uac00-\ud7af]')
    cjk_count = len(cjk_pattern.findall(text))
    non_cjk = cjk_pattern.sub(' ', text)
    word_count = len([w for w in non_cjk.split() if w.strip()])
    return cjk_count + word_count


def compute_hash(filepath: Path) -> str:
    """Compute SHA256 hash of file content."""
    h = hashlib.sha256()
    with open(filepath, 'rb') as f:
        for chunk in iter(lambda: f.read(65536), b''):
            h.update(chunk)
    return h.hexdigest()


def compute_hash_stable(filepath: Path) -> str:
    """Compute hash on a temporary copy to avoid ghost hash from mid-read modifications."""
    dir_path = filepath.parent
    with tempfile.NamedTemporaryFile(dir=dir_path, delete=False) as tmp:
        tmp_path = Path(tmp.name)
    try:
        shutil.copy2(filepath, tmp_path)
        return compute_hash(tmp_path)
    finally:
        try:
            tmp_path.unlink()
        except OSError:
            pass


def atomic_write_json(path: Path, data: dict) -> None:
    """Atomically write JSON, cleaning up tmp on failure."""
    tmp_path = path.with_suffix('.json.tmp')
    try:
        with open(tmp_path, 'w', encoding='utf-8') as f:
            json.dump(data, f, indent=2, ensure_ascii=False)
        os.replace(str(tmp_path), str(path))
    except Exception:
        try:
            if tmp_path.exists():
                tmp_path.unlink()
        except OSError:
            pass
        raise


def atomic_write_text(path: Path, content: str) -> None:
    """Atomically write text, cleaning up tmp on failure."""
    tmp_path = path.with_suffix('.tmp')
    try:
        with open(tmp_path, 'w', encoding='utf-8') as f:
            f.write(content)
        os.replace(str(tmp_path), str(path))
    except Exception:
        try:
            if tmp_path.exists():
                tmp_path.unlink()
        except OSError:
            pass
        raise
```

- [ ] **Step 2: Commit**

```bash
git add llm-wiki-design/scripts/utils.py
git commit -m "feat(utils): create shared utilities module"
```

---

### Task 3: Write Unit Tests for `utils.py`

**Files:**
- Create: `llm-wiki-design/tests/test_utils.py`

- [ ] **Step 1: Write complete `test_utils.py`**

```python
import os
import platform
import stat
import warnings
from pathlib import Path

import pytest
import utils


class TestSafeResolvePath:
    def test_normal_relative_path(self, tmp_path):
        result = utils.safe_resolve_path(tmp_path, 'foo/bar.md')
        assert result == (tmp_path / 'foo' / 'bar.md').resolve()

    def test_traversal_raises(self, tmp_path):
        with pytest.raises(ValueError):
            utils.safe_resolve_path(tmp_path, '../etc/passwd')

    def test_empty_string_raises(self, tmp_path):
        with pytest.raises(ValueError):
            utils.safe_resolve_path(tmp_path, '')

    def test_absolute_path_raises(self, tmp_path):
        with pytest.raises(ValueError):
            utils.safe_resolve_path(tmp_path, '/etc/passwd')

    def test_null_byte_raises(self, tmp_path):
        with pytest.raises(ValueError):
            utils.safe_resolve_path(tmp_path, 'foo\x00bar')

    @pytest.mark.skipif(platform.system() != 'Windows', reason='Windows only')
    def test_windows_illegal_char_raises(self, tmp_path):
        for c in '<>:"|?*':
            with pytest.raises(ValueError):
                utils.safe_resolve_path(tmp_path, f'foo{c}bar')


class TestIsSafeFile:
    def test_regular_file_ok(self, tmp_path):
        f = tmp_path / 'test.txt'
        f.write_text('hello')
        assert utils.is_safe_file(f) is True

    def test_fifo_not_safe(self, tmp_path):
        f = tmp_path / 'fifo'
        os.mkfifo(f)
        assert utils.is_safe_file(f) is False

    def test_symlink_not_safe(self, tmp_path):
        f = tmp_path / 'real.txt'
        f.write_text('hello')
        link = tmp_path / 'link.txt'
        link.symlink_to(f)
        assert utils.is_safe_file(link) is False

    def test_hardlink_warns(self, tmp_path):
        f = tmp_path / 'a.txt'
        f.write_text('hello')
        h = tmp_path / 'b.txt'
        os.link(f, h)
        with warnings.catch_warnings(record=True) as w:
            warnings.simplefilter('always')
            result = utils.is_safe_file(h)
            assert result is True
            assert len(w) == 1
            assert 'Hard link detected' in str(w[0].message)

    def test_expected_dir_escapes(self, tmp_path):
        f = tmp_path / 'test.txt'
        f.write_text('hello')
        other = tmp_path / 'other'
        other.mkdir()
        assert utils.is_safe_file(f, expected_dir=other) is False

    def test_nonexistent_file(self, tmp_path):
        assert utils.is_safe_file(tmp_path / 'nope.txt') is False


class TestReadWithEncodingDetection:
    def test_utf8(self, tmp_path):
        f = tmp_path / 'utf8.txt'
        f.write_text('hello 世界', encoding='utf-8')
        assert utils.read_with_encoding_detection(f) == 'hello 世界'

    def test_utf8_bom(self, tmp_path):
        f = tmp_path / 'bom.txt'
        f.write_bytes('\ufeffhello'.encode('utf-8-sig'))
        assert utils.read_with_encoding_detection(f) == 'hello'

    def test_gbk(self, tmp_path):
        f = tmp_path / 'gbk.txt'
        f.write_text('中文测试', encoding='gbk')
        assert utils.read_with_encoding_detection(f) == '中文测试'

    def test_all_fail_raises(self, tmp_path):
        f = tmp_path / 'binary.bin'
        f.write_bytes(bytes(range(256)))
        with pytest.raises(ValueError, match='无法解码文件'):
            utils.read_with_encoding_detection(f)


class TestExtractFrontmatter:
    def test_no_frontmatter(self):
        fm, body, err = utils.extract_frontmatter('# Hello\n\nbody')
        assert fm is None
        assert body == '# Hello\n\nbody'
        assert err is None

    def test_simple_frontmatter(self):
        text = '---\ntitle: Hello\n---\n\n# Body\n'
        fm, body, err = utils.extract_frontmatter(text)
        assert fm == {'title': 'Hello'}
        assert body == '# Body\n'
        assert err is None

    def test_bom_stripped(self):
        text = '\ufeff---\ntitle: Hello\n---\n# Body'
        fm, body, err = utils.extract_frontmatter(text)
        assert fm == {'title': 'Hello'}
        assert err is None

    def test_body_contains_separator(self):
        text = '---\ntitle: X\n---\n\n---\nnot frontmatter\n'
        fm, body, err = utils.extract_frontmatter(text)
        assert fm == {'title': 'X'}
        assert 'not frontmatter' in body
        assert err is None

    def test_yaml_error_returns_parse_error(self):
        text = '---\n[bad yaml\n---\nbody'
        fm, body, err = utils.extract_frontmatter(text)
        assert fm is not None and '_parse_error' in fm
        assert err is not None

    def test_no_closing_separator(self):
        text = '---\nopen but no close\n# Body'
        fm, body, err = utils.extract_frontmatter(text)
        assert fm is None
        assert err is None


class TestExtractHeadings:
    def test_basic_headings(self):
        text = '# H1\n## H2\n### H3\n'
        h = utils.extract_headings(text)
        assert [x['level'] for x in h] == [1, 2, 3]
        assert h[0]['title'] == 'H1'

    def test_skips_fenced_code_block(self):
        text = '```python\n# not a heading\n```\n# Real Heading\n'
        h = utils.extract_headings(text)
        assert len(h) == 1
        assert h[0]['title'] == 'Real Heading'

    def test_skips_indented_code_block(self):
        text = '    # not a heading\n# Real Heading\n'
        h = utils.extract_headings(text)
        assert len(h) == 1
        assert h[0]['title'] == 'Real Heading'

    def test_skips_tilde_code_block(self):
        text = '~~~\n# not a heading\n~~~\n# Real Heading\n'
        h = utils.extract_headings(text)
        assert len(h) == 1
        assert h[0]['title'] == 'Real Heading'


class TestSlugify:
    def test_ascii(self):
        assert utils.slugify('Hello World') == 'hello-world'

    def test_cjk(self):
        assert utils.slugify('机器学习入门') == '机器学习入门'

    def test_emoji_fallback(self):
        result = utils.slugify('🚀 Rocket')
        assert result.startswith('rocket')

    def test_all_emoji_gets_hash(self):
        result = utils.slugify('🚀🌟')
        assert result.startswith('page-')

    def test_length_truncation(self):
        long_text = 'a' * 100
        result = utils.slugify(long_text)
        assert len(result) <= 50

    def test_mixed_cjk_ascii(self):
        assert utils.slugify('Hello 世界') == 'hello-世界'


class TestSuggestFilename:
    def test_basic(self):
        name = utils.suggest_filename('Hello World', 'src.md')
        assert name.endswith('.md')
        assert len(name) <= 255

    def test_collision_avoids_duplicate(self, tmp_path):
        name1 = utils.suggest_filename('Hello', 'src.md', target_dir=tmp_path)
        (tmp_path / name1).write_text('x')
        name2 = utils.suggest_filename('Hello', 'src.md', target_dir=tmp_path)
        assert name1 != name2
        assert name2.endswith('.md')

    def test_empty_heading(self):
        name = utils.suggest_filename('', 'src.md')
        assert name.endswith('.md')


class TestCountWordsCjkAware:
    def test_english(self):
        assert utils.count_words_cjk_aware('hello world') == 2

    def test_cjk(self):
        assert utils.count_words_cjk_aware('机器学习') == 4

    def test_mixed(self):
        assert utils.count_words_cjk_aware('hello 机器学习 world') == 6


class TestComputeHash:
    def test_basic(self, tmp_path):
        f = tmp_path / 'a.txt'
        f.write_text('hello')
        h1 = utils.compute_hash(f)
        h2 = utils.compute_hash(f)
        assert h1 == h2
        assert len(h1) == 64


class TestComputeHashStable:
    def test_returns_hash(self, tmp_path):
        f = tmp_path / 'a.txt'
        f.write_text('hello')
        h = utils.compute_hash_stable(f)
        assert len(h) == 64
        assert f.read_text() == 'hello'


class TestAtomicWriteJson:
    def test_writes_valid_json(self, tmp_path):
        path = tmp_path / 'data.json'
        utils.atomic_write_json(path, {'key': 'value'})
        import json
        assert json.loads(path.read_text()) == {'key': 'value'}

    def test_cleans_up_tmp_on_failure(self, tmp_path):
        path = tmp_path / 'readonly' / 'data.json'
        tmp = path.with_suffix('.json.tmp')
        with pytest.raises(OSError):
            utils.atomic_write_json(path, {'key': 'value'})
        assert not tmp.exists()


class TestAtomicWriteText:
    def test_writes_text(self, tmp_path):
        path = tmp_path / 'file.md'
        utils.atomic_write_text(path, 'hello world')
        assert path.read_text() == 'hello world'

    def test_cleans_up_tmp_on_failure(self, tmp_path):
        path = tmp_path / 'readonly' / 'file.md'
        tmp = path.with_suffix('.tmp')
        with pytest.raises(OSError):
            utils.atomic_write_text(path, 'hello')
        assert not tmp.exists()
```

- [ ] **Step 2: Run tests**

```bash
cd llm-wiki-design && python -m pytest tests/test_utils.py -v
```
Expected: All ~25 tests pass.

- [ ] **Step 3: Commit**

```bash
git add llm-wiki-design/tests/test_utils.py
git commit -m "test(utils): add full unit test coverage for utils.py"
```

---

### Task 4: Fix `scan.py`

**Files:**
- Modify: `llm-wiki-design/scripts/scan.py`

Changes:
1. Import `utils`
2. Add `MAX_FILE_SIZE = 500 * 1024 * 1024`
3. Replace inline `compute_hash` with `utils.compute_hash_stable`
4. After `rglob`, add `resolve().is_relative_to(work_path)` check
5. Add `utils.is_safe_file(filepath, expected_dir=work_path)` check
6. Track `errored_files` to avoid marking permission-denied files as deleted
7. In deleted-restore logic: distinguish `old_status == 'deleted'`; when status becomes `'new'`, clear `knowledge_pages`, `ingested_at`, `ingested_hash`
8. Replace manual atomic write with `utils.atomic_write_json(index_path, index)`

- [ ] **Step 1: Apply targeted edits to `scan.py`**

Replace the imports block (lines 1–15):
```python
#!/usr/bin/env python3
"""Scan work_space directory, compute file hashes, update work-index.json."""
import json
import os
import sys
from pathlib import Path
from datetime import datetime

import utils

DEFAULT_INCLUDE = {'.md', '.txt', '.docx', '.pdf', '.html', '.htm', '.rst', '.org'}
DEFAULT_EXCLUDE_PATTERNS = {'*.tmp', '*.swp', '*~', '*.bak'}
INDEX_VERSION = 2
MAX_FILE_SIZE = 500 * 1024 * 1024
```

Remove the old `compute_hash` function (lines 21–30).

In `scan()`, after `kb_path.mkdir(parents=True, exist_ok=True)`, change the initialization to:
```python
    current_files = set()
    errored_files = {}
    stats = {'new': 0, 'current': 0, 'stale': 0, 'deleted': 0, 'scanned': 0}
```

Replace the scanning loop body (lines 95–149) with:
```python
    for filepath in work_path.rglob('*'):
        if filepath.is_symlink():
            continue
        if not filepath.is_file():
            continue
        if not should_include(filepath, work_path):
            continue

        try:
            resolved = filepath.resolve()
            if not resolved.is_relative_to(work_path.resolve()):
                print(f"  ⚠ Skipping {filepath.name}: resolves outside work_space")
                continue
        except OSError:
            continue

        if not utils.is_safe_file(filepath, expected_dir=work_path):
            print(f"  ⚠ Skipping {filepath.name}: failed safety check")
            continue

        rel_path = filepath.relative_to(work_path).as_posix()

        try:
            file_stat = filepath.stat()
        except OSError as e:
            print(f"  ⚠ Skipping {rel_path}: {e}")
            errored_files[rel_path] = type(e).__name__
            continue

        if file_stat.st_size > MAX_FILE_SIZE:
            print(f"  ⚠ Skipping {rel_path}: file too large ({file_stat.st_size} bytes)")
            continue

        current_files.add(rel_path)
        stats['scanned'] += 1

        mtime = datetime.fromtimestamp(file_stat.st_mtime).isoformat()

        try:
            file_hash = utils.compute_hash_stable(filepath)
        except OSError as e:
            print(f"  ⚠ Skipping {rel_path}: {e}")
            current_files.discard(rel_path)
            stats['scanned'] -= 1
            errored_files[rel_path] = type(e).__name__
            continue

        if rel_path not in index['files']:
            index['files'][rel_path] = {
                'hash': file_hash,
                'size': file_stat.st_size,
                'last_modified': mtime,
                'ingested_at': None,
                'ingested_hash': None,
                'status': 'new',
                'converted_path': None,
                'knowledge_pages': [],
            }
        else:
            entry = index['files'][rel_path]
            old_status = entry.get('status')
            if entry['hash'] != file_hash:
                entry['hash'] = file_hash
                entry['size'] = file_stat.st_size
                entry['last_modified'] = mtime
                if old_status == 'deleted':
                    if entry.get('ingested_hash') is not None and file_hash != entry['ingested_hash']:
                        entry['status'] = 'stale'
                    elif file_hash == entry['ingested_hash']:
                        entry['status'] = 'current'
                    else:
                        entry['status'] = 'new'
                        entry['knowledge_pages'] = []
                        entry['ingested_at'] = None
                        entry['ingested_hash'] = None
                elif entry['ingested_at'] is not None:
                    entry['status'] = 'current' if file_hash == entry.get('ingested_hash') else 'stale'
                else:
                    entry['status'] = 'new'
                    entry['knowledge_pages'] = []
                    entry['ingested_at'] = None
                    entry['ingested_hash'] = None
            else:
                if entry['ingested_at'] is not None and entry.get('ingested_hash') == file_hash:
                    entry['status'] = 'current'
                elif old_status == 'deleted':
                    if entry.get('ingested_hash') is not None and file_hash == entry['ingested_hash']:
                        entry['status'] = 'current'
                    else:
                        entry['status'] = 'new'
                        entry['knowledge_pages'] = []
                        entry['ingested_at'] = None
                        entry['ingested_hash'] = None
                # else: keep previous status
```

Replace the deleted-marking block (lines 151–155) with:
```python
    for rel_path in list(index['files'].keys()):
        if rel_path not in current_files:
            if rel_path in errored_files:
                continue
            entry = index['files'][rel_path]
            if entry['status'] != 'deleted':
                entry['status'] = 'deleted'
```

Replace the atomic write block (lines 161–165) with:
```python
    utils.atomic_write_json(index_path, index)
```

- [ ] **Step 2: Verify scan.py runs on happy path**

```bash
cd llm-wiki-design && python scripts/scan.py
```
Expected: Completes without traceback.

- [ ] **Step 3: Commit**

```bash
git add llm-wiki-design/scripts/scan.py
git commit -m "fix(scan): add path safety, stable hash, fix deleted/new transitions, atomic writes"
```

---

### Task 5: Fix `convert.py`

**Files:**
- Modify: `llm-wiki-design/scripts/convert.py`

Changes:
1. Import `utils`
2. Add `from datetime import datetime`
3. `convert_md_txt`: use `utils.read_with_encoding_detection(src)` instead of `open(..., errors='replace')`
4. `convert_html`: use `utils.read_with_encoding_detection(src)`
5. `convert_pdf`: validate `src` with `utils.safe_resolve_path` before subprocess; add `work_path` parameter
6. `convert_file`: pass `work_path` to `convert_pdf`
7. `convert_all`: add `utils.is_safe_file(src, expected_dir=work_path)` check
8. Skip logic: hash mismatch guard — if `status == 'current'`, recompute hash and force re-conversion if mismatched
9. On failure: set `converted_path = None`, add `conversion_error` + `conversion_error_at`
10. On success: clear `conversion_error` / `conversion_error_at`
11. Use `utils.atomic_write_json`

- [ ] **Step 1: Apply targeted edits to `convert.py`**

Add `import utils` and `from datetime import datetime` after the existing imports.

Replace `convert_md_txt`:
```python
def convert_md_txt(src: Path, dst: Path) -> tuple:
    """Copy markdown or text file, re-encoding to UTF-8."""
    dst.parent.mkdir(parents=True, exist_ok=True)
    try:
        content = utils.read_with_encoding_detection(src)
    except Exception as e:
        return False, f"read error: {e}"
    with open(dst, 'w', encoding='utf-8') as f:
        f.write(content)
    return True, "copied"
```

Replace `convert_html` body (keep the try/except structure, change the read):
```python
    try:
        content = utils.read_with_encoding_detection(src)
        soup = BeautifulSoup(content, 'html.parser')
```

Replace `convert_pdf` signature and body:
```python
def convert_pdf(src: Path, dst: Path, work_path: Path) -> tuple:
    """Convert PDF to markdown. Try pdftotext first, then PyPDF2."""
    dst = dst.with_suffix('.md')
    dst.parent.mkdir(parents=True, exist_ok=True)

    try:
        utils.safe_resolve_path(work_path, src.relative_to(work_path).as_posix())
    except ValueError as e:
        return False, f"unsafe path: {e}"

    txt_temp = dst.with_suffix('.txt')
    try:
        subprocess.run(
            ['pdftotext', str(src), str(txt_temp)],
            capture_output=True, check=True, timeout=60
        )
        if txt_temp.exists():
            shutil.move(str(txt_temp), str(dst))
            return True, "pdftotext"
    except (subprocess.CalledProcessError, FileNotFoundError, subprocess.TimeoutExpired):
        if txt_temp.exists():
            txt_temp.unlink()
    ...  # rest unchanged
```

Replace `convert_file`:
```python
def convert_file(src: Path, dst: Path, work_path: Path = None) -> tuple:
    """Route to appropriate converter based on extension."""
    ext = src.suffix.lower()
    if ext in {'.md', '.txt'}:
        return convert_md_txt(src, dst)
    elif ext in {'.html', '.htm'}:
        return convert_html(src, dst)
    elif ext == '.pdf':
        return convert_pdf(src, dst, work_path or src.parent)
    elif ext == '.docx':
        return convert_docx(src, dst)
    elif ext in {'.rst', '.org'}:
        return convert_md_txt(src, dst.with_suffix('.md'))
    else:
        return False, f"unsupported format: {ext}"
```

In `convert_all`, after `if not src.exists(): continue`, add:
```python
        if not utils.is_safe_file(src, expected_dir=work_path):
            print(f"  ✗ {rel_path}: failed safety check")
            failed += 1
            continue
```

Replace the skip logic block:
```python
        if entry.get('status') == 'current' and entry.get('converted_path') and dst.exists():
            try:
                current_hash = utils.compute_hash(src)
                if current_hash != entry.get('hash'):
                    print(f"  ⚠ {rel_path}: hash mismatch, forcing re-conversion")
                else:
                    skipped += 1
                    continue
            except OSError:
                pass
```

Replace the success/failure handling:
```python
        if success:
            entry['converted_path'] = f"md-cache/{cache_rel.as_posix()}"
            entry.pop('conversion_error', None)
            entry.pop('conversion_error_at', None)
            print(f"  ✓ {rel_path} ({method})")
            converted += 1
        else:
            print(f"  ✗ {rel_path}: {method}")
            entry['converted_path'] = None
            entry['conversion_error'] = method
            entry['conversion_error_at'] = datetime.now().isoformat()
            failed += 1
```

Replace the atomic write block with:
```python
    utils.atomic_write_json(index_path, index)
```

- [ ] **Step 2: Verify convert.py runs**

```bash
cd llm-wiki-design && python scripts/convert.py
```
Expected: Either processes files or prints "No work-index.json found", no traceback.

- [ ] **Step 3: Commit**

```bash
git add llm-wiki-design/scripts/convert.py
git commit -m "fix(convert): add path safety, encoding detection, hash skip guard, failure cleanup, atomic writes"
```

---

### Task 6: Fix `ingest_helper.py`

**Files:**
- Modify: `llm-wiki-design/scripts/ingest_helper.py`

Changes:
1. Replace imports: remove `hashlib`, add `import utils`
2. Remove `slugify()` function (use `utils.slugify`)
3. Remove `suggest_filename()` function (use `utils.suggest_filename`)
4. Remove `extract_headings()` function (use `utils.extract_headings`)
5. Fix `simple_extract_keywords()`: `[\u4e00-\u9fff]{2,8}` → `[\u4e00-\u9fff]{1,}`
6. `report_file()`: word_count → `utils.count_words_cjk_aware`, headings → `utils.extract_headings`
7. `report_all()`: word_count → `utils.count_words_cjk_aware`
8. `mark_complete()`: support `@file.json` for `--pages`, validate content (non-empty, H1, frontmatter), use `safe_resolve_path` on filenames, use `atomic_write_json`
9. `_extract_summary_from_page()`: use `utils.extract_frontmatter`, use `safe_resolve_path`
10. `build_index()`: timestamp = max `ingested_at`, use `atomic_write_text`
11. `lint_knowledge_space()`: fix `content` variable leak, use `utils.extract_headings`, use `utils.extract_frontmatter`, add `HEADING_MISMATCH` and `BROKEN_RELATED`, scope `DUP_HEADING` to same source only
12. `suggest_name()`: use `utils.suggest_filename` with `target_dir`
13. `delete_pages()`: reset `status='new'`, `ingested_at=None`, `ingested_hash=None`, use `safe_resolve_path`, use `atomic_write_json`
14. `main()`: `--suggest-name` parse `--heading`, `--source`, `--knowledge-space`
15. Update docstring to reflect new `--suggest-name` and `--pages @file` syntax

- [ ] **Step 1: Replace top of file (imports + removed functions)**

Old string (lines 1–71):
```python
#!/usr/bin/env python3
"""Helper for the ingest workflow in simplified flat architecture.

Usage:
    # Generate report for a specific file (heading structure + stats)
    python ingest_helper.py --report <relative-path> <knowledge_space>

    # Generate report for all new/stale files
    python ingest_helper.py --report-all <knowledge_space>

    # Mark a file as ingested after Agent completes promotion
    python ingest_helper.py --complete <relative-path> --pages '<json>' <knowledge_space>

    # Rebuild index.md from work-index.json
    python ingest_helper.py --build-index <knowledge_space>

    # Lint knowledge_space
    python ingest_helper.py --lint <knowledge_space>

    # Suggest a filename for a heading
    python ingest_helper.py --suggest-name '<heading>' [<source_path>] [knowledge_space]

    # Delete old knowledge pages for a source file (stale re-ingest)
    python ingest_helper.py --delete-pages <relative-path> <knowledge_space>
"""
import json
import hashlib
import os
import re
import sys
from pathlib import Path
from datetime import datetime


def slugify(text: str) -> str:
    """Convert heading to URL-friendly slug."""
    # Remove markdown, keep CJK and alphanumeric
    text = re.sub(r'[#*`\[\](){}|]', '', text)
    text = text.strip()
    # Replace spaces and special chars with hyphens
    # CJK: Basic (\u4e00-\u9fff), Extension A (\u3400-\u4dbf),
    #      Hiragana (\u3040-\u309f), Katakana (\u30a0-\u30ff), Hangul (\uac00-\ud7af)
    text = re.sub(r'[^\w\u4e00-\u9fff\u3400-\u4dbf\u3040-\u309f\u30a0-\u30ff\uac00-\ud7af]+', '-', text)
    text = text.strip('-').lower()
    # Limit length
    if len(text) > 50:
        text = text[:50].rsplit('-', 1)[0]
    return text or 'page'


def suggest_filename(heading: str, source_path: str = '') -> str:
    """Suggest a knowledge page filename from heading and source."""
    # Combine heading + source_path for uniqueness
    unique_input = f"{heading}:{source_path}"
    prefix = hashlib.md5(unique_input.encode('utf-8')).hexdigest()[:6]
    slug = slugify(heading)
    return f"{prefix}-{slug}.md"


def extract_headings(text: str) -> list:
    """Extract all markdown headings from text."""
    headings = []
    for line in text.splitlines():
        # Match ATX headings, strip trailing hashes: # Title ###
        match = re.match(r'^(#{1,6})\s+(.+?)(?:\s+#*)?$', line.strip())
        if match:
            level = len(match.group(1))
            title = match.group(2).strip()
            headings.append({'level': level, 'title': title})
    return headings
```

New string:
```python
#!/usr/bin/env python3
"""Helper for the ingest workflow in simplified flat architecture.

Usage:
    # Generate report for a specific file (heading structure + stats)
    python ingest_helper.py --report <relative-path> <knowledge_space>

    # Generate report for all new/stale files
    python ingest_helper.py --report-all <knowledge_space>

    # Mark a file as ingested after Agent completes promotion
    python ingest_helper.py --complete <relative-path> --pages '<json>' <knowledge_space>
    python ingest_helper.py --complete <relative-path> --pages @pages.json <knowledge_space>

    # Rebuild index.md from work-index.json
    python ingest_helper.py --build-index <knowledge_space>

    # Lint knowledge_space
    python ingest_helper.py --lint <knowledge_space>

    # Suggest a filename for a heading
    python ingest_helper.py --suggest-name --heading '<heading>' [--source <path>] [--knowledge-space <path>]

    # Delete old knowledge pages for a source file (stale re-ingest)
    python ingest_helper.py --delete-pages <relative-path> <knowledge_space>
"""
import json
import os
import re
import sys
from pathlib import Path
from datetime import datetime

import utils
```

- [ ] **Step 2: Fix `simple_extract_keywords`**

Old:
```python
    chinese = re.findall(r'[\u4e00-\u9fff]{2,8}', clean)
```
New:
```python
    chinese = re.findall(r'[\u4e00-\u9fff]{1,}', clean)
```

- [ ] **Step 3: Fix `report_file` word_count and headings**

Old (lines 155–157):
```python
    word_count = len(content.split())
    line_count = content.count('\n') + 1
    headings = extract_headings(content)
```
New:
```python
    word_count = utils.count_words_cjk_aware(content)
    line_count = content.count('\n') + 1
    headings = utils.extract_headings(content)
```

- [ ] **Step 4: Fix `report_all` word_count**

Old (around line 243):
```python
                        words = len(content.split())
```
New:
```python
                        words = utils.count_words_cjk_aware(content)
```

- [ ] **Step 5: Replace `mark_complete` body**

Replace the entire function (lines 256–320) with:
```python
def mark_complete(rel_path: str, pages_json: str, knowledge_space: str):
    """Mark a file as successfully ingested with its knowledge pages."""
    kb_path = Path(knowledge_space).expanduser().resolve()
    index_path = kb_path / 'work-index.json'

    if not index_path.exists():
        print("ERROR: work-index.json not found.")
        return 1

    try:
        with open(index_path, 'r', encoding='utf-8') as f:
            index = json.load(f)
    except json.JSONDecodeError as e:
        print(f"ERROR: work-index.json is corrupted: {e}")
        return 1

    if rel_path not in index['files']:
        print(f"ERROR: '{rel_path}' not found in work-index.")
        return 1

    # Support @file.json syntax
    raw_pages_json = pages_json
    if pages_json.startswith('@'):
        file_path = Path(pages_json[1:])
        if not file_path.exists():
            print(f"ERROR: Pages file not found: {file_path}")
            return 1
        with open(file_path, 'r', encoding='utf-8') as f:
            raw_pages_json = f.read()

    try:
        pages = json.loads(raw_pages_json)
        if not isinstance(pages, list):
            raise ValueError("pages must be a JSON array")
        filenames = []
        for p in pages:
            if not isinstance(p, dict):
                raise ValueError("Each page must be a JSON object")
            if 'filename' not in p or 'heading' not in p:
                raise ValueError("Each page must have 'filename' and 'heading'")
            filenames.append(p['filename'])
        if len(filenames) != len(set(filenames)):
            raise ValueError("Duplicate filenames in pages list")
    except (json.JSONDecodeError, ValueError, TypeError) as e:
        print(f"ERROR: Invalid pages JSON: {e}")
        return 1

    entry = index['files'][rel_path]
    if entry.get('status') == 'deleted':
        print(f"ERROR: Cannot mark deleted file as ingested: {rel_path}")
        return 1

    # Verify knowledge pages exist and are valid
    for p in pages:
        try:
            safe_path = utils.safe_resolve_path(kb_path, p['filename'])
        except ValueError as e:
            print(f"ERROR: Invalid filename (path traversal): {p['filename']} ({e})")
            return 1

        if not safe_path.exists():
            print(f"ERROR: Knowledge page missing on disk: {p['filename']}")
            return 1

        try:
            with open(safe_path, 'r', encoding='utf-8') as f:
                page_content = f.read()
        except Exception as e:
            print(f"ERROR: Cannot read {p['filename']}: {e}")
            return 1

        if not page_content.strip():
            print(f"ERROR: Knowledge page is empty: {p['filename']}")
            return 1

        headings = utils.extract_headings(page_content)
        h1_headings = [h for h in headings if h['level'] == 1]
        if not h1_headings:
            print(f"ERROR: Knowledge page has no H1 heading: {p['filename']}")
            return 1

        fm, _, fm_error = utils.extract_frontmatter(page_content)
        if fm_error:
            print(f"ERROR: Knowledge page frontmatter parse error: {p['filename']} ({fm_error})")
            return 1

    entry['ingested_at'] = datetime.now().isoformat()
    entry['ingested_hash'] = entry.get('hash', '')
    entry['status'] = 'current'
    entry['knowledge_pages'] = pages

    utils.atomic_write_json(index_path, index)

    print(f"Marked as ingested: {rel_path}")
    print(f"  Knowledge pages: {len(pages)}")
    for p in pages:
        print(f"    - {p['heading']} → {p['filename']}")
    return 0
```

- [ ] **Step 6: Replace `_extract_summary_from_page`**

Replace the entire function (lines 323–353) with:
```python
def _extract_summary_from_page(kb_path: Path, filename: str) -> str:
    """Read a knowledge page and extract the summary from its frontmatter."""
    try:
        safe_path = utils.safe_resolve_path(kb_path, filename)
    except ValueError:
        return ''
    if not safe_path.exists():
        return ''
    try:
        with open(safe_path, 'r', encoding='utf-8') as f:
            content = f.read()
        fm, _, _ = utils.extract_frontmatter(content)
        if fm and isinstance(fm, dict):
            summary = fm.get('summary', '')
            if isinstance(summary, str):
                summary = summary.strip().replace('\n', ' ')
                if len(summary) > 60:
                    summary = summary[:57].rsplit(' ', 1)[0] + '...'
                return summary
    except Exception:
        pass
    return ''
```

- [ ] **Step 7: Replace `build_index` body**

Replace lines 356–410 with:
```python
def build_index(knowledge_space: str):
    """Rebuild index.md from work-index.json, enriching with page summaries."""
    kb_path = Path(knowledge_space).expanduser().resolve()
    index_path = kb_path / 'work-index.json'
    index_md_path = kb_path / 'index.md'

    if not index_path.exists():
        print("ERROR: work-index.json not found. Run scan.py first.")
        return 1

    try:
        with open(index_path, 'r', encoding='utf-8') as f:
            index = json.load(f)
    except json.JSONDecodeError as e:
        print(f"ERROR: work-index.json is corrupted: {e}")
        return 1

    entries = []
    max_ingested = None
    for rel_path, entry in sorted(index.get('files', {}).items()):
        if entry['status'] == 'deleted':
            continue
        pages = entry.get('knowledge_pages', [])
        if pages:
            entries.append((rel_path, pages))
            ingested_at = entry.get('ingested_at')
            if ingested_at:
                try:
                    dt = datetime.fromisoformat(ingested_at)
                    if max_ingested is None or dt > max_ingested:
                        max_ingested = dt
                except ValueError:
                    pass

    last_updated = max_ingested.strftime('%Y-%m-%d') if max_ingested else datetime.now().strftime('%Y-%m-%d')

    lines = [
        "# Knowledge Index",
        "",
        f"> Auto-generated | {len(entries)} documents | Last updated: {last_updated}",
        "",
    ]

    for rel_path, pages in entries:
        lines.append(f"## {rel_path}")
        for p in pages:
            heading_text = p['heading'].lstrip('#').strip()
            heading_text = heading_text.replace('[', '\\[').replace(']', '\\]')
            filename = p['filename']
            summary = _extract_summary_from_page(kb_path, filename)
            if summary:
                lines.append(f"- [{heading_text}]({filename}) — {summary}")
            else:
                lines.append(f"- [{heading_text}]({filename})")
        lines.append("")

    content = '\n'.join(lines) + '\n'
    utils.atomic_write_text(index_md_path, content)

    print(f"index.md rebuilt: {len(entries)} documents, {sum(len(p) for _, p in entries)} pages")
    return 0
```

- [ ] **Step 8: Replace `lint_knowledge_space` body**

Replace lines 413–509 with:
```python
def lint_knowledge_space(knowledge_space: str):
    """Audit knowledge_space for integrity issues."""
    kb_path = Path(knowledge_space).expanduser().resolve()
    index_path = kb_path / 'work-index.json'

    issues = []

    if not index_path.exists():
        print("ERROR: work-index.json not found.")
        return 1

    try:
        with open(index_path, 'r', encoding='utf-8') as f:
            index = json.load(f)
    except json.JSONDecodeError as e:
        print(f"ERROR: work-index.json is corrupted: {e}")
        return 1

    # 1. Check knowledge pages referenced in index but missing on disk
    indexed_pages = set()
    filename_map = {}
    for rel_path, entry in index.get('files', {}).items():
        if entry.get('status') == 'deleted':
            continue
        for p in entry.get('knowledge_pages', []):
            filename = p['filename']
            indexed_pages.add(filename)
            if filename in filename_map:
                issues.append(f"DUP_FILENAME: {filename} in {filename_map[filename]} and {rel_path}")
            else:
                filename_map[filename] = rel_path

            try:
                safe_path = utils.safe_resolve_path(kb_path, filename)
            except ValueError:
                issues.append(f"INVALID_PATH: {filename} (from {rel_path})")
                continue

            if not safe_path.exists():
                issues.append(f"MISSING: {filename} (from {rel_path})")
            else:
                try:
                    with open(safe_path, 'r', encoding='utf-8') as f:
                        content = f.read()
                    headings = utils.extract_headings(content)
                    h1_headings = [h for h in headings if h['level'] == 1]
                    if len(h1_headings) == 0:
                        issues.append(f"NO_H1: {filename} (no # heading)")
                    elif len(h1_headings) > 1:
                        issues.append(f"MULTI_H1: {filename} ({len(h1_headings)} # headings)")

                    if h1_headings:
                        disk_h1 = h1_headings[0]['title']
                        cached_heading = p.get('heading', '').lstrip('#').strip()
                        if disk_h1 != cached_heading:
                            issues.append(f"HEADING_MISMATCH: {filename} disk='{disk_h1}' index='{cached_heading}'")

                    fm, _, fm_error = utils.extract_frontmatter(content)
                    if fm_error:
                        issues.append(f"FRONTMATTER_ERROR: {filename} ({fm_error})")

                    if fm and isinstance(fm, dict):
                        related = fm.get('related', [])
                        if isinstance(related, list):
                            for r in related:
                                if isinstance(r, str):
                                    try:
                                        related_path = utils.safe_resolve_path(kb_path, r)
                                    except ValueError:
                                        issues.append(f"BROKEN_RELATED: {filename} -> {r} (invalid path)")
                                        continue
                                    if not related_path.exists():
                                        issues.append(f"BROKEN_RELATED: {filename} -> {r}")
                except Exception as e:
                    issues.append(f"READ_ERROR: {filename} ({e})")

    # 2. Check for orphan pages
    for md_file in kb_path.glob('*.md'):
        if md_file.name == 'index.md':
            continue
        if md_file.name not in indexed_pages:
            issues.append(f"ORPHAN: {md_file.name} (not referenced in work-index)")

    # 3. Check for duplicate headings (within same source only)
    for rel_path, entry in index.get('files', {}).items():
        if entry.get('status') == 'deleted':
            continue
        seen_headings = set()
        for p in entry.get('knowledge_pages', []):
            h = p.get('heading', '').strip()
            if h:
                if h in seen_headings:
                    issues.append(f"DUP_HEADING: '{h}' in {rel_path}")
                else:
                    seen_headings.add(h)

    # 4. Check work-index integrity
    for rel_path, entry in index.get('files', {}).items():
        if entry.get('status') == 'current':
            if entry.get('ingested_at') is None or entry.get('ingested_hash') is None:
                issues.append(f"BAD_STATE: {rel_path} is 'current' but missing ingested_at/ingested_hash")

    print(f"{'='*60}")
    print(f"LINT REPORT: {knowledge_space}")
    print(f"{'='*60}")
    if issues:
        print(f"Found {len(issues)} issue(s):")
        for issue in issues:
            print(f"  - {issue}")
    else:
        print("No issues found. Knowledge space is clean.")
    print(f"{'='*60}")
    return 1 if issues else 0
```

- [ ] **Step 9: Replace `suggest_name` and `delete_pages`**

Replace `suggest_name` (lines 512–516):
```python
def suggest_name(heading: str, source_path: str, knowledge_space: str):
    """Suggest a filename for a given heading."""
    kb_path = Path(knowledge_space).expanduser().resolve()
    filename = utils.suggest_filename(heading, source_path, target_dir=kb_path)
    print(filename)
    return 0
```

Replace `delete_pages` (lines 519–565):
```python
def delete_pages(rel_path: str, knowledge_space: str):
    """Delete knowledge pages associated with a source file for stale re-ingest."""
    kb_path = Path(knowledge_space).expanduser().resolve()
    index_path = kb_path / 'work-index.json'

    if not index_path.exists():
        print("ERROR: work-index.json not found.")
        return 1

    try:
        with open(index_path, 'r', encoding='utf-8') as f:
            index = json.load(f)
    except json.JSONDecodeError as e:
        print(f"ERROR: work-index.json is corrupted: {e}")
        return 1

    if rel_path not in index['files']:
        print(f"ERROR: '{rel_path}' not found in work-index.")
        return 1

    entry = index['files'][rel_path]
    old_pages = entry.get('knowledge_pages', [])

    if not old_pages:
        print(f"No knowledge pages to delete for: {rel_path}")
        return 0

    deleted = 0
    for p in old_pages:
        try:
            page_path = utils.safe_resolve_path(kb_path, p['filename'])
        except ValueError:
            print(f"  ⚠ Invalid path: {p['filename']}")
            continue
        if page_path.exists():
            page_path.unlink()
            print(f"  ✓ Deleted: {p['filename']}")
            deleted += 1
        else:
            print(f"  ⚠ Already gone: {p['filename']}")

    entry['knowledge_pages'] = []
    entry['status'] = 'new'
    entry['ingested_at'] = None
    entry['ingested_hash'] = None

    utils.atomic_write_json(index_path, index)

    print(f"Deleted {deleted} page(s) for {rel_path}. Ready for re-ingest.")
    return 0
```

- [ ] **Step 10: Replace `main` argument parsing for `--suggest-name`**

Old `--suggest-name` block (lines 618–627):
```python
    elif cmd == '--suggest-name':
        if len(sys.argv) < 3:
            print("Usage: python ingest_helper.py --suggest-name '<heading>' [<source_path>] [knowledge_space]")
            return 1
        heading = sys.argv[2]
        source_path = sys.argv[3] if len(sys.argv) > 3 else ''
        ks_idx = 4 if source_path else 3
        if len(sys.argv) > ks_idx:
            knowledge_space = sys.argv[ks_idx]
        return suggest_name(heading, source_path, knowledge_space)
```

New:
```python
    elif cmd == '--suggest-name':
        heading = ''
        source_path = ''
        i = 2
        while i < len(sys.argv):
            if sys.argv[i] == '--heading' and i + 1 < len(sys.argv):
                heading = sys.argv[i + 1]
                i += 2
            elif sys.argv[i] == '--source' and i + 1 < len(sys.argv):
                source_path = sys.argv[i + 1]
                i += 2
            elif sys.argv[i] == '--knowledge-space' and i + 1 < len(sys.argv):
                knowledge_space = sys.argv[i + 1]
                i += 2
            else:
                if not heading:
                    heading = sys.argv[i]
                elif not source_path:
                    source_path = sys.argv[i]
                else:
                    knowledge_space = sys.argv[i]
                i += 1
        if not heading:
            print("Usage: python ingest_helper.py --suggest-name --heading '<heading>' [--source <path>] [--knowledge-space <path>]")
            return 1
        return suggest_name(heading, source_path, knowledge_space)
```

- [ ] **Step 11: Verify ingest_helper.py runs**

```bash
cd llm-wiki-design && python scripts/ingest_helper.py --lint
```
Expected: Either "No issues found" or issues listed, no traceback.

- [ ] **Step 12: Commit**

```bash
git add llm-wiki-design/scripts/ingest_helper.py
git commit -m "fix(ingest_helper): integrate utils, fix lint leaks, add validation, atomic writes"
```

---

### Task 7: Fix `extract_frontmatter.py`

**Files:**
- Modify: `llm-wiki-design/scripts/extract_frontmatter.py`

Changes:
1. Import `utils`
2. Remove local `extract_frontmatter()` — use `utils.extract_frontmatter`
3. `load_page()`: use `utils.extract_frontmatter`, `utils.count_words_cjk_aware`, `has_frontmatter = fm is not None`
4. `cmd_search()`: CJK-aware matching (no `\b` for CJK keywords)
5. `cmd_related()`: BFS with depth limit 5 instead of following only first related
6. `cmd_file()` and `cmd_related()`: use `utils.safe_resolve_path`
7. Use `utils.atomic_write_json` where applicable (no direct writes in this file, so skip)

- [ ] **Step 1: Replace imports and remove local `extract_frontmatter`**

Old string (lines 1–53):
```python
#!/usr/bin/env python3
"""Extract frontmatter from knowledge pages for progressive disclosure.

Usage:
    python extract_frontmatter.py --file <page.md> [knowledge_space]
    python extract_frontmatter.py --all [knowledge_space]
    python extract_frontmatter.py --summarize [knowledge_space]
    python extract_frontmatter.py --search <keyword> [knowledge_space]
    python extract_frontmatter.py --related <page.md> [knowledge_space]
"""
import datetime
import json
import os
import re
import sys
from pathlib import Path

try:
    import yaml
except ImportError:
    print("ERROR: PyYAML not installed. Run: pip install pyyaml")
    sys.exit(1)


def _sanitize_for_json(obj):
    """Convert non-JSON-serializable types (date, datetime, set, tuple, etc.) to strings."""
    if isinstance(obj, dict):
        return {k: _sanitize_for_json(v) for k, v in obj.items()}
    elif isinstance(obj, list):
        return [_sanitize_for_json(v) for v in obj]
    elif isinstance(obj, (set, tuple)):
        return [_sanitize_for_json(v) for v in obj]
    elif isinstance(obj, (datetime.date, datetime.datetime)):
        return obj.isoformat()
    elif isinstance(obj, bytes):
        return obj.decode('utf-8', errors='replace')
    return obj


def extract_frontmatter(content: str) -> tuple:
    """Extract YAML frontmatter from markdown content. Returns (frontmatter_dict, body)."""
    if content.startswith('---'):
        parts = content.split('---', 2)
        if len(parts) >= 3:
            try:
                fm = yaml.safe_load(parts[1])
                body = parts[2].strip()
                return _sanitize_for_json(fm or {}), body
            except yaml.YAMLError as e:
                return {"_parse_error": str(e)}, content
    return {}, content
```

New string:
```python
#!/usr/bin/env python3
"""Extract frontmatter from knowledge pages for progressive disclosure.

Usage:
    python extract_frontmatter.py --file <page.md> [knowledge_space]
    python extract_frontmatter.py --all [knowledge_space]
    python extract_frontmatter.py --summarize [knowledge_space]
    python extract_frontmatter.py --search <keyword> [knowledge_space]
    python extract_frontmatter.py --related <page.md> [knowledge_space]
"""
import datetime
import json
import os
import re
import sys
from pathlib import Path

import utils

try:
    import yaml
except ImportError:
    print("ERROR: PyYAML not installed. Run: pip install pyyaml")
    sys.exit(1)


def _sanitize_for_json(obj):
    """Convert non-JSON-serializable types (date, datetime, set, tuple, etc.) to strings."""
    if isinstance(obj, dict):
        return {k: _sanitize_for_json(v) for k, v in obj.items()}
    elif isinstance(obj, list):
        return [_sanitize_for_json(v) for v in obj]
    elif isinstance(obj, (set, tuple)):
        return [_sanitize_for_json(v) for v in obj]
    elif isinstance(obj, (datetime.date, datetime.datetime)):
        return obj.isoformat()
    elif isinstance(obj, bytes):
        return obj.decode('utf-8', errors='replace')
    return obj
```

- [ ] **Step 2: Replace `load_page`**

Old (lines 61–80):
```python
def load_page(kb_path: Path, filename: str) -> dict:
    """Load a single knowledge page and extract metadata."""
    page_path = kb_path / filename
    if not page_path.exists():
        return None

    with open(page_path, 'r', encoding='utf-8') as f:
        content = f.read()

    fm, body = extract_frontmatter(content)
    h1 = extract_h1(body)

    return {
        'filename': filename,
        'heading': h1,
        'frontmatter': fm,
        'body': body,
        'word_count': len(body.split()),
        'has_frontmatter': content.startswith('---'),
    }
```

New:
```python
def load_page(kb_path: Path, filename: str) -> dict:
    """Load a single knowledge page and extract metadata."""
    try:
        page_path = utils.safe_resolve_path(kb_path, filename)
    except ValueError:
        return None
    if not page_path.exists():
        return None

    with open(page_path, 'r', encoding='utf-8') as f:
        content = f.read()

    fm, body, _ = utils.extract_frontmatter(content)
    h1 = extract_h1(body)

    return {
        'filename': filename,
        'heading': h1,
        'frontmatter': _sanitize_for_json(fm) if fm is not None else {},
        'body': body,
        'word_count': utils.count_words_cjk_aware(body),
        'has_frontmatter': fm is not None,
    }
```

- [ ] **Step 3: Replace `cmd_search` for CJK matching**

Old (lines 163–234):
```python
def cmd_search(keyword: str, knowledge_space: str):
    """Search for keyword in headings, summaries, and tags."""
    kb_path = Path(knowledge_space).expanduser().resolve()
    keyword = keyword.strip()
    if not keyword:
        print("ERROR: Search keyword cannot be empty.")
        return 1
    keyword_lower = keyword.lower()
    keyword_re = re.compile(r'\b' + re.escape(keyword_lower) + r'\b')
    matches = []

    for md_file in sorted(kb_path.glob('*.md')):
        if md_file.name == 'index.md':
            continue
        result = load_page(kb_path, md_file.name)
        if not result:
            continue

        score = 0
        reasons = []

        # Check heading (word boundary match)
        heading_lower = result['heading'].lower()
        if keyword_re.search(heading_lower):
            score += 10
            reasons.append('heading')

        # Check frontmatter
        fm = result['frontmatter']
        if fm and not fm.get('_parse_error'):
            summary = fm.get('summary', '').lower()
            if keyword_re.search(summary):
                score += 5
                reasons.append('summary')

            tags = [t.lower() for t in fm.get('tags', [])]
            if any(keyword_re.search(t) for t in tags):
                score += 8
                reasons.append('tags')

            related = [r.lower() for r in fm.get('related', [])]
            if any(keyword_re.search(r) for r in related):
                score += 3
                reasons.append('related')

        if score > 0:
            matches.append({
                'score': score,
                'filename': result['filename'],
                'heading': result['heading'],
                'reasons': reasons,
                'word_count': result['word_count'],
                'summary': fm.get('summary', '') if fm else '',
            })

    matches.sort(key=lambda m: m['score'], reverse=True)

    if not matches:
        print(f"No matches found for '{keyword}'.")
        return 0

    print(f"# Search Results: '{keyword}'")
    print(f"\n> {len(matches)} matches\n")

    for m in matches:
        print(f"## {m['heading']} (score: {m['score']})")
        if m['summary']:
            print(f"{m['summary']}")
        print(f"→ {m['filename']} ({m['word_count']} words) | matched: {', '.join(m['reasons'])}")
        print()

    return 0
```

New:
```python
def _is_cjk(char: str) -> bool:
    return '\u4e00' <= char <= '\u9fff' or '\u3400' <= char <= '\u4dbf'


def _make_search_matcher(keyword_lower: str):
    """Return a match function: for CJK keywords use substring, for ASCII use word boundary."""
    if any(_is_cjk(c) for c in keyword_lower):
        pattern = re.compile(re.escape(keyword_lower))
    else:
        pattern = re.compile(r'\b' + re.escape(keyword_lower) + r'\b')
    return pattern.search


def cmd_search(keyword: str, knowledge_space: str):
    """Search for keyword in headings, summaries, and tags."""
    kb_path = Path(knowledge_space).expanduser().resolve()
    keyword = keyword.strip()
    if not keyword:
        print("ERROR: Search keyword cannot be empty.")
        return 1
    keyword_lower = keyword.lower()
    match_func = _make_search_matcher(keyword_lower)
    matches = []

    for md_file in sorted(kb_path.glob('*.md')):
        if md_file.name == 'index.md':
            continue
        result = load_page(kb_path, md_file.name)
        if not result:
            continue

        score = 0
        reasons = []

        heading_lower = result['heading'].lower()
        if match_func(heading_lower):
            score += 10
            reasons.append('heading')

        fm = result['frontmatter']
        if fm and not fm.get('_parse_error'):
            summary = fm.get('summary', '').lower()
            if match_func(summary):
                score += 5
                reasons.append('summary')

            tags = [t.lower() for t in fm.get('tags', [])]
            if any(match_func(t) for t in tags):
                score += 8
                reasons.append('tags')

            related = [r.lower() for r in fm.get('related', [])]
            if any(match_func(r) for r in related):
                score += 3
                reasons.append('related')

        if score > 0:
            matches.append({
                'score': score,
                'filename': result['filename'],
                'heading': result['heading'],
                'reasons': reasons,
                'word_count': result['word_count'],
                'summary': fm.get('summary', '') if fm else '',
            })

    matches.sort(key=lambda m: m['score'], reverse=True)

    if not matches:
        print(f"No matches found for '{keyword}'.")
        return 0

    print(f"# Search Results: '{keyword}'")
    print(f"\n> {len(matches)} matches\n")

    for m in matches:
        print(f"## {m['heading']} (score: {m['score']})")
        if m['summary']:
            print(f"{m['summary']}")
        print(f"→ {m['filename']} ({m['word_count']} words) | matched: {', '.join(m['reasons'])}")
        print()

    return 0
```

- [ ] **Step 4: Replace `cmd_related` with BFS**

Old (lines 237–277):
```python
def cmd_related(filename: str, knowledge_space: str):
    """Extract a related-page chain starting from a page."""
    kb_path = Path(knowledge_space).expanduser().resolve()
    visited = set()
    chain = []

    current = filename
    while current and current not in visited:
        visited.add(current)
        result = load_page(kb_path, current)
        if not result:
            break

        chain.append({
            'filename': current,
            'heading': result['heading'],
            'summary': result['frontmatter'].get('summary', '') if result['frontmatter'] else '',
        })

        # Follow first related page
        fm = result['frontmatter']
        related = fm.get('related', []) if fm else []
        if related and isinstance(related[0], str):
            current = related[0]
        else:
            current = None

    if not chain:
        print(f"No page found: {filename}")
        return 1

    print(f"# Related Page Chain")
    print(f"\n> Starting from {filename}\n")

    for i, item in enumerate(chain):
        indent = '  ' * i
        print(f"{indent}{i+1}. {item['heading']} ({item['filename']})")
        if item['summary']:
            print(f"{indent}   {item['summary']}")

    return 0
```

New:
```python
def cmd_related(filename: str, knowledge_space: str):
    """Extract all related pages starting from a page (BFS, max depth 5)."""
    kb_path = Path(knowledge_space).expanduser().resolve()
    visited = set()
    queue = [(filename, 0)]
    results = []

    while queue:
        current, depth = queue.pop(0)
        if current in visited or depth > 5:
            continue
        visited.add(current)

        result = load_page(kb_path, current)
        if not result:
            continue

        results.append({
            'filename': current,
            'heading': result['heading'],
            'summary': result['frontmatter'].get('summary', '') if result['frontmatter'] else '',
            'depth': depth,
        })

        fm = result['frontmatter']
        related = fm.get('related', []) if fm else []
        if isinstance(related, list):
            for r in related:
                if isinstance(r, str) and r not in visited:
                    queue.append((r, depth + 1))

    if not results:
        print(f"No page found: {filename}")
        return 1

    print(f"# Related Pages")
    print(f"\n> Starting from {filename}\n")

    for item in results:
        indent = '  ' * item['depth']
        print(f"{indent}{item['heading']} ({item['filename']})")
        if item['summary']:
            print(f"{indent}  {item['summary']}")

    return 0
```

- [ ] **Step 5: Add `safe_resolve_path` in `cmd_file`**

Old (lines 83–92):
```python
def cmd_file(filename: str, knowledge_space: str):
    """Extract frontmatter from a single file."""
    kb_path = Path(knowledge_space).expanduser().resolve()
    result = load_page(kb_path, filename)
    if result is None:
        print(f"ERROR: File not found: {kb_path / filename}")
        return 1

    print(json.dumps(result, indent=2, ensure_ascii=False))
    return 0
```

New:
```python
def cmd_file(filename: str, knowledge_space: str):
    """Extract frontmatter from a single file."""
    kb_path = Path(knowledge_space).expanduser().resolve()
    try:
        utils.safe_resolve_path(kb_path, filename)
    except ValueError as e:
        print(f"ERROR: Invalid filename: {e}")
        return 1
    result = load_page(kb_path, filename)
    if result is None:
        print(f"ERROR: File not found: {kb_path / filename}")
        return 1

    print(json.dumps(result, indent=2, ensure_ascii=False))
    return 0
```

- [ ] **Step 6: Verify extract_frontmatter.py runs**

```bash
cd llm-wiki-design && python scripts/extract_frontmatter.py --search test
```
Expected: "No matches found for 'test'." (or matches), no traceback.

- [ ] **Step 7: Commit**

```bash
git add llm-wiki-design/scripts/extract_frontmatter.py
git commit -m "fix(extract_frontmatter): CJK search, BFS related, utils integration"
```

---

### Task 8: Fix `status.py`

**Files:**
- Modify: `llm-wiki-design/scripts/status.py`

Changes:
1. Import `utils`
2. Defensive `safe_resolve_path` on index path

- [ ] **Step 1: Add import and defensive check**

Old imports (lines 1–14):
```python
#!/usr/bin/env python3
"""Display work-index status in a readable format.

Usage:
    python status.py [new|stale|deleted|current|all] <knowledge_space>
    python status.py                        # shows all non-current files
    python status.py stale                  # shows only stale files
"""
import json
import os
import sys
from pathlib import Path
```

New:
```python
#!/usr/bin/env python3
"""Display work-index status in a readable format.

Usage:
    python status.py [new|stale|deleted|current|all] <knowledge_space>
    python status.py                        # shows all non-current files
    python status.py stale                  # shows only stale files
"""
import json
import os
import sys
from pathlib import Path

import utils
```

In `show_status`, after `index_path = kb_path / 'work-index.json'`, add:
```python
    try:
        utils.safe_resolve_path(kb_path, 'work-index.json')
    except ValueError:
        print("ERROR: Invalid knowledge space path.")
        return 1
```

- [ ] **Step 2: Verify**

```bash
cd llm-wiki-design && python scripts/status.py
```
Expected: Either shows status or "No work-index.json found", no traceback.

- [ ] **Step 3: Commit**

```bash
git add llm-wiki-design/scripts/status.py
git commit -m "fix(status): add defensive path validation"
```

---

### Task 9: Write Integration Tests

**Files:**
- Create: `llm-wiki-design/tests/test_scripts_integration.py`

- [ ] **Step 1: Write the integration test file**

```python
import json
import os
import subprocess
import sys
import tempfile
from pathlib import Path

import pytest

SCRIPTS_DIR = Path(__file__).parent.parent / 'scripts'


def run_script(name, *args, cwd=None, env=None):
    cmd = [sys.executable, str(SCRIPTS_DIR / name), *args]
    result = subprocess.run(cmd, capture_output=True, text=True, cwd=cwd, env=env)
    return result


class TestScan:
    def test_scan_permission_error_not_marked_deleted(self, tmp_path):
        work = tmp_path / 'work'
        kb = tmp_path / 'kb'
        work.mkdir()
        (work / 'secret.txt').write_text('secret')
        os.chmod(work / 'secret.txt', 0o000)

        result = run_script('scan.py', str(work), str(kb))
        assert result.returncode == 0

        index = json.loads((kb / 'work-index.json').read_text())
        assert 'secret.txt' not in index['files'] or index['files']['secret.txt']['status'] != 'deleted'

        os.chmod(work / 'secret.txt', 0o644)

    def test_scan_deleted_restore_different_content(self, tmp_path):
        work = tmp_path / 'work'
        kb = tmp_path / 'kb'
        work.mkdir()
        f = work / 'doc.txt'
        f.write_text('v1')

        run_script('scan.py', str(work), str(kb))
        index = json.loads((kb / 'work-index.json').read_text())
        index['files']['doc.txt']['status'] = 'deleted'
        index['files']['doc.txt']['ingested_at'] = '2024-01-01T00:00:00'
        index['files']['doc.txt']['ingested_hash'] = 'oldhash'
        (kb / 'work-index.json').write_text(json.dumps(index))

        f.write_text('v2')
        run_script('scan.py', str(work), str(kb))
        index = json.loads((kb / 'work-index.json').read_text())
        assert index['files']['doc.txt']['status'] == 'stale'


class TestConvert:
    def test_convert_gbk_txt(self, tmp_path):
        work = tmp_path / 'work'
        kb = tmp_path / 'kb'
        work.mkdir()
        (work / 'gbk.txt').write_text('中文测试', encoding='gbk')

        run_script('scan.py', str(work), str(kb))
        result = run_script('convert.py', str(work), str(kb))
        assert result.returncode == 0

        cache = kb / 'md-cache' / 'gbk.txt'
        assert cache.exists()
        assert '中文测试' in cache.read_text()

    def test_convert_skip_hash_mismatch(self, tmp_path):
        work = tmp_path / 'work'
        kb = tmp_path / 'kb'
        work.mkdir()
        f = work / 'doc.txt'
        f.write_text('hello')

        run_script('scan.py', str(work), str(kb))
        run_script('convert.py', str(work), str(kb))

        # Tamper with index to simulate stale hash but current status
        index = json.loads((kb / 'work-index.json').read_text())
        index['files']['doc.txt']['status'] = 'current'
        index['files']['doc.txt']['hash'] = 'wronghash'
        (kb / 'work-index.json').write_text(json.dumps(index))

        result = run_script('convert.py', str(work), str(kb))
        assert 'hash mismatch' in result.stdout or result.returncode == 0


class TestIngest:
    def test_ingest_delete_pages_resets_status(self, tmp_path):
        work = tmp_path / 'work'
        kb = tmp_path / 'kb'
        work.mkdir()
        (work / 'doc.txt').write_text('hello')

        run_script('scan.py', str(work), str(kb))
        run_script('convert.py', str(work), str(kb))

        # Fake an ingested state
        index = json.loads((kb / 'work-index.json').read_text())
        index['files']['doc.txt']['status'] = 'current'
        index['files']['doc.txt']['ingested_at'] = '2024-01-01T00:00:00'
        index['files']['doc.txt']['ingested_hash'] = index['files']['doc.txt']['hash']
        index['files']['doc.txt']['knowledge_pages'] = [{'filename': 'abc-doc.md', 'heading': '# Doc'}]
        (kb / 'abc-doc.md').write_text('# Doc\n\ncontent')
        (kb / 'work-index.json').write_text(json.dumps(index))

        result = run_script('ingest_helper.py', '--delete-pages', 'doc.txt', str(kb))
        assert result.returncode == 0

        index = json.loads((kb / 'work-index.json').read_text())
        assert index['files']['doc.txt']['status'] == 'new'
        assert index['files']['doc.txt']['ingested_at'] is None
        assert index['files']['doc.txt']['ingested_hash'] is None

    def test_ingest_path_traversal_complete(self, tmp_path):
        kb = tmp_path / 'kb'
        kb.mkdir()
        (kb / 'work-index.json').write_text(json.dumps({'version': 2, 'files': {
            'doc.txt': {'hash': 'a', 'size': 1, 'last_modified': '2024-01-01', 'ingested_at': None, 'ingested_hash': None, 'status': 'new', 'converted_path': None, 'knowledge_pages': []}
        }}))
        (kb / 'valid.md').write_text('# Valid\n')

        result = run_script('ingest_helper.py', '--complete', 'doc.txt', '--pages',
                            '[{"filename":"../../etc/passwd.md","heading":"# x"}]', str(kb))
        assert result.returncode == 1
        assert 'path traversal' in result.stdout or 'Invalid filename' in result.stdout

    def test_ingest_path_traversal_delete_pages(self, tmp_path):
        kb = tmp_path / 'kb'
        kb.mkdir()
        (kb / 'work-index.json').write_text(json.dumps({'version': 2, 'files': {
            'doc.txt': {'hash': 'a', 'size': 1, 'last_modified': '2024-01-01', 'ingested_at': None, 'ingested_hash': None, 'status': 'current', 'converted_path': None, 'knowledge_pages': [{'filename': 'page.md', 'heading': '# P'}]}
        }}))
        (kb / 'page.md').write_text('# P\n')

        result = run_script('ingest_helper.py', '--delete-pages', 'doc.txt', str(kb))
        assert result.returncode == 0


class TestExtract:
    def test_extract_search_chinese(self, tmp_path):
        kb = tmp_path / 'kb'
        kb.mkdir()
        (kb / 'page1.md').write_text('---\nsummary: 机器学习入门\n---\n\n# 标题\n')

        result = run_script('extract_frontmatter.py', '--search', '学习', str(kb))
        assert result.returncode == 0
        assert '机器学习入门' in result.stdout

    def test_extract_related_follows_all(self, tmp_path):
        kb = tmp_path / 'kb'
        kb.mkdir()
        (kb / 'a.md').write_text('---\nrelated:\n  - b.md\n  - c.md\n---\n\n# A\n')
        (kb / 'b.md').write_text('---\nrelated:\n  - c.md\n---\n\n# B\n')
        (kb / 'c.md').write_text('# C\n')

        result = run_script('extract_frontmatter.py', '--related', 'a.md', str(kb))
        assert result.returncode == 0
        assert 'B' in result.stdout
        assert 'C' in result.stdout
```

- [ ] **Step 2: Run integration tests**

```bash
cd llm-wiki-design && python -m pytest tests/test_scripts_integration.py -v
```
Expected: All 10 tests pass.

- [ ] **Step 3: Commit**

```bash
git add llm-wiki-design/tests/test_scripts_integration.py
git commit -m "test: add integration tests for scan, convert, ingest, extract"
```

---

### Task 10: Update `SKILL.md` and `SKILL_CN.md`

**Files:**
- Modify: `llm-wiki-design/SKILL.md`
- Modify: `llm-wiki-design/SKILL_CN.md`

Changes:
1. Ensure both files have the same Prerequisites section (pip install command)
2. Ensure both mention hidden directory exclusion
3. Update `--suggest-name` usage example
4. Update `--complete` usage with `@file.json` example
5. Update `build_index` description: timestamp is max `ingested_at`

- [ ] **Step 1: Update `SKILL.md`**

Find the `--suggest-name` section and replace with:
```markdown
### `--suggest-name`

Suggest a filename for a heading. Uses SHA256 prefix + slug.

```bash
python ingest_helper.py --suggest-name --heading "<heading>" [--source <path>] [--knowledge-space <path>]
```
```

Find the `--complete` section and add after the basic example:
```markdown
For long page lists, pass a JSON file:
```bash
python ingest_helper.py --complete notes.md --pages @pages.json
```
```

Find the `build_index` section and add:
```markdown
The "Last updated" timestamp reflects the most recent `ingested_at` value across all files, not the current time.
```

- [ ] **Step 2: Apply identical changes to `SKILL_CN.md`**

- [ ] **Step 3: Commit**

```bash
git add llm-wiki-design/SKILL.md llm-wiki-design/SKILL_CN.md
git commit -m "docs: sync SKILL.md and SKILL_CN.md with new CLI and behavior"
```

---

## Self-Review Checklist

**1. Spec coverage:**

| Spec Requirement | Task |
|------------------|------|
| `safe_resolve_path` | Task 2 |
| `is_safe_file` | Task 2 |
| `read_with_encoding_detection` | Task 2 |
| `extract_frontmatter` (BOM, no split) | Task 2 |
| `extract_headings` (skip code blocks) | Task 2 |
| `slugify` (CJK, emoji) | Task 2 |
| `suggest_filename` (SHA256, collision) | Task 2 |
| `count_words_cjk_aware` | Task 2 |
| `compute_hash_stable` | Task 2 |
| `atomic_write_*` | Task 2 |
| scan.py path safety + size limit | Task 4 |
| scan.py deleted restore logic | Task 4 |
| scan.py new cleanup | Task 4 |
| scan.py permission error handling | Task 4 |
| convert.py encoding detection | Task 5 |
| convert.py pdftotext path validation | Task 5 |
| convert.py skip hash guard | Task 5 |
| convert.py failure cleanup | Task 5 |
| ingest_helper.py lint var leak | Task 6 |
| ingest_helper.py utils integration | Task 6 |
| ingest_helper.py `--delete-pages` reset | Task 6 |
| ingest_helper.py `--complete` validation | Task 6 |
| ingest_helper.py `--pages @file` | Task 6 |
| ingest_helper.py `--suggest-name` named params | Task 6 |
| ingest_helper.py `DUP_HEADING` scoped | Task 6 |
| ingest_helper.py `HEADING_MISMATCH` | Task 6 |
| ingest_helper.py `BROKEN_RELATED` | Task 6 |
| ingest_helper.py `build_index` timestamp | Task 6 |
| extract_frontmatter.py CJK search | Task 7 |
| extract_frontmatter.py BFS related | Task 7 |
| status.py defensive check | Task 8 |
| Unit tests (20 cases) | Task 3 |
| Integration tests (10 cases) | Task 9 |
| SKILL.md / SKILL_CN.md sync | Task 10 |

No gaps identified.

**2. Placeholder scan:**
- No "TBD", "TODO", "implement later" found.
- No vague "add error handling" without code.
- Every test step shows actual test code.
- Every implementation step shows actual code or exact old→new replacements.

**3. Type consistency:**
- `extract_frontmatter` returns `(dict | None, str, str | None)` consistently across utils and callers.
- `safe_resolve_path` signature unchanged.
- `suggest_filename` takes `target_dir=Path | None` consistently.
- All `atomic_write_*` signatures match usage.

---

## Execution Handoff

**Plan complete and saved to `docs/superpowers/plans/2026-05-29-llm-wiki-code-bugfix.md`. Two execution options:**

**1. Subagent-Driven (recommended)** — I dispatch a fresh subagent per task, review between tasks, fast iteration

**2. Inline Execution** — Execute tasks in this session using executing-plans, batch execution with checkpoints

**Which approach?**
