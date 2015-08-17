# Cage Match 3
## Agenda
- [X] Asynchronicity Proposal
- [ ] Review Issues
- [ ] Roadmap

## Minutes
1. Asynchronicity
  * Discussion about whether there should be polling jobs or state fields.
    1. Polling Jobs: Single resource to poll with fields about async job progress.
      * Fast polls, without loading whole resource. Jobs already exist.
      * Possible to return a skeletal body in 202 response
      * *Concerns*: Separate resource/ overhead
    1. State Fields on Resource: State field on all async resources that updates.
      * People like partial resources. Especially since it includes `_links` etc.
      * *Concerns*: How to handle errors.
  * Maybe there is not a single async solution for all endpoints. There may need to be different solutions for different types of resources/ different timescales.
  * **Result:** Where it makes sense, use 202 with skeletal objects and jobs.
1. `guid` vs `id` - Zach likes `id` because it is shorter. Dieu likes `guid` because it is harder to confuse with other ideas of "identity".