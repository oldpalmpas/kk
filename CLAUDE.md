# CLAUDE.md - AI Assistant Guide for kk Repository

**Last Updated:** 2025-11-20
**Repository Status:** New/Empty Project
**Current Branch:** `claude/claude-md-mi7tt40tpu03d7re-01AE4PZCqmHsDRV4feTAr4fH`

---

## Repository Overview

### Current State
This is a **newly initialized repository** with minimal structure. As of the last update, the repository contains:
- A basic README.md file
- Git version control initialized
- No production code yet
- No dependencies or configuration files
- No testing infrastructure

### Project Purpose
**To be determined.** This section should be updated once the project's purpose is defined.

---

## Repository Structure

### Current Directory Layout
```
/home/user/kk/
├── .git/           # Git version control
├── README.md       # Project title/documentation
└── CLAUDE.md       # This file - AI assistant guide
```

### Recommended Future Structure
As the project grows, consider organizing code following these patterns:

```
/home/user/kk/
├── src/            # Source code
├── tests/          # Test files
├── docs/           # Documentation
├── config/         # Configuration files
├── scripts/        # Build/utility scripts
├── .gitignore      # Git ignore patterns
├── README.md       # User-facing documentation
└── CLAUDE.md       # AI assistant guide (this file)
```

---

## Development Guidelines for AI Assistants

### 1. Code Quality Standards

#### General Principles
- **Readability First:** Write clear, self-documenting code with meaningful variable/function names
- **DRY (Don't Repeat Yourself):** Avoid code duplication
- **SOLID Principles:** Follow object-oriented design principles when applicable
- **Security:** Always consider security implications (SQL injection, XSS, command injection, etc.)
- **Error Handling:** Implement proper error handling and validation

#### Code Style
- Use consistent indentation (2 or 4 spaces based on language conventions)
- Follow language-specific style guides (PEP 8 for Python, Airbnb for JavaScript, etc.)
- Keep functions small and focused (single responsibility)
- Limit line length to 80-120 characters
- Use meaningful comments for complex logic, but prefer self-explanatory code

### 2. Security Best Practices

Always check for and prevent:
- **Injection Vulnerabilities:** SQL, command, LDAP, XPath injection
- **Cross-Site Scripting (XSS):** Sanitize user inputs
- **Cross-Site Request Forgery (CSRF):** Implement CSRF tokens
- **Authentication/Authorization Issues:** Proper access controls
- **Sensitive Data Exposure:** Never commit secrets, API keys, or passwords
- **Insecure Dependencies:** Regularly update and audit dependencies
- **Insecure Deserialization:** Validate and sanitize serialized data

### 3. Version Control Practices

#### Branching Strategy
- **Main/Master Branch:** Protected, production-ready code
- **Feature Branches:** `feature/descriptive-name` for new features
- **Bug Fix Branches:** `fix/descriptive-name` for bug fixes
- **Claude Branches:** `claude/claude-md-*` for AI assistant work (auto-generated)

#### Commit Guidelines
- Write clear, descriptive commit messages
- Use conventional commit format when possible:
  - `feat:` for new features
  - `fix:` for bug fixes
  - `docs:` for documentation
  - `refactor:` for code refactoring
  - `test:` for test additions/changes
  - `chore:` for maintenance tasks
- Keep commits atomic and focused on a single concern
- Never commit sensitive information (keys, tokens, passwords)

#### Git Workflow
1. Create feature branch from main
2. Make changes with clear commits
3. Test thoroughly
4. Push to remote branch
5. Create pull request with detailed description
6. Address review feedback
7. Merge when approved

### 4. Testing Requirements

#### Test Coverage Goals
- Aim for 80%+ code coverage
- All critical paths must have tests
- Test edge cases and error conditions
- Include integration tests for key workflows

#### Test Organization
- Mirror source structure in test directories
- Use descriptive test names that explain what's being tested
- Follow AAA pattern: Arrange, Act, Assert
- Keep tests independent and repeatable

#### Test Types to Implement
- **Unit Tests:** Test individual functions/methods
- **Integration Tests:** Test component interactions
- **End-to-End Tests:** Test complete workflows
- **Performance Tests:** For critical performance paths
- **Security Tests:** For authentication, authorization, input validation

### 5. Documentation Standards

#### Code Documentation
- Document all public APIs, functions, and classes
- Include parameter types and return values
- Provide usage examples for complex functionality
- Document assumptions and limitations
- Keep documentation up-to-date with code changes

#### Project Documentation
- **README.md:** Overview, setup instructions, basic usage
- **CLAUDE.md:** This file - AI assistant guidelines (keep updated!)
- **API Documentation:** For any APIs or public interfaces
- **Architecture Docs:** For system design and architecture decisions
- **CHANGELOG.md:** Track notable changes between versions

### 6. Dependencies and Configuration

#### When Adding Dependencies
- Research the package thoroughly (maintenance, security, license)
- Choose well-maintained, popular libraries when possible
- Document why each dependency is needed
- Keep dependencies up-to-date
- Use lock files (package-lock.json, requirements.txt, etc.)

#### Configuration Management
- Use environment variables for environment-specific config
- Never hardcode sensitive values
- Provide `.env.example` template (but never commit `.env`)
- Document all required configuration options
- Use sensible defaults where appropriate

### 7. Error Handling and Logging

#### Error Handling
- Use try-catch/error handling appropriately
- Provide meaningful error messages
- Log errors with sufficient context
- Gracefully degrade when possible
- Validate inputs early

#### Logging
- Use appropriate log levels (DEBUG, INFO, WARN, ERROR)
- Include contextual information in logs
- Don't log sensitive information
- Make logs searchable and structured
- Consider using structured logging (JSON) for production

---

## AI Assistant Workflow

### When Starting a New Task

1. **Understand Requirements**
   - Read the task description carefully
   - Ask clarifying questions if needed
   - Identify the scope and deliverables

2. **Research Context**
   - Read relevant files
   - Understand existing patterns and conventions
   - Check for similar implementations

3. **Plan Approach**
   - Use TodoWrite to track tasks
   - Break down complex tasks into steps
   - Consider edge cases and error handling

4. **Implement Changes**
   - Follow code quality standards
   - Write tests alongside code
   - Document as you go
   - Check for security vulnerabilities

5. **Verify and Test**
   - Run tests and ensure they pass
   - Check for lint errors
   - Verify the implementation meets requirements
   - Test edge cases

6. **Commit and Document**
   - Write clear commit messages
   - Update documentation if needed
   - Update this CLAUDE.md if patterns change

### Code Review Checklist

Before committing code, verify:
- [ ] Code follows style guidelines
- [ ] Security vulnerabilities addressed
- [ ] Tests written and passing
- [ ] Documentation updated
- [ ] No sensitive data in commits
- [ ] Error handling implemented
- [ ] Code is DRY and maintainable
- [ ] Commit message is clear

---

## Common Patterns and Conventions

### File Naming
- Use lowercase with hyphens for file names: `user-service.js`
- Or use camelCase/PascalCase based on language conventions
- Be consistent within the project

### Variable Naming
- Use descriptive names: `userCount` not `uc`
- Boolean variables should be questions: `isActive`, `hasPermission`
- Constants in UPPER_SNAKE_CASE
- Classes in PascalCase
- Functions/methods in camelCase (or snake_case for Python)

### Function Design
- Keep functions short (< 50 lines ideally)
- Single responsibility per function
- Limit parameters (3-4 max, use objects for more)
- Return early to reduce nesting
- Avoid side effects when possible

---

## Technology Stack

**To be determined as the project develops.**

When technologies are chosen, document:
- Language(s) and version(s)
- Framework(s)
- Database(s)
- Build tools
- Testing frameworks
- Deployment platform
- Key libraries

---

## Development Environment Setup

**To be documented once dependencies are added.**

Future sections should include:
1. Prerequisites (language runtime, tools)
2. Installation steps
3. Configuration requirements
4. Running the application
5. Running tests
6. Common development tasks

---

## Troubleshooting and FAQs

**To be populated as common issues arise.**

---

## Change Log for CLAUDE.md

| Date       | Changes                                      |
|------------|----------------------------------------------|
| 2025-11-20 | Initial creation - established base guidelines for empty repository |

---

## Notes for AI Assistants

### Critical Reminders
- **Always check for security vulnerabilities** before committing code
- **Use TodoWrite** to track multi-step tasks
- **Update this file** when you establish new patterns or conventions
- **Never commit secrets** - use environment variables
- **Test thoroughly** - write tests alongside implementation
- **Ask questions** when requirements are unclear

### When to Update This File
Update CLAUDE.md when:
- The project structure changes significantly
- New technologies or frameworks are added
- New coding conventions are established
- Common patterns emerge that should be documented
- Breaking changes occur in the development workflow
- New team members or AI assistants need onboarding information

### Communication Style
- Be concise and clear
- Avoid unnecessary emojis unless requested
- Use markdown formatting for readability
- Output text directly to communicate
- Use tools only for tasks, not communication

---

## Resources and References

### Recommended Reading
- Clean Code by Robert C. Martin
- The Pragmatic Programmer
- Design Patterns: Elements of Reusable Object-Oriented Software
- OWASP Top 10 Security Risks

### Useful Links
- [Git Best Practices](https://git-scm.com/book/en/v2)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [Semantic Versioning](https://semver.org/)

---

**Remember:** This document is a living guide. Keep it updated as the project evolves!
