# Cage Match 1
## Agenda
- [x] Concrete Examples
- [x] PUT vs PATCH
- [x] PUT vs POST for actions
- [ ] Query Param Lists
- [ ] Status Codes Proposal
- [x] Relationships Proposal
- [x] Including Related Resources Proposal
- [ ] Asynchronicity Proposal

## Minutes
1. Concrete examples
1. PATCH vs PUT. Previously PATCH was decided to to handle updating fields and PUT was reserved for special case, RPC-style action endpoints.
1. Discussion about how to handle fields on app resource. Fields are divided into multiple different categories:
  1. Read only: `created_at`
  1. Read only that are updatable by an action: `desired_state`
  1. Writable that applies now: `name`
  1. Writable that applies after action: `environment_variables`
1. Discussion about relationships
1. Discussion about including related resources
  1. How do we handle pagination?
  1. How do we handle query lists?

## Results
1. Concrete Examples: The team has decided to use concrete examples throughout the document. Instead of things like `resource.sub_resource`, we should talk about things like `space.app`.
1. PUT seems reasonable for actions, as long as it is the only use for PUT and well documented. PATCH should be the only way to update fields on resources. (In a parallel universe, POST /actions/start might also work)
  1. PATCH should never affect the runtime. Instead, actions.
1. For relationships proposal: People like A. `_relationships` > `relationships`. Zach is mildly upset aesthetically.
1. Jury is still out for including related resources. Slight preference for A?

## Action Items
* Figure out how to do common CLI commands via the v3 APIs. We should avoid making special summary endpoints wherever possible.
* Research other eventually consistent APIs
