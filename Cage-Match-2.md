# Cage Match 2
## Agenda
- [x] Query Param Lists
- [x] Including Related Resources Proposal
- [ ] Status Codes Proposal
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
  * Proposal C: People like the flatness. Saves on duplication/ bandwidth.
    * *Concerns*: 
      * Normalization makes things harder for clients.
      * Complicated.
      * We still have to figure out how to "glue" the normalized resources together.
1. Discussed pagination of subresources/ relationships. Maybe cut off after 20/50 and return nothing with link to paginated endpoint? Mechanics uncertain.

## Action Items
* [G] Explore how common HTTP clients send lists.
* [Z] Figure out pagination for relationships/ included resources.
