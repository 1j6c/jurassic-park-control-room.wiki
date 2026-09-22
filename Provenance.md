# Provenance

This project is by 1j6c. The MIT license lets anyone do anything with the code, including selling it, as long as the license file stays. The layers below don't restrict anything; they just make the origin impossible to argue with.

1. **A signed statement** inside the code (`JP.AUTHOR` in `js/core.js`), signed with an Ed25519 key that only the author holds. Type `verify` in the console for the statement, the public key, the signature, and the OpenSSL command to check it.
2. **Signed commits and tags.** Every commit and every release tag is signed with an SSH key registered on the GitHub account. GitHub shows them as Verified. The author key signed a sentence vouching for the SSH key; both are in the docs.
3. **Release attestations.** Each tagged release is built by GitHub Actions and comes with a Sigstore provenance attestation in the public Rekor log. `gh attestation verify <zip> --owner 1j6c`.
4. **A Bitcoin timestamp.** `docs/provenance/` holds an OpenTimestamps proof for each release: the hash of the archive, anchored in the Bitcoin blockchain, which dates it without trusting anyone.

Full details, keys and commands: [docs/AUTHORSHIP.md](https://github.com/1j6c/jurassic-park-control-room/blob/main/docs/AUTHORSHIP.md) in the repository.

None of this runs when you play. The page makes no network requests at all.
