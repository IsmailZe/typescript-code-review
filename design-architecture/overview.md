# Design & Architecture

## System Fit
- Does the change belong in this layer/service, or is it solving the problem at the wrong level?
- Does it introduce a new dependency that crosses an existing boundary (e.g., a domain module importing infrastructure)?
- Is the scope of the change consistent with the PR description?

## SOLID Principles
- **Single Responsibility**: each class/module has one reason to change
- **Open/Closed**: extend behavior without modifying existing code (avoid touch-and-pray edits)
- **Liskov Substitution**: subtypes are substitutable for their base types without surprises
- **Interface Segregation**: interfaces expose only what callers need
- **Dependency Inversion**: depend on abstractions, not concretions; dependencies flow inward

## Abstractions
- Is the abstraction justified by at least two concrete use cases, or is it speculative?
- Are leaky abstractions introduced (e.g., an interface that forces callers to know about implementation details)?
- Is the abstraction at the right level — neither too generic nor too narrow?

## API Contract
- Are breaking changes (renamed fields, removed endpoints, changed signatures) explicitly flagged?
- Is backward compatibility maintained or is a migration/deprecation plan in place?
- Are new public APIs minimal — no fields or methods exposed that aren't needed yet?

## Coupling & Dependencies
- Are dependencies unidirectional and acyclic?
- Does the change increase fan-in or fan-out to a degree that makes the component hard to change?
- Are third-party libraries pinned and their addition justified (size, license, maintenance)?
