# Code Review

A skill for conducting thorough and effective code reviews.

## When to Use

Use this skill when:
- Reviewing pull requests
- Providing feedback on code changes
- Ensuring code quality and best practices
- Validating implementation approaches

## Guidelines

### Review Process

1. **Understand the context**: Read the PR description and linked issues first
2. **Review incrementally**: Start with high-level architecture, then dive into details
3. **Check all files**: Don't just review the main changes - check all modified files
4. **Run the code**: If possible, test the changes locally

### What to Look For

#### Functionality
- Does the code work as intended?
- Are edge cases handled properly?
- Are error cases handled gracefully?

#### Code Quality
- Is the code readable and maintainable?
- Are naming conventions followed?
- Is there appropriate documentation?

#### Security
- Are there any security vulnerabilities?
- Is sensitive data handled properly?
- Are user inputs validated?

#### Performance
- Are there any obvious performance issues?
- Could the code be optimized?

#### Testing
- Are there adequate tests?
- Do tests cover edge cases?
- Are tests passing?

### Providing Feedback

1. **Be constructive**: Focus on the code, not the person
2. **Explain the "why"**: Don't just point out issues - explain why they're problematic
3. **Suggest improvements**: Offer concrete solutions or alternatives
4. **Acknowledge good work**: Highlight what's done well
5. **Be specific**: Use line-by-line comments for detailed feedback

### Tone Guidelines

- Use questions rather than accusations: "Could we...?" instead of "You should..."
- Acknowledge effort: "This is a good start, but..."
- Be humble: "I might be missing something, but..."
- Focus on learning: "This is interesting - could you explain..."

## Examples

### Good review comment:
"Consider extracting this logic into a separate function. It would make the code more testable and the intent clearer. Something like:

```python
def validate_user_input(data):
    if not data.get('email'):
        raise ValueError("Email is required")
    return data
```"

### Review checklist:
- [ ] Code functions correctly
- [ ] Edge cases handled
- [ ] Error handling in place
- [ ] Tests included and passing
- [ ] Documentation updated
- [ ] Security considerations addressed
- [ ] Performance acceptable
- [ ] Follows project conventions
