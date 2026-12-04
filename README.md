# scream-ci

Pipelines only. Builds and self-tests the private Scream desktop repository on Windows, Linux and macOS
with a read-only deploy key. No source code and no build output is stored or uploaded here; a run reports
only pass or fail. Started by hand: `gh workflow run ci.yml -R LIUTod/scream-ci -f ref=main`.
