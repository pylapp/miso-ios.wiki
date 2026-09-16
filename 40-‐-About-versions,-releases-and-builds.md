> [!TIP]
> In few words, use stable releases for frozen product (x.y.z), release candidates for almost stable versions (-rc), beta releases (-beta) for a bit up-to-date code base but maybe more unstable than release candidates.
> SNAPSHOT is always the last state of the codebase in develop version.
>
> beta (-beta) releases are for beta versions of the codebase.
>
> alpha (-alpha) releases are rare and are for alpha versions of the codebase, can be done on demand.
>
> Beta / snapshots builds are linked and associated to a nightly tag (ci/, Test_Flight/).
>
> Alpha builds do not have alpha tag and are builds for specific features.
>
> Stable releases, and lots of commits can be cryptographically signed.

------

# Builds and releases

## Production / stable

The **stable** releases are tagged with semantic release / versioning notions. You may find `X.Y.Z` tags for production releases. These are production versions.
These tags are linked to the [GitHub releases](https://github.com/pylapp/miso-ios/releases).
They can be created in the same time as the GitHub release (in that case not cryptographically signed) or before (and can be cryptographically signed by library maintainers).

```text
For example a stable release of version v0.20.0 
will have a tag 0.20.0 for the Swift package
and if possible a tag 0.20.0 for the demo app
with associated releases
```

In fact, the demo app has production releases, as an image of the library production release. The most interesting thing is the library version; any production build is tagged and considered frozen.

## Release candidates

We can make release candidate releases, without properly GitHub release. It means the release will come soon and is considered almost enough stable to be shipped.
We add tags with the *-rc* suffix with an integer value in the end, starting by 1, and incremented by 1 at each step.

```text
For example a release candidate for a future production release of version v0.20.0 
will have a tag 0.20.0-rc.1, then maybe 0.20.0-rc.2, etc.
```

# Tags, commits, releases and artifacts signature

Commits are mainly cryptographically signed, and also tags. This can be verified.
You can get more details [on GitHub documentation](https://docs.github.com/en/authentication/managing-commit-signature-verification).

## Verify tags and commits signatures

### GitHub GPG signing

GitHub can sign some commits automatically, like web-based commits.

To verify their cryptographic signatures:
1. Download the GitHub web-flow dedicated key at https://github.com/web-flow.gpg (supposing here named when downloaded 'web--flow.gpg')
2. Import the key in your GPG key chain with command `gpg --import web-flow.gpg`
3. Of course a GPG solution like `gnupg` must be installed in your computer
4. Run the Git verification command (`git verify-commit hash`, `git verify-tag name`, or `git log -v --show-signature`) and check the results

### Maintainer GPG signing

1. For [@pylapp](https://github.com/pylapp), get the key from [openpgp.og](https://keys.openpgp.org/vks/v1/by-fingerprint/8030BBE06B4F48F95BD082DA7D5AE4DCFF3A3435)
2. Import it with `gpg --import` command
3. Run the Git verification command (`git verify-commit hash`, `git verify-tag name`, or `git log -v --show-signature`) and check the results

For example, result can be like:
```text
> git verify-tag 0.21.0

gpg: Signature faite le mer.  5 nov. 17:27:35 2025 CET
gpg:                avec la clef EDDSA 8030BBE06B4F48F95BD082DA7D5AE4DCFF3A3435
gpg: Bonne signature de « Pierre-Yves Lapersonne (Orange) (Clé GPG professionnelle en tant qu'employé Orange) <pierreyves.lapersonne@orange.com> » [inconnu]
gpg: Attention : cette clef n'est pas certifiée avec une signature de confiance.
gpg:             Rien n'indique que la signature appartient à son propriétaire.
Empreinte de clef principale : 8030 BBE0 6B4F 48F9 5BD0  82DA 7D5A E4DC FF3A 3435
```

## Verify artifacts signatures

1. Get and import the GPG public key as explained above
2. Download the artifact from the release and the associated .asc file
3. Run command and check result of `gpg --verify artifact.asc artifact.zip`

For example, result can be like:
```text
> gpg --verify miso-doccarchive.zip.asc miso-doccarchive.zip

gpg: Signature faite le mar. 11 nov. 23:22:04 2025 CET
gpg:                avec la clef EDDSA 8030BBE06B4F48F95BD082DA7D5AE4DCFF3A3435
gpg: Bonne signature de « Pierre-Yves Lapersonne (Orange) (Clé GPG professionnelle en tant qu'employé Orange) <pierreyves.lapersonne@orange.com> » [inconnu]
gpg: Attention : cette clef n'est pas certifiée avec une signature de confiance.
gpg:             Rien n'indique que la signature appartient à son propriétaire.
Empreinte de clef principale : 8030 BBE0 6B4F 48F9 5BD0  82DA 7D5A E4DC FF3A 3435
```

## Verify releases integrity

Because we use immutable releases in GitHub, the integrity of the releases and the associated artifacts can be checked:

To verify integrity of a release *x.y.z*:
```shell
gh release verify x.y.z --repo pylapp/miso-ios
```

Result can be like:
```text
> gh release verify 0.21.0 --repo pylapp/miso-ios

Resolved tag 0.21.0 to sha1:a3da5c01b26214f3a01fd5327f9d3a3c53757a2f
Loaded attestation from GitHub API
✓ Release 0.21.0 verified!

Assets
NAME                      DIGEST
miso-doccarchive.zip      sha256:e393311de5f8bd24ce71373c1ca8db427146d99ce7ccb9cb4c3392d3e6729677
miso-ios.wiki.zip         sha256:722f4904448b0a400e948dd56da3b5b07019f97c3027d8bea93ba23afe41500d
```

To verify integrity of an *asset* (previously downloaded at current location) associated to the release *x.y.z*:
```shell
gh release verify-asset x.y.z asset --repo pylapp/miso-ios
```

Result can be like:
```text
>  gh release verify-asset 0.21.0 miso-doccarchive.zip --repo pylapp/miso-ios

Calculated digest for miso-doccarchive.zip: sha256:e393311de5f8bd24ce71373c1ca8db427146d99ce7ccb9cb4c3392d3e6729677
Resolved tag 0.21.0 to sha1:a3da5c01b26214f3a01fd5327f9d3a3c53757a2f
Loaded attestation from GitHub API

✓ Verification succeeded! miso-doccarchive.zip is present in release 0.21.0
```

For these commands a message should say release is verified or asset verification succeeded.