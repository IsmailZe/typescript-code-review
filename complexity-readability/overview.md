# Complexity & Readability

## Size & Responsibility
- Does each function do one thing? Functions over ~30 lines warrant scrutiny.
- Does each class/module have a single, named responsibility?
- Is logic spread across too many files, making it hard to trace a single flow?

## Cognitive Complexity
- Are there deeply nested conditions that could be flattened with early returns or extracted predicates?
- Are long boolean chains broken into named variables or functions?
- Is the happy path obvious, or buried inside conditionals?

## Naming
- Do names reveal intent — what it *is* or *does*, not how it's implemented?
- Are abbreviations avoided unless universally understood in context?
- Are booleans named as predicates (`isEnabled`, `hasAccess`) not states (`flag`, `value`)?
- Are functions named for their effect or return value, not their implementation (`getUser` not `runDbFetch`)?

## Comments
- Does each comment explain *why*, not *what* (what is already in the code)?
- Are there commented-out code blocks that should be deleted?
- Are TODO comments actionable — linked to a ticket, not open-ended?

## Dead Code
- Is unused code (variables, functions, imports, feature flags, config keys) removed?
- Are deprecated paths fully cleaned up, not just guarded by a feature flag indefinitely?

## Consistency
- Does the new code match the style and idioms of the surrounding code?
- Are similar problems solved in similar ways across the codebase?
