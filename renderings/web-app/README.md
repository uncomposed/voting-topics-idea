# Linking the Voting Topics web application as a rendering

## The binding model

The public web application should be registered as a rendering of one exact commit of the Voting Topics idea. The registration binds two independently changing identities:

```text
Voting Topics idea repository
  exact idea commit C
          ^
          | renders
IRAP rendering record R
          |
          v
immutable deployment manifest M --access--> live web application
```

The public site URL is an access route, not a durable artifact identity. A later deployment can change the bytes at that URL. The immutable deployment manifest is therefore the artifact IRAP digests. It recursively identifies the entry document and every required static asset as they were served for the reviewed deployment.

## Minimum public deployment manifest

Publish only what is needed to identify and audit the rendering:

- product name and platform;
- public entry URL;
- capture timestamp;
- the exact Voting Topics idea commit rendered;
- an optional public or opaque implementation release identifier;
- every required public file's HTTPS URI, media type, byte length, and SHA-256 digest;
- the supported fidelity claim; and
- optional screenshot, walkthrough, or review evidence URIs with digests.

Do not make internal schemas, scoring formulas, private datasets, credentials, server layout, deployment procedures, or unreleased roadmap details part of the idea or manifest. Public client assets are already delivered to visitors; their digests identify the rendering without making their implementation choices normative.

## Publication sequence

1. Publish the standalone Voting Topics idea repository.
2. Resolve its canonical branch to a full Git commit, called `C`.
3. Fetch the live web entry document and all required static assets.
4. Verify that the fetched bytes correspond to the deployment intended to render `C`.
5. Fill `artifact-manifest.template.json` with the public URLs, byte lengths, SHA-256 digests, and `C`.
6. Publish the completed manifest at an immutable HTTPS URL.
7. Compute SHA-256 over the exact published manifest bytes.
8. Fill `rendering.template.yaml` with the manifest URL, manifest digest, idea repository, and full idea commit.
9. Submit the rendering record to the IRAP registry.
10. Inspect the deployment against `README.md`, `MODEL.yaml`, and `ACCEPTANCE.md` at commit `C`.
11. Optionally issue a signed `faithful_rendering` attestation. The first author attestation is bootstrap evidence, not independent review.

When either the idea or deployed web bytes materially change, publish a new manifest and rendering record. Never retarget an existing rendering to a moving branch or replacement deployment.

## Reader-facing language

The idea page can identify the rendering as:

> **Voting Topics web application — a rendering of this idea**  
> Explore one implementation at votingtopics.proximitytoprogress.com. This deployment renders idea state `<short-commit>` and represents one product interpretation, not the canonical definition of the idea. Its exact observed web assets and fidelity evidence are inspectable.

The web application can link back with language such as:

> This application is one rendering of the public **Voting Topics: Forkable Civic Decision Guides** idea, state `<short-commit>`. Read the idea or inspect the rendering record at `<registry-rendering-url>`.

The registry record is sufficient for the protocol binding. A reciprocal link improves human discoverability but must not be confused with verification.

## Release gate

Do not register the web rendering until all of the following are known:

- the canonical idea repository URL and full idea commit;
- the exact deployment intended for review;
- the immutable public deployment-manifest URL;
- the manifest SHA-256 digest;
- recursive digests for all required served files; and
- the creator identity used in the rendering record.

The templates intentionally contain placeholders so a draft cannot be mistaken for a valid historical record.
