# Cage Match 2
## Agenda
- [x] Query Param Lists
- [x] Including Related Resources Proposal
- [x] Errors Proposal
- [ ] Asynchronicity Proposal
- [ ] Misc Issues

## Minutes
1. Query Param Lists. Discussed verbosity of 'bracket' notation. It may be more standard, but is harder for humans to consume. Query Params previously explored in tracker story #79989922. 
  * *Concerns:* Comma encoding (Dieu is afraid)
  * **Result:** The JSON API style was preferred because it was easier for human minds.
1. Related resources. Discussed inline relation depth: useful for client authors but unreliable and performance/ security issues. 
  * Proposal A: Simple
    * *Concerns*: Name collisions
  * Proposal B: Saves us from collisions
    * *Concerns*: We may not actually be worried about name collisions. Adds unnecessary layers.
  * Proposal C: Like the flatness. Saves on duplication/ bandwidth.
    * *Concerns*: 
      * Normalization makes things harder for clients.
      * Complicated.
      * We still have to figure out how to "glue" the normalized resources together.
  * Proposal D: Prefix all resources with "_" to prevent namespace issues. Might be a bit weird, but more concise than B
  * **Result:** C, assuming we can figure out the glue.
1. Discussed pagination of subresources/ relationships. Maybe cut off after 20/50 and return nothing with link to paginated endpoint? Mechanics uncertain. Not sure how common pagination will be needed if we limit including resources to reasonable endpoints.
1. Discussed errors. Sounds like a lot of work but the current error handling in the CC is bad. Components deep in the CC have to worry about string concatenation and formatting (see recursive delete). The specifics of the proposals don't matter. Might as well include both.
  * Idea: Use the new errors formatting with a single item for the current concatenated error message.
  * This might bee too much work for v3

## Action Items
* [G] Explore how common HTTP clients send lists.
* [Z] Figure out pagination for relationships/ included resources.
