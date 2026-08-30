# Publication operations

This canonical idea repository remains separate from the Voting Topics web application and any other implementation. That separation preserves IRAP's distinction between idea authority and rendering identity.

## Configured identifiers

This repository uses:

- canonical idea ID: `https://ideas.proximitytoprogress.com/ideas/voting-topics`;
- canonical Git mirror: `https://github.com/uncomposed/voting-topics-idea.git`;
- canonical branch: `refs/heads/main`;
- Git object format: SHA-1;
- bootstrap verifier: `https://github.com/uncomposed`; and
- the public Ed25519 key already published for that identity by the IRAP protocol idea.

If the repository, registry identity, object format, signing identity, or key changes, update the historical Git state rather than silently reinterpreting an earlier commit.

## Canonical publication

For every published idea state:

1. Confirm that public prose contains concepts and evaluation criteria rather than private implementation work.
2. Commit the complete state.
3. Resolve `main` to the full commit object ID.
4. Import or sync that exact repository state in the IRAP registry.
5. Confirm that the registry displays the manifest, model, acceptance tests, historical policy, and exact commit.

## Web-app registration

1. Verify the intended public deployment and record its public entry URL.
2. Fetch every file required by the entry document and compute its SHA-256 digest.
3. Complete and publish the immutable recursive deployment manifest.
4. Hash the exact manifest bytes with SHA-256.
5. Complete the IRAP rendering record with the full idea commit.
6. Submit the rendering to the registry.
7. Add a human-readable link from the web application to the idea or rendering page when practical.
8. Review the exact deployed artifact against the exact idea state.
9. If warranted, sign and publish a `faithful_rendering` attestation.
10. Preserve failures, abstentions, indeterminate results, and later disagreement rather than replacing them with a single badge.

## Audit

Before calling the publication complete:

- advance a test branch and confirm the rendering remains bound to the old full commit;
- change one byte in a copy of the deployment manifest and confirm its recorded digest fails;
- confirm the live site URL is treated as mutable access metadata rather than immutable identity;
- confirm the public idea materials do not reveal source code, private schemas, build credentials, or proprietary implementation logic;
- compare the web application with the simpler alternatives in `ACCEPTANCE.md`; and
- record any invariant the web application intentionally does not render as an explicit limitation rather than silently broadening the fidelity claim.
