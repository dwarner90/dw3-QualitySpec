# QualitySpec

A collection of markdown files referenced by AI agents and skills.

This spec serves as a **Quality Expert**, providing:
- Quality assurance recommendations
- Testing requirements
- Best practices for code quality and reliability

## Contents

> **Note:** This spec is a template. Add your organization's QA standards to the directories below.

### Requirements
*Location: `requirements/`*

Suggested documents:
- `testing-standards.md` - Unit, integration, and E2E testing requirements
- `coverage-requirements.md` - Code coverage thresholds by project type
- `code-review-standards.md` - Review process and approval requirements

### Recommendations
*Location: `recommendations/`*

Suggested documents:
- `testing-best-practices.md` - Testing patterns and anti-patterns
- `test-automation.md` - CI/CD integration and automation strategies
- `performance-testing.md` - Load testing and benchmarking guidance

### Compliance Requirements
*Location: `compliance-requirements/`*

Suggested documents:
- `release-gates.md` - Quality gates for production releases
- `audit-requirements.md` - Testing documentation for compliance audits

### Technical Restrictions
*Location: `tech-restrictions/`*

Suggested documents:
- `approved-frameworks.md` - Approved testing frameworks by language
- `prohibited-patterns.md` - Testing anti-patterns to avoid

## Getting Started

1. Add your QA standards as markdown files in the appropriate directories
2. Follow the structure used by other specs (SecuritySpec, CloudSpec, UXDesignSpec)
3. Commit changes - SpiceAI will automatically index new content

## Example Document Structure

```markdown
# Testing Standards

## Unit Testing Requirements

### Coverage Thresholds
- New code: 80% minimum
- Critical paths: 95% minimum

### Required Test Types
- Happy path tests
- Edge case tests
- Error handling tests
```

## Compliance Context

As a healthcare organization:
- HIPAA applies to PHI handling
- HITRUST certified
- SOC2 compliant (publicly traded)
