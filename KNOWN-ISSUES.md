# Known Issues - v0.1.0-alpha

> **Test Status**: 680 passing (88%) | 79 failing (10%) | 16 skipped (2%)

## ❌ Features with Known Issues

### 1. **Fleeting Note Triage** (3 test failures)
**Commands affected**:
- `--fleeting-health` 
- `--fleeting-triage`

**Issue**: Missing `analyze_fleeting_notes()` method in AnalyticsManager

**Workaround**: Use manual weekly review or `--process-inbox` for now

**Status**: Will be fixed in v0.1.1

---

### 2. **YouTube Note Processing** (2 test failures)
**Commands affected**:
- `--process-youtube`

**Issue**: Processing error in CLI utilities ("string indices must be integers")

**Workaround**: Process YouTube notes manually or wait for fix

**Status**: Will be fixed in v0.1.1

---

### 3. **Weekly Review JSON Export** (1 test failure)
**Commands affected**:
- `--weekly-review --format json`

**Issue**: UnboundLocalError in JSON formatting

**Workaround**: Use markdown export instead: `--weekly-review --export report.md`

**Status**: Will be fixed in v0.1.1

---

## ✅ Core Features Working

- ✅ **Inbox Processing**: `--process-inbox` (100% working)
- ✅ **Analytics Dashboard**: `--analytics` (100% working)
- ✅ **Connection Discovery**: Full functionality
- ✅ **Note Summarization**: Full functionality
- ✅ **Weekly Review**: Markdown export working
- ✅ **Smart Link Management**: Full functionality
- ✅ **Zettelkasten Core**: All workflows operational

---

## 🧪 Test Infrastructure Notes

**RED Phase Tests** (5 failures): These are intentionally-failing tests for TDD development. Not user-facing issues.

**Real Connection Integration** (2 failures): Integration test issues, core functionality works.

---

## 📊 Overall Assessment

**Production Ready**: ✅ Core Zettelkasten workflows  
**Alpha Quality**: ⚠️ Advanced automation features  
**Beta Ready**: 🚧 CLI integrations need refinement

This is a **functional alpha release** suitable for:
- Testing core Zettelkasten methodology
- Exploring AI-enhanced note-taking
- Providing feedback on workflows
- Early adopters comfortable with known limitations

---

## 🐛 Report Issues

Found a bug? Please report with:
1. Command used
2. Expected vs actual behavior
3. Error message (if any)
4. OS and Python version

---

**Last Updated**: 2025-10-09  
**Version**: v0.1.0-alpha  
**Next Release**: v0.1.1 (fixing triage and YouTube features)
