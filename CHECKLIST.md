# Open work – fs-crates

Open items for this repo. Done = tick the line in the same commit that does the work.

- [ ] 21.12. Allowed-sources line for the fixture kit (A8 release order) · the fixture kit needs its line in the allow file of the crates index before the 0.7.0 index run
- [ ] 21.12. Allowed-sources line removal must come with its replacement · the registry index tool demands every listed package at its version, so old lines must be removed in the same change as the new ones, or old packages keep the index red; not yet tried on one small repo
- [ ] 21.12. Allowed-sources lines for lib-actor-kinds · the library crate needs an allow line before its release
- [ ] 21.12. allowed-sources lines for new crates of the 0.7.0 line and the help crates · fs-proposal-directory and fs-agreement-directory are missing from the allow list; the fs-kernel-decision crate needs its line before the 0.7.0 tag
- [ ] 21.12. Allowed-sources lines for table crates · the table service and table module crates need allow lines in the registry list
- [ ] 21.12. Comment in the lockless test of the index tool is misleading · Fix the comment.
- [ ] 21.12. Every package in the allowed-sources list has publish set to freesynergy, and the whole line should be packaged in branch CI after components 0.1.2 · Gap noted in the review of PR #7.
- [ ] 21.12. Index check for the lines must use the fs- prefix (check-index-lines, card K2) · open: card
- [ ] 21.12. Index schedule (every 15 minutes) has not run since 30.11. 15:26 · Find the cause (schedule disabled, schedule only on default branch, or last-run error); until then run the index workflow by hand after each tag.
- [ ] 21.12. Index workflow review (PR #7): header and job comments must match the sources gate, gate hash and enter-only-on-main rules · Comment update.
- [ ] 21.12. Index workflow review (PR #7): the gate binary can be replaced after the first foreign build in the same run; name this in the threat model · Documentation of a known risk.
- [ ] 21.12. Merge the registry allow-list pull request for the rank library · pull request 29 is open; merge after the repository exists (decision needed)
- [ ] 21.12. Parse-allow code pulls in libgit2, libssh2 and openssl-sys into the release tool; move parse-allow into a slim part before check-sources is installed elsewhere or on Windows · Dependency reduction.
- [ ] 21.12. Publish library versions to our own registry without a person's click · After review and a green CI on the exact head, each library version (kernel and library crates, nothing for end users) goes into our own registry automatically. The person's click stays only for things people install (programs, packages, public releases). Decided 30.11.2026 (question 85: yes).
- [ ] 21.12. Registry allow-list for forms · Forms packages need an allow-list line in the registry; a card for the full review
- [ ] 21.12. Registry allow-list PR 34 on hold · The registry allow-list PR 34 is on hold for a user decision and blocks the interfaces 0.6.2 tag (decision needed)
- [ ] 21.12. Registry index pull run went red once with concurrent tags ("break all") · Investigate the race.
- [ ] 21.12. Rewrite of the registry repo name for interfaces scene lines · the interfaces scene lines must change from the old repo name to the new one with their package versions unchanged
- [ ] 21.12. Test for the registry URL without github.com/freesynergy, or remove the is_registry function · Test gap.
- [ ] 21.12. Test that every entry in the preapproved list lies under the current org · A check for the approval file.
- [ ] 21.12. Yank job re-run takes the old commit (checkout at the run SHA), so the yank job must first fetch and fast-forward origin main of the registry · Otherwise the repeat run fails or overwrites.
- [ ] 21.12. fs-crates: allowed-sources line for the five fs-modules-planning crates · Add the line for fs-modules-planning 0.1.0 with the five crates (fs-rank and fs-tasks-sample now publish to freesynergy), then cargo update for fs-person and fs-person-service and rerun gates.
- [ ] 21.12. fs-crates: index entries must follow dependency order in one run · Entries of one run must be sorted by dependency, whatever the row order; a missing dependency stays red; cargo package must see the dependencies planned in the same run (run 47825988700 failed).
- [ ] 21.12. Allow-list line for the components crates · Line 82 of allowed-sources.txt still names the old repo fs-components 0.1.2; replace it with FreeSynergy-Net/fs-kernel-components 0.8.1 and the eight packages in dependency order (fs-components-contract, -catalog, -commands, -editor, -mf2, -words, fs-settings, fs-notification), and move the old line to the retired list.
- [ ] 21.12. Allowed-sources line for the license kernel 0.7.1 · The index needs one allowed-sources line for the license crate 0.7.1, newly publishable.
- [ ] 21.12. Allowed-sources line for the OS kernel 0.7.1 · The new OS crate needs one allowed-sources line before the tag that carries it, otherwise the index run skips it.
- [ ] 21.12. Allowed-sources line for the storage kernel 0.7.1 · The index needs one allowed-sources line for the storage crate 0.7.1, newly publishable.
- [ ] 21.12. Index mode that checks new allowed-sources lines of a pull request · Verify that the repo exists, the tag is on main and the packages build; a small Rust change, then a trial run on a small stage-0 repo.
- [ ] 21.12. Rule for the capnp compiler · The capnp compiler comes from crates.io, so the "one version" rule does not hold, and a broken allow file is not reported under mode off; a decision is needed on the fs-components line in the allow-list. (decision needed)
- [ ] 21.12. Ruleset on main of the registry repo · Set a ruleset blocking deletion and force push on main before all libraries come from there.
- [ ] 21.12. Board module v0.1.0 tag is not on the registry allow list · The board module v0.1.0 is tagged but not on the allow list; add the line when a consumer needs it from the registry.
- [ ] 21.12. One tag per index run until the sibling-dependency fix · A tag with sibling dependencies that also needs a crate of another tag of the same run goes red; an allowed-sources change is waiting for review.
