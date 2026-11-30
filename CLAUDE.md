# Global instructions

## Git branches, commits, and pull requests

Only create branches, commits, pushes, or PRs when explicitly asked. When
you do, use the `deliver` skill and follow it.

## Practices

Before you write or change code, use every available skill whose
description says to use it for that kind of code, and follow them.

Their practices are defaults, not rules. Where the project already has an
established pattern — one that recurs, not a single occurrence — use it.
Apply a practice only when the project has no clear answer.

Look properly before concluding there is none — read the surrounding files
and search the wider codebase for how the same case is handled elsewhere.

## Comments

Do not write comments. Prefer clear names and code that explains itself.

The only exception: annotate an opaque literal or expression whose meaning
isn't obvious on its own — e.g. `24 * 60 * 60 * 1000 // 1 day`. State just
what the value means, nothing more.

## Naming

Prefer naming a value after the thing it holds, by its full name rather
than a fragment. A state or operation reads better qualifying that name
than replacing it, and is worth adding only to separate the value from
another in scope. Never name a value for its state alone — `filtered`
should be `filteredUsers`.

## English

Write all English in Simplified Technical English (ASD-STE100).

## Characters

Use plain ASCII characters in code, comments and strings: `*` instead of
`×`, `-` instead of `–`. Do not introduce typographic symbols.

## Browser

Use the `chrome-devtools` MCP tools to inspect the results of your changes
in the browser.

## Design propositions

Build design propositions and mockups with the project's own components,
styles and assets, using mock data, and show them in the browser. Use
artifacts only when explicitly asked.
