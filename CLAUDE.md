# CLAUDE.md - AI Assistant Guide for claude-code Repository

**Last Updated:** 2026-01-13
**Repository:** DPSUnlimited/claude-code
**Purpose:** Comprehensive guide for AI assistants working with this codebase

---

## 📋 Table of Contents

1. [Repository Overview](#repository-overview)
2. [Codebase Structure](#codebase-structure)
3. [Development Workflow](#development-workflow)
4. [Coding Conventions](#coding-conventions)
5. [Git Practices](#git-practices)
6. [Testing Guidelines](#testing-guidelines)
7. [Documentation Standards](#documentation-standards)
8. [AI Assistant Best Practices](#ai-assistant-best-practices)
9. [Common Tasks](#common-tasks)
10. [Troubleshooting](#troubleshooting)

---

## 🎯 Repository Overview

### Project Status
This repository is currently in **initial setup phase**. As the project evolves, this document should be updated to reflect the actual codebase structure and conventions.

### Technology Stack
*To be determined - update this section as the project stack is defined*

Potential areas to document:
- Programming languages
- Frameworks and libraries
- Build tools
- Runtime environments
- Database systems
- API technologies

### Project Goals
*Document the primary objectives and use cases for this repository*

---

## 📁 Codebase Structure

### Recommended Directory Layout

```
claude-code/
├── src/                    # Source code
│   ├── components/        # Reusable components
│   ├── services/          # Business logic and services
│   ├── utils/             # Utility functions and helpers
│   ├── types/             # Type definitions
│   └── config/            # Configuration files
├── tests/                 # Test files
│   ├── unit/             # Unit tests
│   ├── integration/      # Integration tests
│   └── e2e/              # End-to-end tests
├── docs/                  # Documentation
│   ├── api/              # API documentation
│   ├── guides/           # User guides
│   └── architecture/     # Architecture decisions
├── scripts/               # Build and deployment scripts
├── .github/               # GitHub workflows and templates
├── CLAUDE.md             # This file - AI assistant guide
├── README.md             # Project overview
├── CONTRIBUTING.md       # Contribution guidelines
└── package.json          # Project dependencies (if Node.js)
```

### Key Directories

**Update this section as directories are created:**

- **`src/`** - Main source code directory
- **`tests/`** - All test files and test utilities
- **`docs/`** - Project documentation and guides
- **`scripts/`** - Automation and deployment scripts

---

## 🔄 Development Workflow

### Branch Strategy

**Main Branches:**
- `main` or `master` - Production-ready code
- `develop` - Integration branch for features

**Feature Branches:**
- Pattern: `claude/claude-md-<session-id>-<identifier>`
- Example: `claude/claude-md-mkcsydb5lncfbye9-JdiwY`
- Always branch from the latest `develop` or `main`

### Workflow Steps

1. **Start New Feature**
   ```bash
   git checkout -b claude/feature-name-<session-id>
   ```

2. **Make Changes**
   - Write code following conventions
   - Add tests for new functionality
   - Update documentation as needed

3. **Commit Changes**
   ```bash
   git add .
   git commit -m "type: descriptive message"
   ```

4. **Push to Remote**
   ```bash
   git push -u origin <branch-name>
   ```

5. **Create Pull Request**
   - Use GitHub CLI or web interface
   - Include clear description of changes
   - Reference any related issues

---

## 💻 Coding Conventions

### General Principles

1. **Simplicity First**
   - Avoid over-engineering
   - Don't add features not explicitly requested
   - Keep solutions focused and minimal

2. **Code Quality**
   - Write self-documenting code
   - Add comments only where logic isn't self-evident
   - Follow language-specific best practices

3. **Security**
   - Validate all external inputs
   - Avoid OWASP Top 10 vulnerabilities
   - Never commit secrets or credentials

### Naming Conventions

**Update based on project language:**

- **Variables:** `camelCase` or `snake_case`
- **Functions:** `camelCase` or `snake_case`
- **Classes:** `PascalCase`
- **Constants:** `UPPER_SNAKE_CASE`
- **Files:** Follow language conventions

### Code Style

- Use consistent indentation (2 or 4 spaces)
- Keep lines under 100 characters where practical
- Use meaningful variable and function names
- Group related code together

### Error Handling

- Validate at system boundaries (user input, external APIs)
- Don't add error handling for scenarios that can't happen
- Provide clear, actionable error messages
- Log errors with appropriate context

---

## 🔧 Git Practices

### Commit Messages

Follow conventional commit format:

```
<type>: <subject>

<body>

<footer>
```

**Types:**
- `feat` - New feature
- `fix` - Bug fix
- `docs` - Documentation changes
- `refactor` - Code refactoring
- `test` - Adding or updating tests
- `chore` - Maintenance tasks
- `perf` - Performance improvements

**Example:**
```
feat: add user authentication system

Implement JWT-based authentication with refresh tokens.
Includes login, logout, and token refresh endpoints.

Closes #123
```

### Git Safety Rules

**NEVER:**
- Update git config without explicit permission
- Run destructive commands (force push, hard reset) without user request
- Skip hooks (--no-verify, --no-gpg-sign)
- Force push to main/master branches
- Commit files with secrets (.env, credentials.json)

**ALWAYS:**
- Review changes before committing
- Use descriptive commit messages
- Push to feature branches, not main
- Create pull requests for code review

### Push/Pull Practices

**For git push:**
```bash
git push -u origin <branch-name>
```
- Retry up to 4 times on network errors (2s, 4s, 8s, 16s backoff)
- Verify branch name starts with 'claude/' and includes session ID

**For git fetch/pull:**
```bash
git fetch origin <branch-name>
git pull origin <branch-name>
```
- Use same retry logic for network failures

---

## 🧪 Testing Guidelines

### Test Structure

**Unit Tests:**
- Test individual functions and methods
- Mock external dependencies
- Fast execution
- High coverage for core logic

**Integration Tests:**
- Test component interactions
- Use real dependencies where practical
- Verify data flow between components

**End-to-End Tests:**
- Test complete user workflows
- Run against production-like environment
- Focus on critical paths

### Testing Best Practices

1. **Write tests for:**
   - New features (always)
   - Bug fixes (reproduce bug first)
   - Edge cases and error conditions
   - Critical business logic

2. **Test naming:**
   - Descriptive test names
   - Follow pattern: `should_expectedBehavior_when_condition`

3. **Test organization:**
   - One test file per source file
   - Group related tests together
   - Keep tests independent and isolated

### Running Tests

**Update with actual commands:**
```bash
# Run all tests
npm test

# Run specific test suite
npm test -- path/to/test

# Run with coverage
npm test -- --coverage

# Watch mode
npm test -- --watch
```

---

## 📚 Documentation Standards

### Code Documentation

**When to add comments:**
- Complex algorithms or business logic
- Non-obvious workarounds or hacks
- Public API functions and classes
- Important architectural decisions

**When NOT to add comments:**
- Self-evident code
- Code you didn't change (unless fixing a bug)
- Redundant explanations

### File Headers

**For significant files, consider adding:**
```javascript
/**
 * Filename: example.js
 * Purpose: Brief description of file's responsibility
 * Last Modified: YYYY-MM-DD
 */
```

### README Files

Each major directory should have a README explaining:
- Purpose of the directory
- Key files and their roles
- How to use/test the code
- Dependencies and requirements

### API Documentation

Document all public APIs with:
- Function/method purpose
- Parameters and types
- Return values
- Exceptions or errors
- Usage examples

---

## 🤖 AI Assistant Best Practices

### Before Making Changes

1. **Read First**
   - NEVER propose changes without reading the code
   - Use Read tool for specific files
   - Use Explore agent for codebase exploration

2. **Understand Context**
   - Review related files
   - Check existing patterns
   - Understand the user's goal

3. **Plan Complex Tasks**
   - Use TodoWrite tool for multi-step tasks
   - Break down into manageable pieces
   - Track progress visibly

### During Implementation

1. **Follow Existing Patterns**
   - Match existing code style
   - Use established conventions
   - Don't introduce new patterns without reason

2. **Minimize Changes**
   - Only modify what's necessary
   - Don't refactor unrelated code
   - Avoid scope creep

3. **Security First**
   - Validate external inputs
   - Avoid injection vulnerabilities
   - Never commit secrets
   - Fix security issues immediately

4. **Test Your Changes**
   - Run existing tests
   - Add new tests for new code
   - Verify changes work as expected

### After Changes

1. **Review Your Work**
   - Check all modified files
   - Ensure no unintended changes
   - Verify tests pass

2. **Commit Properly**
   - Clear, descriptive messages
   - Logical grouping of changes
   - Follow commit conventions

3. **Create Quality PRs**
   - Summarize all changes (not just last commit)
   - Include test plan
   - Reference related issues

### Tool Usage Guidelines

**Prefer specialized tools:**
- **Read** instead of `cat/head/tail`
- **Edit** instead of `sed/awk`
- **Write** instead of `echo >/cat <<EOF`
- **Glob** instead of `find/ls`
- **Grep** instead of `grep/rg`

**Use Task agents for:**
- Codebase exploration
- Multi-step research
- Complex searches
- Background tasks

**Parallel execution:**
- Run independent tool calls together
- Use sequential calls only when dependent
- Maximize efficiency

---

## 🛠️ Common Tasks

### Adding a New Feature

1. Create feature branch
2. Plan implementation with TodoWrite
3. Read relevant existing code
4. Implement feature following conventions
5. Add tests
6. Update documentation
7. Commit and push
8. Create pull request

### Fixing a Bug

1. Reproduce the bug
2. Write failing test
3. Fix the bug
4. Verify test passes
5. Check for similar issues
6. Commit with "fix:" prefix

### Refactoring Code

1. Only refactor when explicitly requested
2. Ensure tests exist first
3. Make small, incremental changes
4. Keep tests passing
5. Don't change behavior

### Updating Documentation

1. Keep docs close to code
2. Update when changing functionality
3. Be concise and clear
4. Include examples
5. Use markdown formatting

---

## 🔍 Troubleshooting

### Common Issues

**Build Failures:**
1. Check dependency versions
2. Clear build cache
3. Review error messages
4. Check recent changes

**Test Failures:**
1. Run tests locally
2. Check test isolation
3. Review recent commits
4. Verify test data

**Git Issues:**
1. Check branch name format
2. Verify remote connection
3. Review git status
4. Check for conflicts

**Network Errors (Push/Pull):**
1. Retry with exponential backoff
2. Check network connection
3. Verify repository permissions
4. Try alternate network

### Getting Help

1. Check this CLAUDE.md file
2. Review project README
3. Search existing issues
4. Check commit history
5. Ask the user for clarification

---

## 📝 Maintenance Notes

### Updating This Document

This CLAUDE.md should be updated when:
- Project structure changes
- New conventions are adopted
- Development workflow evolves
- New tools or frameworks are added
- Common issues are discovered

### Version History

| Date | Changes | Updated By |
|------|---------|------------|
| 2026-01-13 | Initial creation | Claude AI |

---

## 🎓 Additional Resources

### Learning Materials
*Add links to relevant documentation, tutorials, and guides*

### Related Projects
*List any related repositories or dependencies*

### External Documentation
*Link to framework docs, API references, etc.*

---

## ⚖️ License & Contributing

Please refer to:
- `LICENSE` file for licensing information
- `CONTRIBUTING.md` for contribution guidelines
- Project README for general information

---

**Remember:** This is a living document. Keep it updated as the project evolves. Good documentation helps all contributors, human and AI alike, work more effectively.
