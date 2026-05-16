# Contributing to Claude for Financial Services

Thank you for your interest in contributing to Claude for Financial Services! This document provides guidelines and instructions for contributing to the project.

## Table of Contents

- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Project Structure](#project-structure)
- [Types of Contributions](#types-of-contributions)
- [Submitting Changes](#submitting-changes)
- [Code Style](#code-style)
- [Testing](#testing)
- [Documentation](#documentation)

## Getting Started

### Prerequisites

- Python 3.8 or higher
- Git
- Basic understanding of financial services workflows (helpful but not required)

### Setting Up Your Development Environment

1. Fork the repository on GitHub
2. Clone your fork locally:
   ```bash
   git clone https://github.com/your-username/financial-services.git
   cd financial-services
   ```

3. Install Python dependencies:
   ```bash
   pip install pyyaml
   ```

4. Create a new branch for your contribution:
   ```bash
   git checkout -b your-feature-branch
   ```

## Development Workflow

### Before You Start

1. Check existing issues to see if someone is already working on your idea
2. If not, create a new issue describing your proposed change
3. Wait for feedback from maintainers before starting implementation

### Making Changes

1. Make your changes following the [Code Style](#code-style) guidelines
2. Test your changes (see [Testing](#testing))
3. Update documentation if needed
4. Commit your changes with clear messages (see [Commit Messages](#commit-messages))

### Validation

Before submitting, run the validation script to ensure your changes don't break the project:

```bash
python3 scripts/check.py
```

This validates:
- YAML and JSON parsing
- Agent frontmatter
- File references in manifests
- Bundled skill consistency

### Skill Synchronization

If you modify a skill in a vertical plugin, you must sync it to all agent plugins that bundle it:

```bash
python3 scripts/sync-agent-skills.py
```

## Project Structure

```
financial-services/
├── plugins/
│   ├── agent-plugins/          # Named agents (self-contained)
│   ├── vertical-plugins/       # Skill bundles by FSI vertical
│   └── partner-built/          # Partner-authored plugins
├── managed-agent-cookbooks/    # Claude Managed Agent templates
├── scripts/                    # Deployment and validation scripts
├── claude-for-msft-365-install/  # Microsoft 365 add-in tooling
└── .github/workflows/          # CI/CD workflows
```

### Key Concepts

- **Skills**: Domain expertise and workflows (markdown-based)
- **Commands**: Slash actions triggered by users
- **Agents**: End-to-end workflow units
- **Connectors**: MCP servers for data integration

## Types of Contributions

### Documentation

- Adding README files for plugins or skills
- Improving existing documentation
- Adding examples or use cases
- Fixing typos or clarifying explanations

### Bug Fixes

- Fixing errors in scripts
- Correcting YAML/JSON syntax errors
- Resolving file reference issues
- Fixing logic errors in validation scripts

### Features

- Adding new skills to vertical plugins
- Creating new agents
- Adding new commands
- Implementing new validation checks

### Code Quality

- Adding type hints to Python scripts
- Improving error handling
- Adding docstrings
- Refactoring for clarity

### Testing

- Adding unit tests for scripts
- Adding integration tests
- Improving test coverage
- Adding test fixtures

## Submitting Changes

### Branch Naming

Use descriptive branch names following these patterns:

- `add-readme-fund-admin` - Adding documentation
- `fix-sync-error-handling` - Fixing a bug
- `feat-add-unit-tests` - Adding a feature
- `refactor-check-py` - Refactoring code

### Commit Messages

Follow conventional commits format:

```
type(scope): description
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `test`: Test additions or changes
- `refactor`: Code refactoring
- `chore`: Maintenance tasks

Examples:
- `feat(tests): add unit tests for check.py`
- `fix(scripts): add error handling to sync-agent-skills.py`
- `docs(readme): add README for fund-admin vertical plugin`

### Pull Request Process

1. Push your branch to your fork:
   ```bash
   git push origin your-feature-branch
   ```

2. Create a pull request on GitHub
3. Fill in the PR template with:
   - Description of changes
   - Type of change (bug fix, feature, etc.)
   - Related issue number
   - Testing performed
   - Checklist items

4. Wait for code review
5. Address review comments
6. Once approved, maintainers will merge

### PR Description Template

```markdown
## Description
Brief description of changes (2-3 sentences)

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Refactoring
- [ ] Test addition

## Related Issue
Fixes #123 (if applicable)

## Testing
- [ ] Ran `python3 scripts/check.py` - passes
- [ ] Ran `bash scripts/test-cookbooks.sh` - passes
- [ ] Added unit tests (if applicable)
- [ ] Manually tested the changes

## Checklist
- [ ] Code follows project style guidelines
- [ ] Self-reviewed the code
- [ ] Commented complex code sections
- [ ] Updated documentation (if needed)
- [ ] No new warnings generated
```

## Code Style

### Python

- Follow PEP 8 guidelines
- Use meaningful variable and function names
- Add docstrings to functions and classes
- Keep functions focused and small
- Add type hints where appropriate

### Markdown

- Use proper heading hierarchy
- Use code blocks with language specification
- Keep lines under 100 characters when possible
- Use consistent formatting

### YAML/JSON

- Use 2-space indentation for YAML
- Ensure valid syntax before committing
- Use consistent key ordering
- Add comments for complex configurations

## Testing

### Running Validation

Before submitting, always run:

```bash
python3 scripts/check.py
```

### Testing Cookbooks

To test managed-agent cookbooks:

```bash
bash scripts/test-cookbooks.sh
```

### Adding Tests

When adding new functionality, consider adding tests:
- Unit tests for Python scripts
- Integration tests for workflows
- Validation tests for YAML/JSON schemas

## Documentation

### Skill Documentation

When creating or modifying skills:
- Include clear description in frontmatter
- Explain when to use the skill
- Provide examples
- Document any bundled resources

### Plugin Documentation

Each plugin should have a README.md with:
- Purpose and overview
- List of skills/commands
- Installation instructions
- Usage examples

## Getting Help

- Check existing issues for similar problems
- Read the main README.md for project overview
- Review CLAUDE.md for detailed structure information
- Ask questions in issues if something is unclear

## Code of Conduct

Be respectful and constructive in all interactions. We welcome contributors from all backgrounds and experience levels.
