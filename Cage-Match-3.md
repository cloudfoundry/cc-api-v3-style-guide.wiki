# Cage Match 3
## Agenda
- [ ] Asynchronicity Proposal
- [ ] Review Issues
- [ ] Roadmap

## Minutes
1. Asynchronicity
  * Discussion about whether there should be polling jobs or state fields.
    1. Polling Jobs: Single resource to poll with fields about async job progress.
      * Fast polls, without loading whole resource
      * **Concerns**: Separate resource
    1. State Fields on Resource: State field on all async resources that updates.
      * **Concerns**: How to handle errors.
  * Maybe there is not a single async solution for all endpoints. There may need to be different solutions for different types of resources/ different timescales.

## Action Items
* Bar