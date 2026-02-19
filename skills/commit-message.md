# Commit Message Generator

A skill for generating clear, conventional commit messages automatically.

## When to Use

Use this skill when:
- You need a commit message for code changes
- You want consistent, conventional commit format
- You need to summarize multiple file changes concisely

## Guidelines

### Commit Message Format

Generate commit messages following this format:
```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

- **feat**: A new feature
- **fix**: A bug fix
- **docs**: Documentation only changes
- **style**: Code style changes (formatting, missing semicolons, etc.)
- **refactor**: Code refactoring (neither fixes a bug nor adds a feature)
- **perf**: Performance improvements
- **test**: Adding or correcting tests
- **chore**: Build process or auxiliary tool changes

### Rules

1. **Subject line**: 
   - Maximum 50 characters
   - Use imperative mood ("Add" not "Added" or "Adds")
   - No period at the end
   - Start with lowercase after the type

2. **Body** (optional):
   - Maximum 72 characters per line
   - Explain WHAT changed and WHY
   - Can include multiple paragraphs
   - Use bullet points for lists

3. **Footer** (optional):
   - Reference issues: "Fixes #123"
   - Breaking changes: "BREAKING CHANGE: description"

## Examples

### Feature addition:
```
feat(auth): add OAuth2 login support

Implement OAuth2 authentication using Google and GitHub 
providers. Users can now sign in with existing accounts.

- Add passport.js middleware
- Configure OAuth strategies
- Create login callback handlers
```

### Bug fix:
```
fix(api): resolve null pointer in user validation

Check for undefined user object before accessing properties.
Prevents crash when token is invalid or expired.

Fixes #456
```

### Refactoring:
```
refactor(utils): extract date formatting logic

Move date formatting from components to shared utility
functions for consistent date display across the app.
```

### Documentation:
```
docs(readme): update setup instructions

Add section on environment variables and clarify
Docker configuration steps.
```

### Style change:
```
style(components): format with prettier

Apply consistent code formatting across all React
components using prettier config.
```

### Test addition:
```
test(api): add integration tests for auth endpoints

Cover login, logout, and token refresh flows with
comprehensive test cases including error scenarios.
```

## Generation Process

When generating a commit message:

1. **Analyze the diff** - Review what files changed and how
2. **Determine the type** - Is it a feature, fix, refactor, etc.?
3. **Identify the scope** - Which component/module is affected?
4. **Write the subject** - Concise summary of the change
5. **Add body if needed** - Explain context and reasoning
6. **Include footer** - Reference issues if applicable

## Output Format

Always output in this exact format:

```
<type>(<scope>): <subject>

<body if needed>
```

Or for simple changes:

```
<type>(<scope>): <subject>
```
