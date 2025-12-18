# TagStudio - Claude Code Reference

## Project Overview

TagStudio is a user-focused document management system for organizing photos and files. It's a Python-based desktop application built with PySide6 (Qt for Python) that provides powerful tagging and metadata management capabilities.

**Key Principles:**
- Privacy-oriented and open
- No proprietary formats or sidecar files
- Non-destructive to existing file structures
- Portable across platforms (Windows, macOS, Linux)
- Support for large libraries (several terabytes)

**Current Status:** Alpha v9.x.x
- Main branch is undergoing SQLite migration (from JSON-based storage)
- Feature backporting from Alpha-v9.4 branch is ongoing

## Architecture

### Tech Stack
- **Language:** Python 3.12
- **GUI Framework:** PySide6 (Qt 6)
- **Database:** SQLite (migrating from JSON)
- **Media Processing:** FFmpeg (for video thumbnails/playback)

### Directory Structure

```
tagstudio/
├── src/
│   ├── core/               # Core library and business logic
│   │   ├── library/        # Library management
│   │   │   ├── alchemy/    # SQLite/SQLAlchemy implementation
│   │   │   └── json/       # Legacy JSON implementation
│   │   ├── utils/          # Utility functions
│   │   ├── driver.py       # Core driver/controller
│   │   ├── ts_core.py      # Core TagStudio logic
│   │   └── ...
│   └── qt/                 # Qt/GUI layer
│       ├── widgets/        # Custom Qt widgets
│       ├── modals/         # Dialog windows
│       ├── helpers/        # Qt helper functions
│       ├── main_window.py  # Main application window
│       └── ts_qt.py        # Qt driver
├── tests/                  # PyTest test suite
├── tag_studio.py           # Application entry point
└── ...
```

### Key Files

- **Entry Point:** `tagstudio/tag_studio.py`
- **Core Library:** `tagstudio/src/core/ts_core.py`
- **Main Window:** `tagstudio/src/qt/main_window.py`
- **Qt Driver:** `tagstudio/src/qt/ts_qt.py`
- **Core Driver:** `tagstudio/src/core/driver.py`
- **SQLAlchemy Models:** `tagstudio/src/core/library/alchemy/models.py`

## Development Setup

### Prerequisites
- Python 3.12
- Ruff (linter/formatter)
- Mypy (type checker)
- PyTest (testing framework)

### Environment Setup

1. **Create virtual environment:**
   ```bash
   python3 -m venv .venv
   ```

2. **Activate environment:**
   - Windows (PowerShell): `.venv\Scripts\Activate.ps1`
   - Windows (CMD): `.venv\Scripts\activate.bat`
   - Linux/macOS: `source .venv/bin/activate`

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   pip install -r requirements-dev.txt  # For development
   ```

### Running the Application

- **Script (Linux/macOS):** `./TagStudio.sh`
- **Script (Windows):** `start_win.bat`
- **Direct:** `python3 tagstudio/tag_studio.py`

### Optional Arguments
- `--open <path>` / `-o <path>`: Open library at path on start
- `--config-file <path>` / `-c <path>`: Load specific config file

## Code Standards

### Style Guidelines

- **Max line width:** 100 characters
- **Imports:** Alphabetically ordered
- **Docstrings:** Google style for classes and functions
- **Text capitalization:** Title Case for UI elements
- **Follow PEP-8** for everything else

### Implementation Standards

**DO:**
- Use `pathlib` instead of `os.path`
- Use `sys.platform` instead of `os.name`
- Use `logging` instead of `print`
- Use `src` for local imports (not `tagstudio`)
- Write Google-style docstrings

**DON'T:**
- Make direct calls to `os` module
- Prepend imports with `tagstudio` (use `src`)
- Use nested f-strings
- Add excessive logging in production code

### Security
- Avoid command injection vulnerabilities
- Prevent XSS and SQL injection
- Follow OWASP top 10 guidelines

## Testing

### Running Tests
```bash
cd tagstudio
pytest tests/
```

### Test Structure
- `tests/macros/` - Macro functionality tests
- `tests/qt/` - Qt/GUI component tests
- `tests/test_*.py` - Core functionality tests

## Quality Checks

### Pre-commit Hook
Install to auto-format before commits:
```bash
pre-commit install
```

### Ruff (Linter & Formatter)
```bash
cd tagstudio
ruff check --config ../pyproject.toml .  # Lint
ruff format .                             # Format
```

### Mypy (Type Checker)
```bash
cd tagstudio
mkdir -p .mypy_cache  # First time only
mypy --install-types --non-interactive  # First time only
mypy --config-file ../pyproject.toml .
```

**Note:** Known issue with PySide v6.6.3 and Mypy. Use v6.6.2 if needed.

## Git Workflow

### Commit Messages
- Follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
- Format: `type(scope): description`
- Examples:
  - `feat: add video thumbnail support`
  - `fix(ui): correct tag display in preview panel`
  - `docs: update installation instructions`
  - `refactor: simplify library loading logic`

### Branch Strategy
- `main` - Active development (SQLite migration ongoing)
- `Alpha-v9.4` - Latest stable feature release
- Feature branches should be created for new work

## Common Tasks

### Adding a New Field Type
1. Define field in `src/core/field_template.py`
2. Add SQLAlchemy model in `src/core/library/alchemy/fields.py`
3. Create widget in `src/qt/widgets/fields.py`
4. Update UI handlers in relevant modal/window files

### Adding Thumbnail Support for New File Type
1. Check `src/core/media_types.py` for media type definitions
2. Implement thumbnailer in `src/qt/helpers/` or extend existing
3. Update `src/qt/widgets/thumb_renderer.py`

### Adding a New Modal Dialog
1. Create modal class in `src/qt/modals/`
2. Inherit from appropriate Qt dialog class
3. Connect to main window in `src/qt/main_window.py`

## Important Notes

### Current Migration Status
- **Active:** Migrating from JSON to SQLite storage
- **Branch:** Main branch is test bed for SQL parity
- **Compatibility:** Old libraries won't be corrupted but need conversion
- **Stable Version:** Use `Alpha-v9.4` branch for stable features

### Platform Support
- **Windows:** 10, 11
- **macOS:** 12.0+
- **Linux:** TBD (but actively supported)

### FFmpeg Dependency
- Required for video thumbnails and playback
- Users must install separately
- Not bundled with application

### Performance Considerations
- Designed to handle large libraries (multi-terabyte)
- Thumbnails should be cached (in development)
- Background operations should show progress indicators
- Avoid blocking UI thread

## Resources

- **Documentation:** https://docs.tagstud.io
- **Issues:** https://github.com/TagStudioDev/TagStudio/issues
- **Pull Requests:** https://github.com/TagStudioDev/TagStudio/pulls
- **Discord:** https://discord.com/invite/hRNnVKhF2G
- **Planned Features:** `/docs/updates/planned_features.md`

## Contributing Checklist

Before submitting a PR:
- [ ] Read planned features and FAQ
- [ ] Check existing issues and PRs
- [ ] Create/update issue for your feature
- [ ] Code passes Ruff linting
- [ ] Code passes Mypy type checking
- [ ] Tests added/updated and passing
- [ ] Docstrings added (Google style)
- [ ] Commit messages follow Conventional Commits
- [ ] PR has clear title and description

## Design Philosophy

### What TagStudio Will NOT Do
- Touch/move files without explicit user action
- Require library recreation after updates
- Use cloud integration (use virtual mounts instead)
- Use non-local LLMs like ChatGPT

### What TagStudio Prioritizes
1. The concept/goals (system-agnostic)
2. The metadata system (interoperable)
3. The application (reference implementation)
4. The name (subject to evolution)

## Quick Reference

### File Operations
- Files are never moved/modified automatically
- Only "Delete File(s)" feature touches files (with confirmation)
- Library tracks file locations, not file content

### Tag System
- Tags support composition (taggable tags / subtags)
- Tags have: name, shorthand, aliases, subtags, color
- First subtag shown in parentheses for context

### Entry System
- Entries represent files in library
- Each entry linked to file location
- Metadata stored separately from files
- Support for relinking moved/renamed files

---

*Last Updated: 2025-12-18*
*For TagStudio Alpha v9.x.x (main branch)*
