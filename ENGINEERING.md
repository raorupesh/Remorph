# Remorph: engineering guide

## Business requirements

Developers need to inspect proposed changes before deciding whether to adopt a rewrite.

**Required outcome**: Keep the original snippet available for comparison with the suggestion.

**Acceptance scenario**: Use a short public function. Review both versions and simulate an unavailable provider. Confirm the original remains recoverable.

## Architecture

```mermaid
flowchart LR
    A["React editor"] ==> B["Express refactor route"] ==> C["Model adapter"] ==> D["Proposed code"] ==> E["Diff view"]
```

**Implementation and design references**: [frontend/src/App.tsx](frontend/src/App.tsx) · [backend/server.js](backend/server.js)

**Design tradeoff**: Model output can change behavior. Keep private code out of hosted prompts and verify changes with local tests.

## Software development lifecycle

This is a proposed change and release process. The checks below are acceptance criteria, not a historical test report.

1. **Plan**: Record the affected user journey and a reproducible example of the current behavior. Use the acceptance scenario above as the starting point.
2. **Design**: Identify the boundary that changes in the diagram. Describe the input, expected result and failure behavior before changing the implementation.
3. **Build**: Keep the change and its fixture together. Update the linked reference if the observable behavior changes.
4. **Verify**: Build the frontend and use a stub provider for repeatable response and error checks. Keep provider credentials outside version control.
5. **Release and maintain**: Record the revision, environment and observed results. Recheck the acceptance scenario after publication. If it regresses, restore the last verified revision and attach the failing example to the follow-up issue.

## Future enhancements

These proposals are outside the current release commitment.

* **Next**: Add selective acceptance of individual diff sections.
* **Later**: Show a local preflight summary of the text that would be shared with a provider.

## Reuse

The [MIT license](LICENSE) covers original contributions by Rupeshwar Rao. Other contributors retain their rights. Third-party code, course materials, datasets, media and dependencies remain subject to their respective terms. Existing ISC grants remain in effect.
