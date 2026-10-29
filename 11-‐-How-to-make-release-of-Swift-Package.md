## Steps

Here are all the steps to follow when releasing a new version of MISO iOS.

- [Make earlier release](#make-earlier-release-alpha-beta-release-candidate)
- [Prepare release](#prepare-release)
- [Release](#release)
  * [Update Git main branch](#update-git-main-branch)
  * [Publish release to GitHub](#publish-release-to-github)
- [About documentation](#about-documentation)
- [Update wiki](#update-wiki)
- [Build XCFramework object](#build-xcframework-object)
- [Prepare Next Release](#prepare-next-release)

## Make earlier release (alpha, beta, release candidate)

You must comply with [semantic versioning rules](https://semver.org/).
Choose the type of early release you want:
- If you think the current *develop* code base will be almost equal to the next release make a *release candidate* (preferred)
- If your users need a beta version and ask for it, make a *beta release*
- If your users need an alpha version and ask for it, make a *alpha release*

These tags must be done on *develop* branch.

> [!TIP]
> For example, given a future x.y.z. version 1.2.3, 
> a release candidate n°1 will be tagged 1.2.3-rc.1,
> a beta n°1 will be tagged 1.2.3-beta.1,
> an alpha n°1 will be tagged 1.2.3-alpha.1

The *snapshot* tag (x.y.z-SNAPSHOT) is not used in this project, only *SNAPSHOT*.

The actions to do are:
- update the SBOM
- update the online documentation if relevant
- define the tag on *develop* branch depending to what should be the next release

> [!CAUTION]
> These notions of alpha and beta releases are not the same as
> the alpha builds (i.e. build a feature branch without tags) and
> the beta builds (i.e. in OUDS context nightly builds tagged with "ci" and "Test_Flight" suffixes).
> alpha and beta builds are for the design system toolbox app

> [!NOTE]
> __Beta and release candidate tags__ (i.e. x.y.z-beta.* and x.y.z-rc.*) must be done on develop branch
>
> **Alpha tags** can be done on feature branch or develop branch depending to the context.

## Prepare release

> [!TIP]
> We use here CLI for Git operations, but of course you are free to use GUI tools.
> Below are explained the steps and main things to do.

> [!NOTE]
> Do not forget to update your dependencies before generating the SBOM

- Create a branch named `prepare-release` to prepare the new release for OUDS iOS version X.Y.Z.

    ```shell
    git checkout -b prepare-release develop
    ```

- Switch to this branch and apply following changes:
    
    - Update the changelog.

    ```
    \## [Unreleased]\(https://github.com/pylapp/miso-ios/compare/P.Q.R...develop)
    ```
     to

    ```
     \## [X.Y.Z]\(https://github.com/pylapp/miso-ios/compare/P.Q.R...X.Y.Z) - YYYY-MM-dd
    ```
    where P.Q.R is the previous version tag, X.Y.Z the version we are releasing, and YYYY-MM-dd the date.

    - Update the SBOM

    ```shell
    bundle exec fastlane update_sbom
    ```

> [!IMPORTANT]
> Keeping up-to-date the SBOM and check for vulnerabilities is important for both software quality, users trust and legal obligations like the Cyber Resilience Act or NIS2.

Keep the SBOM somewhere so as to add it in release artifacts in the end.

- Verify the changes mentioned above, then commit and push.

- Create a new pull request named `Prepare release X.Y.Z` on GitHub to merge your branch into `develop`.

- Review and merge this pull request on GitHub using **squash and merge commits strategy**. Delete your old temporary branch.<br /><br />

## Release

### Update Git main branch

- Create a new pull request named `Release X.Y.Z` on GitHub to merge `develop` into `main`. Add in the description the CHANGELOG for this new version. Thus GitHub will automatically make the links and display the PR in the mentioned issues.

- Review and merge this pull request on GitHub. The merge strategy must be a **simple merge without squash of commits**, i.e. "create a merge commit". 

> [!NOTE]
> In fact rebase should be used to align feature branches with default one, and squash should be used when needed for work branches. 

In the _merge commit_ message add the changelog, the authors and the details. Thus GitHub makes links automatically between commits, PR and GitHub issues. To do that, copy/paste the content of the changelog (after the version line) and uncomment (i.e. remove # symbols) lines. Thus if in the commit message body any issue is referenced, it will appear in the associated issue. Do not forget also to add people as co-authors if needed. **Remember, do not squash nor rebase but only merge commit**.

Below is an example of what should be a merge commit in `main` branch for a release (ignore of course // lines, see [this commit for example](https://github.com/Orange-OpenSource/ouds-ios/commit/4b68bdb021c426d5e001b6c4fc3e200e2a19db28)):

```text
Version 1.0.0 (#666) // [DO NOT ADD THIS COMMENT] <--- Commit title, #113 is PR nummber, GitHub suggests it

// [DO NOT ADD THIS LINE] Below is commit body, keep an empty line, precise below the OUDS stack version
Synced with OUDS v3.0.0

See below the full CHANGELOG details.

// [DO NOT ADD THIS LINE] Keep also an empty line above
// [DO NOT ADD THIS LINE] And copy/paste changelog without #
Added:
- Add UI regression tests using snapshot comparisons with *swift-snapshot-testing* tool (Orange-OpenSource/ouds-ios#78)
- Display fake components for elevation rendering tests

Changed:
- Split raws, semantics and components tokens definitions and also values, composites and type aliases
- Improve Fastlane alpha build notifications

Removed:
- Remove Z Index tokens for elevations  (Orange-OpenSource/ouds-ios#109)

Fixed:
-Fix some typos in documentation (pylapp/miso-ios#42)

// [DO NOT ADD THIS LINE] Add in co authors anyone working on the commits being merged, add the ones who contributed (copy-paste if too lazy, use the ones you need)
Co-authored-by: Pierre-Yves Lapersonne <pierreyves.lapersonne@orange.com>
Co-authored-by: renovate[bot] <29139614+renovate[bot]@users.noreply.github.com>
```

You can also [look inside this commit](https://github.com/Orange-OpenSource/ouds-ios/commit/5ce9b68aa03304fef91fc45ef43a379b4f22f98b) for example.

### About documentation

The documentation tool in use is [Swift DocC](https://www.swift.org/documentation/docc/) ; we use the [swift-docc-plugin](https://github.com/swiftlang/swift-docc-plugin) to produce documentation from the codebase and generate HTML assets for static websites.
Of course the doccarchives can be created from Xcode.

To update the online documentation run the script `updateWebDocumentation.sh`. The `swift package generate-documentation` will be called, assets generated, and everything sent to GitHub Pages (if *--usegit* option used).

```shell
cd scripts && ./updateWebDocumentation.sh --libversion=X.Y.Z --usegit --nozip
```

Keep in mind everything is stored in _/tmp_ folder with the execution timestamp, thus if you asked for a ZIP archive or want to get the generated files.

We prefer to build ZIP documentation and _Xcode_ _doccarchives_ to add as artifacts of releases.
Thus, the online version of the documentation is for the last release, and each release in GitHub contains _doccarchive_ files generated through _Xcode_ and ZIP of HTML files picked from the *gh-pages*.

> [!NOTE]
> When the documentation has been updated (i.e. repository update and live on GitHub Pages), create a release for the documentation.
> Just define a tag and a release title with the same tag as the package (i.e. X.Y.Z)

### Update wiki

Some pages of [the wiki](https://github.com/pylapp/miso-ios/wiki) may need to be updated.
When the wiki is updated, create a tag on it.

### Build XCFramework object

Some users need, instead of the source code exposed through the repository with Swift Package Manager, an XCFramework.
Run the command line below:

```bash
./scripts/build-xcframework.sh X.Y.Z
```

It will generate in the _dist_ folder the XCFramework object, its SHA256 checksum and a readme.
Compress all these elements into one *MISOSwiftUI-X.Y.Z-XCFramework.zip* archive. It must be added in the release and given to the users.

## Publish release to GitHub

> [!CAUTION]
> Prefer creating a tag locally to cryptographically sign it (if you used for example GPG).
> Keep in mind the project uses GitHub immutable release: when the release is done the tag will be blocked
> and the associated release won't be editable. The tag won't be usable then.
>

> [!NOTE]
> **Release tags (i.e. x.y.z) must be done on main branch**

- Define the ZIP archive of the documentation by compressing all doccarchives files into one ZIP, and add it in artifact. The doccarchives to compress must be exported from the Xcode pane after documentation build. Name the archive *miso-doccarchive.zip*.

- Sign the archive with GPG to get the miso-doccarchive.zip.asc file

```shell
gpg --armor --detach-sign miso-doccarchive.zip
# Or if you have several keys, choose the one you need
# gpg --local-user KEY_ID --armor --detach-sign miso-doccarchive.zip
```

- Clone the [wiki](https://github.com/pylapp/miso-ios/wiki) (available at https://github.com/pylapp/miso-ios.wiki.git), compress its content as ZIP, rename to *miso-ios.wiki.zip*

- Sign the archive with GPG to get the miso-ios.wiki.zip.asc file

```shell
gpg --armor --detach-sign miso-ios.wiki.zip
# Or if you have several keys, choose the one you need
# gpg --local-user KEY_ID --armor --detach-sign miso-ios.wiki.zip
```

- From previous release get wiki assets first, then sign it like wiki archive

- With the XCFramework ZIP archive created previously (containing global .xcframework, its SHA256 checksum and Markdown info file), sign it.

```shell
gpg --armor --detach-sign MISOSwiftUI-X.Y.Z-XCFramework.zip
# Or if you have several keys, choose the one you need
# gpg --local-user KEY_ID --armor --detach-sign MISOSwiftUI-X.Y.Z-XCFramework.zip
```

- Same thing for the SBOM

```shell
gpg --armor --detach-sign SBOM.json
# Or if you have several keys, choose the one you need
# gpg --local-user KEY_ID --armor --detach-sign SBOM.json
```

- Go to [GitHub Releases](https://github.com/pylapp/miso-ios/releases).

- Click on `Draft a new release`.

- Chose a previously cryptographically signed Git tag (X.Y.Z), or if not create new one (following semantic versioning principles)

- Add release notes and verify using the preview tab. Use *git-cliff* to build the release note to copy/paste in the release description

    ```shell
    # Where X is the previous tag and Y the new freshly created tag or HEAD
    # Run in main branch of course.
    git-cliff --config .github/cliff.toml --output RELEASE_NOTE.md X..Y
    ```

> [!TIP]
> X can be a commit hash or the last tag for example.
> Y should be HEAD or the new tag if it exists
> Run this command on main branch.    

- Upload all artifacts (zips and .asc files)

- Publish the release

> [!Important]
> You must make a release of the MISO Swift Package before app release so as to make the app point to the stable tag

## Prepare next release

- Create a branch named `prepare-new-release` to prepare the new release for MISO iOS version U.V.W.

- Switch to this branch and apply following changes:
    
    - Update the changelog.
    
    Add a section like:
     ```
    \## [Unreleased]\(https://github.com/pylapp/miso-ios/compare/X.Y.Z...develop)
    ```
    - Commit your modifications
    - Push them to the repository
    - Create a new pull request named `Update release U.V.W` on GitHub to merge your branch into `develop` 
    - Review and merge this pull request on GitHub **using merge + squash strategy**<br /><br />

