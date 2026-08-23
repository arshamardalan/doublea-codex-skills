# Frontend Architecture Decision Checklist

Use only for non-trivial frontend design decisions.

## Inspect
- Existing framework/version and conventions
- Routing and rendering model
- Server/client boundaries
- Data-fetching patterns
- Existing component and state patterns
- Error/loading/empty state conventions

## Decide
- Component responsibilities and ownership
- Data source and cache/freshness needs
- Local vs shared vs server state
- URL as state where appropriate
- Reuse versus isolation trade-off
- Compatibility impact

## Avoid
- Architecture copied from unrelated stacks
- Global state for local concerns
- Context providers used as a generic dependency container
- Premature design-system abstractions
- Client-side work that can safely remain server-side
