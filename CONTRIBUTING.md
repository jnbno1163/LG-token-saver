# Contributing to Token Saver

Thanks for helping make AI coding more efficient!

## How to Contribute

### Report Bugs
Open an issue using the Bug Report template. Include:
- Claude Code version
- Token Saver mode (Lite/Full/Ultra)
- What happened vs expected
- Token usage before/after (use `/cost`)

### Suggest Features
Open an issue using the Feature Request template. Explain the use case and estimated savings.

### Submit Pull Requests
1. Fork the repo
2. Create a branch: `git checkout -b feature/your-idea`
3. Make changes following existing patterns
4. Test: run a session with `/cost` before and after
5. Submit PR with before/after token counts

### Add New Rules
New optimization rules should include:
- Measurable savings (%) from at least 3 test sessions
- No external dependencies (keep zero-install promise)
- Works across project types (keep universal promise)

## Development

```bash
git clone https://github.com/ccjie/token-saver.git
cp SKILL.md ~/.claude/skills/token-saver/
# Test with /cost before and after
```

## Code of Conduct

This project follows the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md).
