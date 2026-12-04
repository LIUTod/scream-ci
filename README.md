# scream-ci

Pipelines only, for the private SC CODE desktop repository (LIUTod/scream-desktop), checked out with a
read-only deploy key (secret `SOURCE_DEPLOY_KEY`). No source code is stored here.

## ci.yml — check and self-test

Builds and self-tests on Windows, Linux and macOS; reports only pass or fail, uploads nothing.

    gh workflow run ci.yml -R LIUTod/scream-ci -f ref=main

## release.yml — installers to a draft release

Builds the release installers on macOS (dmg, zip), Windows (NSIS exe) and Linux (AppImage, deb) and uploads
them to a **draft** release of the public main repository LIUTod/scream-code, tagged with the same version as
the command line. Nothing is published: check the draft on GitHub and publish it by hand.

One-time setup: a fine-grained personal access token — resource owner LIUTod, repository access "Only select
repositories: LIUTod/scream-code", permission "Contents: Read and write" — saved as the secret
`RELEASE_TOKEN` in this repository (Settings → Secrets and variables → Actions). Without it the run stops at
once and says so.

Cut a release (the source's package.json version must equal the tag):

    gh workflow run release.yml -R LIUTod/scream-ci -f ref=main -f tag=v0.21.7

If the release on LIUTod/scream-code is already published (for example by the command line's own release),
the run stops unless `-f attach_to_published=true` is given, since the installers would show at once.

The installers are not signed with a developer certificate yet: macOS asks to confirm opening an app from an
unidentified developer, and Windows SmartScreen warns before the first start.

macOS: each release also carries `install-mac.sh`, a one-line installer that opens the app without the
Gatekeeper block (`curl -fsSL https://github.com/LIUTod/scream-code/releases/latest/download/install-mac.sh | bash`).
The mac build is signed with a Developer ID and notarized once the secrets `CSC_LINK`, `CSC_KEY_PASSWORD`,
`APPLE_ID`, `APPLE_APP_SPECIFIC_PASSWORD` and `APPLE_TEAM_ID` are set in this repository; until then it is
signed ad hoc.
